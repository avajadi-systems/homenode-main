# HomeNode - Smart Home Monitoring System

HomeNode is a comprehensive IoT system for home automation and monitoring, featuring specialized nodes for different areas of your home.

## Project Structure

This main repository orchestrates the entire HomeNode ecosystem using Git submodules:

- **Water Node Hardware** - Specialized hardware for water system monitoring
- **Window Node Hardware** - Hardware for automated window control and monitoring
- **Shared Software** - Common firmware, backend services, and user interfaces

## Repository Organization

The project is organized into separate repositories for better modularity and development workflow:

```
homenode-main/                    (This repository)
├── hardware/
│   ├── water-node/              (submodule: homenode-water-hardware)
│   └── window-node/             (submodule: homenode-window-hardware)
└── software/                    (submodule: homenode-software)
```

## Node Types

### Water Node
- Water level and flow monitoring
- Leak detection
- Water quality sensing
- Irrigation control
- Pool/spa automation

### Window Node
- Automated window operation
- Environmental monitoring
- Security integration
- Weather-responsive control
- Energy optimization

## Getting Started

### Clone with Submodules
```bash
git clone --recurse-submodules https://github.com/your-org/homenode-main.git
cd homenode-main
```

### Initialize Submodules (if already cloned)
```bash
git submodule update --init --recursive
```

### Quick Setup
```bash
./scripts/setup-dev-environment.sh
```

## Development Workflow

1. **Hardware Development**: Work in specific hardware repositories
2. **Software Development**: Work in the software repository
3. **Integration**: Use this main repository for system-wide integration
4. **Releases**: Tag releases here after testing complete system

## Documentation

- [System Architecture](docs/architecture.md)
- [Hardware Design Guidelines](docs/hardware-guidelines.md)
- [Software Development Guide](docs/software-guide.md)
- [Deployment Instructions](docs/deployment.md)
- [Contributing Guidelines](docs/contributing.md)

## Directories

- `docs/` - Project-wide documentation
- `config/` - System configuration templates
- `scripts/` - Automation and setup scripts
- `deployments/` - Deployment configurations and Docker files

## Contributing

Please see [CONTRIBUTING.md](docs/contributing.md) for guidelines on contributing to the HomeNode project.

## License

[License information]