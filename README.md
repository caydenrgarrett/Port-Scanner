# Port Scanner <br>

![image alt](https://store-images.s-microsoft.com/image/apps.26109.14105894293422234.0e6ff637-763c-4e03-aeca-ad6e5dd22e74.70e79e2d-8d19-4aab-b266-3d76f973a84d)

A simple Python port scanner that checks for open ports on a target host.

## Description

This port scanner uses Python's `socket` library to scan a range of ports on a target host and identify which ports are open. It's designed as a basic network scanning tool for educational purposes.

## Features

- Scans ports 1-1024 (common port range)
- Configurable timeout (0.5 seconds)
- Simple and lightweight implementation
- Prints open ports to the console

## Requirements

- Python 3.x
- No external dependencies (uses only Python standard library)

## Usage

1. Edit `port_scanner.py` to change the target host:
   ```python
   target = "scanme.nmap.org"  # Change to your target
   ```

2. Run the scanner:
   ```bash
   python port_scanner.py
   ```

3. The scanner will output open ports in the format:
   ```
   Port 22: Open
   Port 80: Open
   ...
   ```

## How It Works

The scanner:
1. Iterates through ports 1-1024
2. Creates a TCP socket connection for each port
3. Sets a timeout of 0.5 seconds to avoid hanging on closed ports
4. Attempts to connect using `connect_ex()` which returns 0 on success
5. Prints any open ports found
6. Closes the socket connection

## Configuration

You can modify the following parameters in `port_scanner.py`:

- **Target host**: Change `target` variable to scan different hosts
- **Port range**: Modify `range(1, 1025)` to scan different port ranges
- **Timeout**: Adjust `s.settimeout(0.5)` to change connection timeout (in seconds)

## Notes

- **Legal Use Only**: Only scan hosts you own or have explicit permission to scan
- **Rate Limiting**: This scanner doesn't implement rate limiting. For production use, consider adding delays between scans
- **Performance**: Scanning 1024 ports sequentially may take some time depending on network conditions

## Example Output

```
Port 22: Open
Port 80: Open
Port 9929: Open
```

## License

This project is provided as-is for educational purposes.

