# User Guide

Complete guide to using cidrly for network planning and subnet management.

## Table of Contents

- [Getting Started](#getting-started)
- [Basic Concepts](#basic-concepts)
- [Common Workflows](#common-workflows)
- [Advanced Features](#advanced-features)
- [Troubleshooting](#troubleshooting)

## Getting Started

### Installation

```bash
npm install -g cidrly
```

### First Launch

```bash
cidrly
```

On first launch, cidrly presents a welcome screen with quick start options:
- Create new network plan
- Load existing plan
- View keyboard shortcuts

### Creating Your First Network Plan

1. Press `n` to create a new plan
2. Enter network details:
   - Base IP (e.g., `10.0.0.0`)
   - Prefix length (e.g., `16` for /16)
   - Plan name (e.g., "Office Network")
3. Press Enter to confirm

You now have an empty network plan ready for subnet allocation.

## Basic Concepts

### Network Plans

A **network plan** contains:
- Base IP address and prefix (e.g., `10.0.0.0/16`)
- Collection of subnets with VLANs
- Metadata (name, description, tags)

### Subnets

Each **subnet** includes:
- VLAN ID (1-4094)
- VLAN name (e.g., "Management", "Guest WiFi")
- Device count (determines subnet size)
- Calculated IP range
- Available host addresses

### Automatic Subnet Calculation

cidrly automatically calculates optimal subnet sizes using VLSM (Variable Length Subnet Masking):
- Determines minimum prefix length for device count
- Adds 2 addresses for network and broadcast
- Allocates contiguous IP ranges
- Prevents subnet overlap

### VLANs

VLANs organize subnets by function:
- Valid range: 1-4094
- Unique IDs within a plan
- Human-readable names
- Sortable by ID, name, or IP range

## Common Workflows

### Adding Subnets

**Keyboard shortcut**: `a`

1. Press `a` from the dashboard
2. Enter VLAN ID (1-4094)
3. Enter VLAN name (alphanumeric with spaces/hyphens)
4. Enter device count (positive integer)
5. Confirm to add subnet

**Example:**
```
VLAN ID: 10
VLAN Name: Management
Device Count: 50
```

Result: Subnet allocated with /26 prefix (62 hosts)

### Editing Subnets

**Keyboard shortcut**: `e`

1. Press `e` from the dashboard
2. Enter VLAN ID to edit
3. Modify fields (leave blank to keep current value):
   - New VLAN ID
   - New VLAN name
   - New device count
4. Confirm changes

### Removing Subnets

**Keyboard shortcut**: `x`

1. Press `x` from the dashboard
2. Enter VLAN ID to remove
3. Confirm deletion

**Warning**: This action cannot be undone unless you reload from saved file.

### Sorting Subnets

**Keyboard shortcut**: `Space`

Press `Space` to cycle through sort modes:
1. **By VLAN ID** (ascending)
2. **By VLAN Name** (alphabetical)
3. **By IP Range** (network order)

Current sort mode shows in the header.

### Saving Plans

**Keyboard shortcut**: `s`

1. Press `s` from the dashboard
2. Plans save to `~/cidrly/saved-plans/`
3. Filename: `<plan-name>.json`

**Auto-save**: Plans auto-save on:
- Adding subnets
- Editing subnets
- Removing subnets

### Loading Plans

**Keyboard shortcut**: `l`

1. Press `l` from the dashboard
2. Enter plan name (without `.json` extension)
3. Plan loads from `~/cidrly/saved-plans/<name>.json`

### Exporting Plans

**Keyboard shortcut**: `p`

Export network plan to various formats:

1. Press `p` from the dashboard
2. Select export format:
   - **YAML** - Human-readable structured data
   - **CSV** - Spreadsheet-compatible table
   - **JSON** - Machine-readable with full metadata
   - **PDF** - Formatted documentation (requires PDF renderer)

3. Files export to `~/cidrly/exports/`

**Use cases:**
- **YAML**: Documentation, Ansible/Terraform integration
- **CSV**: Import to Excel, network management tools
- **JSON**: API integrations, backup/restore
- **PDF**: Stakeholder reports, architecture documentation

## Advanced Features

### Keyboard Shortcuts

See [Keyboard Shortcuts Reference](Keyboard-Shortcuts) for complete list.

**Essential shortcuts:**
- `a` - Add subnet
- `e` - Edit subnet
- `x` - Remove subnet
- `Space` - Sort subnets
- `s` - Save plan
- `l` - Load plan
- `p` - Export plan
- `?` - Show help
- `q` - Quit

### Preferences

**Keyboard shortcut**: `Shift+P`

Configure cidrly behavior:
- Default theme (dark/light)
- Auto-save interval
- Export directory location
- Validation strictness

Preferences save to `~/cidrly/preferences.json`

### Custom Themes

cidrly supports custom color themes:
- Default theme: Professional blue/green palette
- Dark mode: High contrast for low-light environments
- Light mode: Optimized for bright screens

Change theme via Preferences (`Shift+P`)

### Batch Operations

Add multiple subnets efficiently:

1. Press `a` to add first subnet
2. After confirmation, dialog remains open
3. Add next subnet immediately
4. Press `Esc` to exit batch mode

### Subnet Utilization

Dashboard shows network utilization:
- **Total addresses**: All IPs in base network
- **Allocated**: IPs assigned to subnets
- **Available**: Remaining unallocated IPs
- **Efficiency**: Percentage of used addresses

**Formula**: Efficiency = (Allocated / Total) × 100%

### IP Address Validation

cidrly validates all IP inputs:
- IPv4 format (dotted decimal notation)
- Valid octet ranges (0-255)
- No leading zeros (unless `0.0.0.0`)
- CIDR prefix validation (0-32)

### Conflict Detection

Automatic validation prevents:
- Duplicate VLAN IDs
- Overlapping IP ranges
- Invalid subnet sizes
- Out-of-range device counts

Errors show inline with clear messages.

## Troubleshooting

### Common Issues

#### "Invalid IP address format"

**Cause**: IP address doesn't match IPv4 format.

**Solution**:
- Use dotted decimal notation: `192.168.1.0`
- Ensure octets are 0-255
- No leading zeros (use `10.0.0.0`, not `010.0.0.0`)

#### "VLAN ID already exists"

**Cause**: Attempting to add subnet with duplicate VLAN ID.

**Solution**:
- Use unique VLAN ID within the plan
- Edit existing subnet instead of adding new one
- Remove old subnet first if replacing

#### "Not enough space for subnet"

**Cause**: Base network doesn't have enough IPs for requested device count.

**Solution**:
- Use larger base network prefix (e.g., /16 instead of /24)
- Reduce device count
- Remove unused subnets to free space

#### "File not found" when loading plan

**Cause**: Plan file doesn't exist in `~/cidrly/saved-plans/`

**Solution**:
- Verify plan name spelling (case-sensitive)
- Check file exists: `ls ~/cidrly/saved-plans/`
- Create new plan if file was deleted

#### Keyboard shortcuts not working

**Cause**: Terminal may not pass certain key combinations to application.

**Solution**:
- Try alternative shortcuts (see [Keyboard Shortcuts Reference](Keyboard-Shortcuts))
- Check terminal settings for key binding conflicts
- Use modern terminal emulator (iTerm2, Hyper, Windows Terminal)

#### Export fails with "Permission denied"

**Cause**: No write access to export directory.

**Solution**:
- Check directory permissions: `ls -la ~/cidrly/exports/`
- Create directory manually: `mkdir -p ~/cidrly/exports/`
- Change export location via Preferences

### Getting Help

**In-app help**: Press `?` to show keyboard shortcuts

**Documentation**: Visit [cidrly Wiki](https://github.com/chuckycastle/cidrly/wiki)

**Report bugs**: [GitHub Issues](https://github.com/chuckycastle/cidrly/issues)

**Feature requests**: [GitHub Discussions](https://github.com/chuckycastle/cidrly/discussions)

### Debug Mode

Run cidrly with debug output:

```bash
DEBUG=cidrly:* cidrly
```

Debug logs show:
- State changes
- File operations
- Validation errors
- Calculation details

### Reset Preferences

Delete preferences file to restore defaults:

```bash
rm ~/cidrly/preferences.json
```

Restart cidrly to generate new preferences with defaults.

### Verify Installation

Check cidrly version and health:

```bash
cidrly --version
cidrly --help
```

If commands fail, reinstall:

```bash
npm uninstall -g cidrly
npm install -g cidrly
```

## Best Practices

### Network Planning

1. **Start with larger networks**: Use /16 or /8 for flexibility
2. **Group by function**: Organize VLANs logically (Management: 10-19, Users: 100-199)
3. **Leave room for growth**: Allocate extra capacity for future devices
4. **Document everything**: Use descriptive VLAN names

### Workflow Optimization

1. **Use keyboard shortcuts**: Faster than mouse/trackpad navigation
2. **Save frequently**: Press `s` after major changes (or rely on auto-save)
3. **Sort strategically**: IP range sort shows network layout clearly
4. **Export regularly**: Keep external backups in YAML/CSV format

### Collaboration

1. **Export to YAML**: Share with team for review
2. **Version control**: Store exported YAML in Git repository
3. **Standardize naming**: Agree on VLAN naming conventions
4. **Document changes**: Add notes in plan metadata

---

**Next**: [Keyboard Shortcuts Reference](Keyboard-Shortcuts) | [Examples and Tutorials](Examples)
