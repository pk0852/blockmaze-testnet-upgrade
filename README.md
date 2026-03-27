# Blockmaze Node Upgrade v1.1.0

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Ubuntu](https://img.shields.io/badge/ubuntu-20.04%20%7C%2022.04%20%7C%2024.04-orange.svg)](https://ubuntu.com/)

Automated upgrade script for blockmaze blockchain nodes to version 2.0.0. This repository provides a streamlined upgrade process with Cosmovisor integration for seamless node management.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Monitoring](#monitoring)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Overview

This upgrade script automates the process of upgrading blockmaze blockchain nodes from previous versions to v2.0.0. It handles binary downloads, Cosmovisor configuration, and environment setup with comprehensive error checking and logging.

### Features

- ✅ Automated binary download for supported Ubuntu versions
- ✅ Cosmovisor integration for seamless upgrades
- ✅ Environment validation and setup
- ✅ Comprehensive error handling and logging
- ✅ Support for Ubuntu 20.04, 22.04, and 24.04

## Prerequisites

### System Requirements

| Component | Minimum Requirement |
|-----------|---------------------|
| **CPU** | 4+ physical cores |
| **RAM** | 16GB+ |
| **Storage** | 200GB+ available disk space |
| **Network** | 100+ Mbps bandwidth |
| **OS** | Ubuntu 20.04, 22.04, or 24.04 |

### Dependencies

- `wget` or `curl` (for binary download)
- `cosmovisor` (recommended for upgrade management)
- Active blockmaze node installation

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/pk0852/blockmaze-testnet-upgrade.git
   cd blockmaze-testnet-upgrade
   ```

2. **Verify script permissions:**
   ```bash
   chmod +x upgrade_blockmaze_node.sh
   ```

## Usage

### Running the Upgrade

Execute the upgrade script with appropriate permissions:

```bash
./upgrade_blockmaze_node.sh
```

The script will:
1. Detect your Ubuntu version
2. Download the appropriate binary
3. Configure Cosmovisor upgrade path
4. Set up daemon environment variables
5. Verify the installation

### What the Script Does

- **Environment Setup**: Configures `DAEMON_HOME` and `DAEMON_NAME` variables
- **Binary Management**: Downloads and installs the v2.0.0 binary
- **Cosmovisor Integration**: Creates upgrade path at `$DAEMON_HOME/cosmovisor/upgrades/v2.0.0/`
- **Verification**: Validates binary functionality and permissions

### Post-Installation Verification

After the upgrade script completes, verify the binary version:

```bash
./blockmazed version
```

**Expected output:**
```
2.0.0
```

If the version command returns `2.0.0`, the upgrade was successful. If you see a different version or an error, refer to the [Troubleshooting](#troubleshooting) section.

## Monitoring

### Service Status

Check the blockchain service status:
```bash
systemctl status blockmazechain.service
```

### Real-time Logs

Monitor node logs in real-time:
```bash
journalctl -u blockmazechain.service -f
```

### Log Analysis

View recent logs:
```bash
journalctl -u blockmazechain.service --since "1 hour ago"
```

## Troubleshooting

### Common Issues

**Permission Denied**
```bash
chmod +x upgrade_blockmaze_node.sh
```

**Binary Version Mismatch**
```bash
# Check current version
./blockmazed version

# Should return: 2.0.0
# If not, re-run the upgrade script or check binary integrity
```

**Unsupported OS Version**
- Ensure you're running Ubuntu 20.04, 22.04, or 24.04
- Check version: `lsb_release -a`

**Download Failures**
- Verify internet connectivity
- Check if `wget` or `curl` is installed
- Ensure GitHub releases are accessible

**Cosmovisor Not Found**
- Install Cosmovisor: [Installation Guide](https://docs.cosmos.network/main/tooling/cosmovisor)
- The script will continue without Cosmovisor but manual configuration may be required

### Getting Help

If you encounter issues:
1. Check the [Issues](https://github.com/pk0852/blockmaze-testnet-upgrade/issues) page
2. Review the troubleshooting section above
3. Create a new issue with detailed error logs

## Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Setup

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes and test thoroughly
4. Submit a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---


