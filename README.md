# Laptop Diagnostics Tool

A lightweight Windows hardware and system information utility written in **Go (Golang)**. It collects detailed laptop specifications using Windows PowerShell and CIM/WMI, then generates a comprehensive text report.

## Features

The tool collects the following information:

- **Laptop Information:** Manufacturer, model, hostname, system type and serial number.
- **Processor:** CPU name, manufacturer, processor ID, core count, logical processors and clock speeds.
- **Memory (RAM):** Installed memory modules, manufacturer, capacity, speed, total RAM, used RAM and available RAM.
- **Motherboard:** Manufacturer, product, version and serial number.
- **BIOS:** Manufacturer, BIOS version, release date and serial number.
- **Graphics:** GPU name, video processor, driver version, display resolution and refresh rate.
- **Windows:** Edition, version, build number, architecture and installation date.
- **Storage:** Physical disk models, capacity, interfaces, partitions and available disk space.
- **Battery:** Manufacturer, charge level, battery status and design voltage.
- **Network:** Physical network adapters, MAC addresses, manufacturer and connection speed.
- **System Environment:** Computer name, processor architecture and PowerShell version.

## Technology Stack

- Go (Golang)
- Windows PowerShell
- Windows CIM/WMI
- Go Standard Library

No third-party Go packages are required.

## Requirements

- Windows 10 or Windows 11
- Go 1.21 or later (required only for building from source)
- Windows PowerShell
- Administrator privileges are normally not required.

## Installation

### Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/LaptopDiagnostics.git
```

### Navigate to the project

```bash
cd LaptopDiagnostics
```

### Initialize dependencies

```bash
go mod tidy
```

### Run the application

```bash
go run main.go
```

The application collects system information and generates:

```text
laptop_diagnostics.txt
```

## Build Release

Compile the application into a standalone Windows executable:

```bash
go build -trimpath -ldflags="-s -w" -o LaptopDiagnostics.exe .
```

Run the executable:

```powershell
.\LaptopDiagnostics.exe
```

Go does not need to be installed on the target computer to run the compiled executable.

## Project Structure

```text
LaptopDiagnostics/
│
├── main.go
├── go.mod
├── README.md
│
├── LaptopDiagnostics.exe
└── laptop_diagnostics.txt
```

The executable and generated report are created when you build and run the application.

## Output Example

```text
LAPTOP HARDWARE AND SYSTEM DIAGNOSTICS

LAPTOP MANUFACTURER AND MODEL

Manufacturer       : Dell Inc.
Model              : Latitude 5420
Name               : MY-LAPTOP
SystemType         : x64-based PC

PROCESSOR INFORMATION

Name               : Intel Core i5
NumberOfCores      : 4
LogicalProcessors  : 8

MEMORY SUMMARY

InstalledRAM_GB    : 16
AvailableRAM_GB    : 8.5
UsedRAM_GB         : 7.5

WINDOWS INFORMATION

Caption            : Microsoft Windows 11 Pro
OSArchitecture     : 64-bit

END OF DIAGNOSTICS REPORT
```

*Example output only. Actual hardware specifications will vary.*

## Limitations

- Designed specifically for Windows.
- Hardware information availability depends on manufacturer firmware and Windows CIM providers.
- GPU memory reporting may not accurately reflect dedicated or shared VRAM.
- Some battery and hardware details may not be available on every laptop.
- This utility does not currently provide live hardware monitoring or a graphical interface.

## Privacy

The generated report may contain sensitive device identifiers, including serial numbers, UUIDs and MAC addresses. Review the report before sharing it publicly.

## Future Improvements

- [ ] Graphical user interface (GUI)
- [ ] Real-time CPU monitoring
- [ ] Real-time RAM monitoring
- [ ] GPU utilization and detailed VRAM information
- [ ] SSD health and SMART diagnostics
- [ ] Battery health and wear analysis
- [ ] DirectX and audio device information
- [ ] HTML report generation
- [ ] Export reports to JSON and CSV

## License

This project is released under the MIT License.

## Author

Developed with Go (Golang).

If you find this project useful, consider giving it a ⭐ on GitHub.
