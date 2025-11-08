# cidrly Developer Wiki

Welcome to the cidrly developer documentation! This wiki provides technical information for contributors and developers.

**Current Version:** v0.4.0 (2025-11-08)

## About cidrly

cidrly is a network architecture and design planning CLI tool with automatic subnet calculations, VLAN management, manual network address editing, auto-fit subnet allocation, and an interactive terminal dashboard.

## What's New in v0.4.0

### Major Features
- **Manual Network Address Editing** - Lock specific network addresses for fixed IP requirements
- **Auto-Fit Subnet Allocation** - Automatically allocate subnets into available IP blocks with best-fit bin-packing
- **ModifyDialog Menu** - Unified 'm' key for accessing subnet modification options
- **Dynamic Column Widths** - Responsive column sizing based on terminal width and visibility
- **106x31 Terminal Support** - Optimized for smaller terminals with compact column widths

### Improvements
- Description column expanded to 30 characters
- Network column now 19 characters (accommodates `*` lock indicator)
- Footer dynamic positioning on terminal resize
- Notification system improvements with overlay mode
- Error boundaries for crash prevention

## Documentation

### For Contributors

- **[Architecture](Architecture)** - Technical design, component layers, and architectural patterns
- **[Contributing](Contributing)** - Development workflow, code standards, testing guidelines, and PR process
- **[Beta Testing](Beta-Testing)** - Testing guidelines, feedback process, and known limitations

### For Users

- **[User Guide](User-Guide)** - Getting started, basic concepts, common workflows, and best practices
- **[Keyboard Shortcuts](Keyboard-Shortcuts)** - Complete reference for all keyboard shortcuts
- **[Examples and Tutorials](Examples)** - Practical examples and integration guides

### Tutorials

- **[Tutorial: Getting Started](Tutorial:-Getting-Started)** - Create your first network plan
- **[Tutorial: Campus Network Design](Tutorial:-Campus-Network-Design)** - Multi-building campus network
- **[Tutorial: Data Center Planning](Tutorial:-Data-Center-Planning)** - Data center with tier isolation
- **[Tutorial: Multi-VLAN Configuration](Tutorial:-Multi-VLAN-Configuration)** - Enterprise VLAN organization
- **[Tutorial: Advanced Features](Tutorial:-Advanced-Features)** - Power user features and optimization

Quick reference also available in the [main README](https://github.com/chuckycastle/cidrly#readme).

## Quick Links

- [GitHub Repository](https://github.com/chuckycastle/cidrly)
- [Issues & Bug Reports](https://github.com/chuckycastle/cidrly/issues)
- [Releases & Changelog](https://github.com/chuckycastle/cidrly/releases)
- [NPM Package](https://www.npmjs.com/package/cidrly)

## Getting Started

**Requirements:** Node.js 24.0.0 or higher

To contribute to cidrly:

1. Fork the repository
2. Read the [Contributing Guide](Contributing)
3. Check the [Architecture](Architecture) documentation
4. Submit a pull request

## Support

For questions or issues, please open an issue on GitHub.
