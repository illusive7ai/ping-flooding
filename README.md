# Illusive Ping Flood Tool

## Network Stress Testing Utility | ICMP Flood Generator

---

## Table of Contents

1. Overview
2. Features
3. System Requirements
4. Installation
5. Usage Guide
6. Technical Architecture
7. Module Documentation
8. GUI Components
9. Screenshots
10. Troubleshooting
11. Performance Considerations
12. Security Notice
13. Disclaimer
14. License

---

## Overview

The Illusive Ping Flood Tool is a network stress testing utility designed for security professionals and system administrators to assess network resilience against ICMP flood attacks. The tool sends a high volume of ping requests to a specified target IP address or domain, providing real-time statistics on successful and failed requests.

This tool operates at Layer 3 of the OSI model using ICMP echo requests (ping) to simulate network traffic loads. It features a graphical user interface with real-time status updates, configurable ping count and interval settings, and multi-threaded ping execution for efficient packet delivery.

---

## Features

### Core Capabilities

| Feature | Description |
|---------|-------------|
| ICMP Flood Generation | Sends continuous ping requests to target destination |
| Configurable Parameters | Adjustable ping count and interval timing |
| Real-Time Statistics | Live counter display for sent, successful, and failed pings |
| Multi-Threaded Execution | Concurrent ping requests for higher throughput |
| GUI Interface | User-friendly graphical control panel |
| Background Image Support | Customizable visual theme with background image |
| Start/Stop Controls | Manual control over flood initiation and termination |

### Technical Specifications

| Parameter | Default Value | Range |
|-----------|---------------|-------|
| Ping Count | 1000 | 1 - Unlimited |
| Ping Interval | 0.1 seconds | 0.01 - 10 seconds |
| Threading Model | Per-ping thread | Concurrent execution |

### Platform Support

| Operating System | Support Status | Ping Command |
|-----------------|----------------|--------------|
| Windows | Full support | `ping {target} -n 1` |
| Linux | Full support | `ping {target} -c 1` (requires modification) |
| macOS | Full support | `ping {target} -c 1` (requires modification) |

---

## System Requirements

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| Operating System | Windows 10/11, Linux (Ubuntu 20.04+), macOS 11+ |
| Processor | Dual-core 1.5 GHz |
| RAM | 2 GB |
| Disk Space | 50 MB |
| Python Version | 3.7 or higher |
| Network | Internet/LAN connection to target |

### Required Python Packages

| Package | Purpose | Installation Command |
|---------|---------|---------------------|
| tkinter | GUI framework | Included with Python (standard library) |
| PIL/Pillow | Image handling | `pip install Pillow` |
| pystyle | Console styling | `pip install pystyle` |
| threading | Concurrent operations | Included with Python (standard library) |

### Installation Commands

```bash
pip install Pillow pystyle
```

**Note:** tkinter is included with standard Python installations on Windows and macOS. On Linux, you may need to install it separately:

```bash
# Ubuntu/Debian
sudo apt-get install python3-tk

# Fedora
sudo dnf install python3-tkinter

# Arch Linux
sudo pacman -S tk
```

---

## Installation

### Step 1: Install Python

Ensure Python 3.7 or higher is installed on your system:

```bash
python --version
```

### Step 2: Install Required Packages

```bash
pip install Pillow pystyle
```

### Step 3: Download the Tool

Save the Python script as `ping_flood.py` in your desired directory.

### Step 4: Prepare Background Image (Optional)

Place a background image named `71316.png` in the same directory as the script. If the image is not found, the GUI will still function but without background styling.

**Supported image formats:** PNG, JPG, JPEG, BMP, GIF

### Step 5: Run the Application

```bash
python ping_flood.py
```

---

## Usage Guide

### Launching the Application

Execute the script to launch the graphical user interface:

```bash
python ping_flood.py
```

The console will first display a colored ASCII art banner, then the GUI window will appear.

### Console Banner Display

Upon execution, the console shows:

```
██╗██╗     ██╗     ██╗   ██╗███████╗██╗██╗   ██╗███████╗
██║██║     ██║     ██║   ██║██╔════╝██║██║   ██║██╔════╝
██║██║     ██║     ██║   ██║███████╗██║██║   ██║███████╗
██║██║     ██║     ██║   ██║╚════██║██║██║   ██║██     ║
██║███████╗███████╗╚██████╔╝███████║██║╚██████╔╝███████║
╚═╝╚══════╝╚══════╝ ╚═════╝ ╚══════╝╚═╝ ╚═════╝ ╚══════╝    
             ILLUSIVE PING FLOOD TOOL                            
            CREDITS = ILLUSIVEHACKS - CIPHER  
v1

Enter Target IP or Domain:
```

### Step 1: Enter Target

At the console prompt, enter the target IP address or domain name:

**Examples:**
- `192.168.1.1` (Local network target)
- `8.8.8.8` (Public DNS server)
- `example.com` (Domain name)

If no input is provided, the tool uses a default placeholder.

### Step 2: Configure GUI Parameters

After the GUI launches, configure the following settings:

| Field | Description | Example |
|-------|-------------|---------|
| Target (IP or Domain) | Destination for ping requests | 192.168.1.1 |
| Ping Count | Number of pings to send | 1000 |
| Ping Interval (seconds) | Delay between ping requests | 0.1 |

### Step 3: Start Ping Flood

Click the "Start Ping Flood" button. A confirmation dialog will appear:

```
Ping flooding started. Press 'Stop' to stop it.
```

### Step 4: Monitor Statistics

The real-time status panel displays:

| Statistic | Description |
|-----------|-------------|
| Pings Sent | Total number of ping requests initiated |
| Successful Pings | Number of ping requests that received a response |
| Failed Pings | Number of ping requests that timed out or failed |

### Step 5: Stop Ping Flood

Click the "Stop Ping Flood" button at any time to terminate the flood. A confirmation dialog will appear:

```
Ping flooding stopped.
```

---

## Technical Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         Main Thread (GUI)                       │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                      tkinter Mainloop                       ││
│  │  - Event handling                                           ││
│  │  - UI updates                                               ││
│  │  - Button callbacks                                         ││
│  └─────────────────────────────────────────────────────────────┘│
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                   Start Ping Flood Button                   ││
│  │  - Validates inputs                                         ││
│  │  - Resets counters                                          ││
│  │  - Creates daemon thread                                    ││
│  └─────────────────────────────────────────────────────────────┘│
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                 Ping Flood Thread (Daemon)                  ││
│  │  ┌─────────────────────────────────────────────────────────┐││
│  │  │  For each ping in range(count):                         │││
│  │  │    │                                                    │││
│  │  │    ├── Check stop_flag                                  │││
│  │  │    ├── Create new thread for ping()                     │││
│  │  │    ├── Start ping thread                                │││
│  │  │    ├── Sleep for interval                               │││
│  │  │    └── Increment sent_pings counter                     │││
│  │  └─────────────────────────────────────────────────────────┘││
│  └─────────────────────────────────────────────────────────────┘│
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                    Individual Ping Threads                  ││
│  │  ┌─────────────────────────────────────────────────────────┐││
│  │  │  ping(target):                                          │││
│  │  │    │                                                    │││
│  │  │    ├── Execute os.system(f"ping {target} -n 1")         │││
│  │  │    ├── Check return code (0 = success)                  │││
│  │  │    ├── Increment successful_pings or failed_pings       │││
│  │  │    └── Call update_status()                             │││
│  │  └─────────────────────────────────────────────────────────┘││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

### Threading Model

| Component | Thread Type | Purpose |
|-----------|-------------|---------|
| Main Application | Primary | GUI event loop |
| Flood Controller | Daemon | Orchestrates ping sequence |
| Individual Pings | Multiple daemon | Each ping in separate thread |

### Variables and Scope

| Variable | Scope | Description |
|----------|-------|-------------|
| `sent_pings` | Global | Total ping requests initiated |
| `successful_pings` | Global | Successful ping responses |
| `failed_pings` | Global | Failed ping attempts |
| `stop_flag` | Global | Control flag for flood termination |
| `TARGET` | Global | Target IP or domain |
| `PING_COUNT` | Global | Number of pings to send |
| `PING_INTERVAL` | Global | Delay between ping requests |

---

## Module Documentation

### ping(target)

**Purpose:** Send a single ICMP echo request to the specified target.

**Parameters:**
- `target` (str): IP address or domain name

**Returns:** None (updates global counters)

**Process:**
1. Execute system ping command
2. Check return code (0 = success)
3. Increment appropriate global counter
4. Trigger GUI status update

**Platform-Specific Commands:**

| Platform | Command |
|----------|---------|
| Windows | `ping {target} -n 1` |
| Linux | `ping {target} -c 1` |
| macOS | `ping {target} -c 1` |

### ping_flood(target, count, interval)

**Purpose:** Orchestrate the flood sequence by spawning individual ping threads.

**Parameters:**
- `target` (str): IP address or domain name
- `count` (int): Number of pings to send
- `interval` (float): Delay in seconds between ping initiations

**Returns:** None

**Process:**
1. Loop for range(count)
2. Check stop_flag before each iteration
3. Create and start new thread for ping()
4. Sleep for interval duration
5. Increment sent_pings counter
6. Call update_status()

### update_status()

**Purpose:** Update the GUI labels with current ping statistics.

**Parameters:** None

**Returns:** None

**Process:**
1. Update sent_label text
2. Update successful_label text
3. Update failed_label text

### start_ping_flood()

**Purpose:** Initialize and start the ping flood sequence.

**Parameters:** None (uses global variables and GUI input values)

**Returns:** None

**Process:**
1. Reset counters to zero
2. Reset stop_flag to False
3. Read target from GUI entry
4. Parse ping count and interval
5. Validate inputs
6. Disable start button
7. Enable stop button
8. Create and start daemon thread for ping_flood()
9. Show confirmation message

### stop_ping_flood()

**Purpose:** Terminate the active ping flood sequence.

**Parameters:** None

**Returns:** None

**Process:**
1. Set stop_flag to True
2. Enable start button
3. Disable stop button
4. Show confirmation message

### resize_bg(event)

**Purpose:** Dynamically resize background image to match window dimensions.

**Parameters:**
- `event` (tkinter Event): Contains new window dimensions

**Returns:** None

**Process:**
1. Resize original image to event.width x event.height
2. Update bg_label with resized image
3. Maintain image reference to prevent garbage collection

---

## GUI Components

### Window Specifications

| Property | Value |
|----------|-------|
| Title | "Ping Flood GUI" |
| Dimensions | 700 x 500 pixels |
| Resizable | Yes (with background scaling) |

### Input Fields

| Field | Widget Type | Default Value |
|-------|-------------|---------------|
| Target (IP or Domain) | Entry | User-supplied or placeholder |
| Ping Count | Entry | 1000 |
| Ping Interval (seconds) | Entry | 0.1 |

### Status Display Labels

| Label | Background Color | Display Format |
|-------|------------------|----------------|
| Pings Sent | Light Gray | "Pings Sent: {count}" |
| Successful Pings | Blue | "Successful Pings: {count}" |
| Failed Pings | Red | "Failed Pings: {count}" |

### Control Buttons

| Button | Color | Initial State | Action |
|--------|-------|---------------|--------|
| Start Ping Flood | Dark Green | Normal | Initiates flood |
| Stop Ping Flood | Dark Red | Disabled | Terminates flood |

### Background Image

| Property | Details |
|----------|---------|
| Default Filename | `71316.png` |
| Placement | Full window, behind all widgets |
| Scaling | Dynamic with window resize |
| Fallback | GUI functions without image |

---

## Screenshots

### Screenshot 1: Main Application Interface

![screenshot](main2.jpg)

*Description: The Illusive Ping Flood Tool GUI window showing all interface components. The background image is visible behind the form elements. The input fields for Target, Ping Count, and Ping Interval are populated with default values. The status labels display zeros. The green "Start Ping Flood" button is enabled while the red "Stop Ping Flood" button is disabled. The window title bar shows "Ping Flood GUI".*

**Capture instructions:** Run the script with `python ping_flood.py`. Ensure the background image file `71316.png` is present in the same directory. Wait for the GUI to load completely. Capture the entire window showing all input fields, status labels, and both buttons. The console window with the ASCII banner may be captured separately or minimized for the screenshot.

**Optional Console Banner Capture:**

![screenshot](main.jpg)

*Description: The console window displaying the colored ASCII art banner for Illusive Ping Flood Tool, showing the stylized "ILLUSIVE" text, credits line, version indicator, and the target input prompt.*

---

## Troubleshooting

### Common Issues and Solutions

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| ModuleNotFoundError: No module named 'PIL' | Pillow not installed | Run `pip install Pillow` |
| ModuleNotFoundError: No module named 'pystyle' | pystyle not installed | Run `pip install pystyle` |
| _tkinter.TclError: no display name | Linux without X11 | Use SSH with X forwarding or run locally |
| Background image not showing | Missing 71316.png | Add image file or comment out background code |
| Ping command not found | Linux/macOS environment | Modify command to use `-c 1` flag instead of `-n 1` |
| Permission denied (Linux/macOS) | Requires elevated privileges | Run with `sudo python ping_flood.py` |
| GUI freezes during flood | Excessive thread creation | Reduce ping count or increase interval |
| High CPU usage | Too many concurrent threads | Interval should be >= 0.05 seconds |
| No ping responses | Firewall blocking ICMP | Check firewall settings on target and source |

### Platform-Specific Modifications

**For Linux/macOS Compatibility:**

Modify the ping command in the `ping()` function:

```python
# Replace Windows command:
response = os.system(f"ping {target} -n 1")

# With Linux/macOS command:
response = os.system(f"ping {target} -c 1")
```

**For Cross-Platform Detection:**

```python
import platform

def ping(target):
    global successful_pings, failed_pings
    
    if platform.system().lower() == "windows":
        cmd = f"ping {target} -n 1"
    else:
        cmd = f"ping {target} -c 1"
    
    response = os.system(cmd)
    # ... rest of function
```

### Debugging Tips

**Enable verbose output:**

Add print statements to track execution:

```python
def ping(target):
    print(f"Pinging {target}...")
    response = os.system(f"ping {target} -n 1")
    print(f"Return code: {response}")
```

**Check thread count:**

```python
import threading
print(f"Active threads: {threading.active_count()}")
```

**Test ping command manually:**

```bash
# Windows
ping 8.8.8.8 -n 1

# Linux/macOS
ping 8.8.8.8 -c 1
```

---

## Performance Considerations

### Thread Management

| Consideration | Impact | Recommendation |
|---------------|--------|----------------|
| Thread creation overhead | Each ping spawns a new thread | Acceptable for <10,000 pings |
| Memory usage | Threads persist briefly | Garbage collected after completion |
| CPU utilization | High with very short intervals | Minimum interval: 0.05 seconds |
| Network saturation | Packet flooding may cause loss | Monitor successful/failed ratio |

### Optimal Settings

| Scenario | Recommended Count | Recommended Interval |
|----------|------------------|---------------------|
| Light testing | 100 | 0.5 seconds |
| Moderate testing | 1,000 | 0.1 seconds |
| Stress testing | 10,000 | 0.05 seconds |
| Network diagnostics | 10 | 1.0 second |

### Limitations

| Limitation | Description |
|------------|-------------|
| No SYN flood | ICMP only, not TCP-based |
| Rate limiting | System ping command has natural limits |
| No spoofing | Uses source IP of executing machine |
| Windows focus | Command syntax optimized for Windows |

---

## Security Notice

**IMPORTANT: This tool is for authorized testing only.**

The Illusive Ping Flood Tool is designed for:

- Authorized penetration testing
- Network infrastructure stress assessment
- Educational purposes in controlled environments
- Internal network diagnostics

**Users must:**

1. Obtain written permission before testing any system
2. Comply with all applicable laws and regulations
3. Only test systems they own or are authorized to test
4. Respect network usage policies
5. Not use for denial-of-service attacks against unauthorized targets

**Legal Warning:**

- Unauthorized network flooding may violate computer fraud laws
- Many jurisdictions classify unauthorized ping floods as a criminal offense
- Internet Service Providers may terminate service for abuse
- Cloud providers prohibit未经授权的 stress testing

The developers assume no liability for misuse of this tool.

---

## Disclaimer

1. **Educational Purpose:** This tool is provided for educational and authorized security testing purposes only.

2. **No Warranty:** The software is provided "AS IS" without warranty of any kind.

3. **User Responsibility:** Users are solely responsible for compliance with all applicable laws.

4. **Network Impact:** Flooding can cause network degradation or denial of service.

5. **Detection:** ICMP floods are easily detectable by network monitoring systems.

6. **Not for Malicious Use:** This tool must not be used for unauthorized attacks.

---

## License

This tool is provided for educational and authorized security testing purposes only.

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| v1 | 2026 | Initial release - GUI interface, threading, real-time stats |

---

## File Structure

```
ping_flood.py          # Main application script
71316.png              # Background image (optional)
```

---

## Acknowledgments

- ILLUSIVEHACKS for development
- CIPHER for contributions
- Python tkinter team for GUI framework
- Pillow developers for image handling

---

## Contact

For issues, suggestions, or inquiries, please contact the developers through official channels.

---
