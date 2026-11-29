# ChromeOS technical notes

Operational diagnostics, repairs, and update-persistence checks for the ChromeOS host.

## Documentation

- [Fizz disk-space audit and recovery plan (2026-11-29)](docs/fizz-disk-space-audit-20261129.md) — 97% stateful usage, Termina resize limits, Crostini cache/history findings, and guarded remediation.

- [Python 3.11 shared-library repair and update persistence](docs/python-3.11-linker-update-persistence.md) — root cause, confirmed repair, ChromeOS A/B partitions, validation and outstanding risks.

- [Tesseract for ChromeOS Fizz](docs/tesseract-chromeos.md) — GitHub Actions build, runtime packaging, and host verification.

> No ChromeOS update, reboot, boot-slot change, or automatic startup repair is performed by this repository.
