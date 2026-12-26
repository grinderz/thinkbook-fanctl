# thinkbook-fanctl

Read fan telemetry and run bounded manual-control sessions on the Lenovo
ThinkBook 16 G6+ AHP. Currently verified on **DMI model 21LG, BIOS NLCN37WW**.
Other models and BIOS versions are rejected before any ACPI request.

The two fans have separate RPM targets but share the EC's manual/automatic
selector. Manual sessions therefore require both targets and request automatic
control for both fans on completion, error, or handled interruption.

## Installation

Requires Linux, Python 3.14+, and `acpi_call` for the running kernel.
On Arch Linux, use `acpi_call` for `linux`, `acpi_call-lts` for `linux-lts`,
or `acpi_call-dkms` with the matching kernel headers. Kernel modules are
installed through the distribution's package manager, separately from uv.

From this repository:

```sh
make install
```

This installs the `thinkbook-fanctl` entry point, normally in `~/.local/bin`.
The install target reads `.python-version` and explicitly selects a matching
system Python for `uv tool install`. Install the interpreter first. The
`--python` and `--no-managed-python` flags select this system interpreter
even if the shell defaults to a different Python version. On the tested
machine the interpreter was `/usr/bin/python3.14`.
The package has no third-party Python runtime dependencies. Installation
does not start monitoring or change fan speeds.

The default install precompiles the installed package as your user. This avoids a later
`sudo` invocation creating root-owned `__pycache__` files that can block
the next `uv tool install --force`. An editable install imports the files in
`src/` directly. Python can create bytecode there on first use.

If `/proc/acpi/call` is missing, load the module:

```sh
sudo modprobe acpi_call
```

## Usage

ACPI queries require writing `/proc/acpi/call`, so reading telemetry also
requires root. Use the installed executable's path with sudo:

```sh
# Auto/manual mode, current and target RPM, drive bytes, flags, and WQA5 limits.
sudo ~/.local/bin/thinkbook-fanctl status
sudo ~/.local/bin/thinkbook-fanctl status --json

# Only the control mode and actual/target RPM: 5 ACPI requests instead of 12.
sudo ~/.local/bin/thinkbook-fanctl status --brief --json

# Optional foreground monitoring; Ctrl+C exits. It is never started automatically.
sudo ~/.local/bin/thinkbook-fanctl watch --interval 2 --json

# Set both targets to 3000 RPM for five seconds, then request automatic control.
sudo ~/.local/bin/thinkbook-fanctl set 3000 3000 --seconds 5

# Immediately request automatic control for both fans.
sudo ~/.local/bin/thinkbook-fanctl auto

thinkbook-fanctl --help
thinkbook-fanctl --version
```

No subcommand defaults to `status`. The manual duration defaults to five
seconds and is capped at 600; `set --interval` (default 1 s) spaces the
samples. The deadline runs on `CLOCK_BOOTTIME`, so time spent in suspend
counts toward it. A manual session is refused, or ended with automatic
control restored, once the CPU Tctl from `k10temp` reaches 90 °C; Tctl is
checked at least once a second regardless of the sample interval.
JSON monitoring output contains one object per sample. For a Waybar custom
module, format the telemetry into `text` and `tooltip` fields. For example,
use `fans[].rpm` for the label and `control_mode` and `fans[].target_rpm`
for the tooltip. Use `status --brief --json` for a single reading.
The table prints `Control: auto` or `Control: manual`; JSON includes
`control_mode` and `control_mode_raw`. The mode is read from the EC, so
`stage: auto_requested` can be checked independently in the same output.

RPM values must be multiples of 100. Both CLI targets use the limits WQA5
reports for fan 1. On the tested 21LG with BIOS NLCN37WW, WQA5 reported
2200–4500 RPM for fan 1. Check `status` for the range on your machine.
Fan 2's limits have not been established independently. To return control
to the firmware, run `auto`. A target of zero is invalid.

Request/response pairs are serialized between this utility's processes.
A second manual session is rejected. An `auto` command cancels a pending
session during its initial telemetry or output. The session checks for
cancellation at least every 250 ms while waiting on an interruptible operation,
including a full output pipe, and releases its lock on exit. If the first target write has
already started, `auto` waits for both writes and then restores firmware
control. The CLI verifies both targets and the manual-mode bit after the
writes and checks them again at each sample.
Older diagnostic scripts and other ACPI clients do not share these locks.

Ctrl+C and Ctrl+Z both end a manual session and restore automatic control.
SIGTERM, SIGHUP, and the terminal job-control signals SIGTTIN and SIGTTOU
also trigger cleanup. A stop signal that arrives during
recovery is deferred until the automatic-control request and mode check finish.
The session temporarily unblocks its timer signal. At the requested deadline the timer
interrupts sampling, including a blocked output pipe, so cleanup can begin.
The CLI checks the EC mode bit even if the auto request's reply is lost.
If the final telemetry read fails, the CLI checks the mode separately. A
confirmed auto mode leaves only the telemetry error to report. A manual or
unreadable mode uses the remaining attempts within the same three-request limit.
If it cannot confirm automatic control, reboot to reset control. SIGKILL,
SIGSTOP, and uninterruptible kernel I/O can prevent cleanup.

## Protocol and hardware validation

The ACPI WMAE SET branch for fan 2 is a stub. Disassembly of the ITE5507 EC
executable from the official NLCN37WW package identified the missing setter:

| ERCD buffer | Action |
| --- | --- |
| `46 85 NN 00 00 00` | Fan 1 target, `NN * 100` RPM |
| `46 86 NN 00 00 00` | Fan 2 target, `NN * 100` RPM |
| `46 84 00 00 00 00` | Automatic control for both fans |

Fan 1 is set through the working WMAE interface. Fan 2 uses the six-byte
ERCD buffer. Cleanup uses WMAE SET fan 1 = 0, which sends the global auto
command. The EC clears a global automatic-mode flag for either manual setter.

FANG indices `0x8104` / `0x8204` read current RPM divided by 100;
`0x8125` / `0x8225` read the targets. In one measurement, FANG and WMAE
both read 2200 RPM for fan 1 and 1900 RPM for fan 2. The control mode
was not recorded. The CLI would reject 1900 RPM as a manual target on
this machine. Drive bytes are at offset `0x02` and flags at `0x06`.
Flags are not independent automatic-mode booleans.

The fixed read-only ERCD query `B3 04 AB 00 00 00` reads EC RAM byte
`0x04ab`. Bit 3 is the shared automatic-control flag. On NLCN37WW it was
observed as `0x08` in auto, `0x00` after setting both fans to 3000 RPM,
and `0x08` immediately after requesting auto again.

In one five-second diagnostic run on model 21LG with BIOS NLCN37WW, a
script set both targets to 3000 RPM. Both fans briefly overshot the target
before settling.

| Elapsed time | Fan 1 (RPM) | Fan 2 (RPM) |
|---|---:|---:|
| 1 s | 2700 | 2700 |
| 2 s | 3100 | 3100 |
| 3–5 s | 3000 | 3000 |

After the script requested automatic control, both targets and measured
speeds fell to zero in this run. Check `control_mode` for `auto` in
`status --brief --json`. The fans can keep spinning under load.

These observations apply to this run only. Different simultaneous targets,
other speeds, longer sessions, thermal emergency overrides and suspend/resume
have not been tested on hardware. Package tests simulate these interfaces.

Sources: [Lenovo BIOS package](https://think.lenovo.com.cn/support/driver/driverdetail.aspx?DEditid=146557)
and [upstream discussion of the Fan2S stub](https://lists.openwall.net/linux-kernel/2026/01/16/1362).

## Development

```sh
make                    # grouped target list
make test               # unittest suite; no EC access
make test ARGS='-k signal -v'
make lint               # Ruff and pre-commit checks
make lint.pre-commit    # workflow, Renovate, metadata, and secret checks
make format             # format sources
make lint.fix           # format and apply safe Ruff fixes
make build              # sdist and wheel in dist/
make install            # install/refresh the CLI with uv tool
make install ARGS=--editable
```

Individual checks are available as `lint.ruff` and `lint.format`; tests also
have a `test.unittest` target. Override `PYTHON`, `RUFF_VERSION`, `RUFF_CMD`,
`PRE_COMMIT_VERSION`, or `PRE_COMMIT_CMD` when needed. `ARGS` is forwarded to
the selected test, build, install, or Ruff-check command. `format` and
`lint.format` do not consume it.

Tests use a simulated EC; they do not open `/proc/acpi/call` or change fan speeds.
GitHub Actions runs the lint, test, and package-build targets on pushes to
`main` and pull requests. Renovate checks dependencies and tooling weekly.

## License

MIT; see [LICENSE](LICENSE). This license covers this project's source code,
not Lenovo firmware or BIOS images.
