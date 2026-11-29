# Datum Project Simulator

Simulation, risk and schedule intelligence for Oracle Primavera P6 schedules, running on your own PC. Datum is an external tool for P6 Professional: install it once and launch it from the P6 Tools menu on the project you are working in. It also reads P6 EPPM and XER / P6 XML exports.

Website: https://datumsimulator.com

## Download

Get the latest installer from [Releases](https://github.com/ConnorProjectDataVisuals/DatumSimulationSuite/releases/latest). Choose the file ending in `_x64-setup.exe`. Every download includes a 30-day free trial; then US$5 per month for 2 PCs.

## Check your download

Each release lists SHA-256 checksums in `SHA256SUMS.txt`. In PowerShell run `Get-FileHash <installer>.exe -Algorithm SHA256` and compare. Each release also includes a software bill of materials (CycloneDX) and a dependency audit report.

## Security

Report vulnerabilities to info@dalydatadynamics.com with the subject "Security". Details: https://datumsimulator.com/security/

## License

Datum Project Simulator is commercial software by Daly Data Dynamics LLC, licensed under the [End User License Agreement](https://datumsimulator.com/eula/). This repository hosts release downloads only; it does not contain source code.

Oracle, Primavera and P6 are registered trademarks of Oracle and/or its affiliates. Datum is not affiliated with, endorsed or sponsored by Oracle.

## For IT teams

- Installs per user, no admin rights. Silent install: `<installer>.exe /S`
- - Read-only with P6 project data; P6 passwords are never stored
  - - Project data stays on the PC. The only internet traffic is a daily license check with `api.polar.sh`
