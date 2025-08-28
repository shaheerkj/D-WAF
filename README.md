# D-WAF

D-WAF (Web Application Firewall) is a modular security solution designed to protect web applications from a wide range of attacks. It features a reverse proxy server written in Python for request routing, logging, and blocklisting, and a WAF engine written in Go for advanced threat detection and rule enforcement. The project integrates OWASP CRS rules and custom logic to provide robust protection against common vulnerabilities such as SQL injection, XSS, LFI, RFI, and more.

## Features
- Reverse proxy server for traffic management
- Asynchronous request logging
- Blocklist and routing configuration
- Go-based WAF engine for high-performance detection
- Integration with OWASP Core Rule Set
- Modular and extensible architecture

## Directory Structure
- `reverse-proxy-server/`: Python reverse proxy, logging, and blocklist logic
- `waf-engine/`: Go WAF engine, rules, and utilities

## Getting Started
1. Setting up python:
    - Make the virtual env`cd reverse-proxy-server && python -m venv .venv`
    - `pip install -r requirements.txt`
    - `python main.py`
2. You Can Configure blocklist and routing in `reverse-proxy-server/config/`


3. Running the WAF engine
    - `cd waf-engine`
    - `go run .`
    - This will run the waf-engine on localhost:9000 and also available to other devices in the network.

