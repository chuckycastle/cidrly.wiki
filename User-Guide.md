# User Guide

Complete guide to using cidrly v0.5.0 for network planning and subnet management.

## Table of Contents

- [Getting Started](#getting-started)
- [Basic Concepts](#basic-concepts)
  - [Subnet Overlap Detection](#subnet-overlap-detection)
- [Common Workflows](#common-workflows)
- [Advanced Features](#advanced-features)
  - [Manual Network Locking](#manual-network-locking)
  - [Auto-Fit Blocks](#auto-fit-blocks)
  - [Import Plans](#import-plans)
- [Troubleshooting](#troubleshooting)

## Getting Started

### Installation

**Homebrew (macOS/Linux):**
```bash
brew tap chuckycastle/cidrly
brew install cidrly
```

**NPM (All Platforms):**
```bash
npm install -g cidrly
```

### First Launch

```bash
cidrly
```

On first launch, cidrly presents a welcome screen with options to:
- Create new network plan
- Load existing plan from `~/cidrly/saved-plans/`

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
- Growth percentage for capacity planning (default: 100%)
- Column visibility and order preferences

### Subnets

Each **subnet** includes:
- VLAN ID (1-4094)
- VLAN name (e.g., "Management", "Guest WiFi")
- Device count (expected number of devices)
- Optional description (max 200 characters)
- Calculated network address, CIDR, and usable hosts

### Automatic Subnet Calculation

Press `c` to calculate optimal subnet allocation using VLSM (Variable Length Subnet Masking):
- Sorts subnets by size (Largest First allocation)
- Determines minimum prefix length for device count
- Accounts for network and broadcast addresses
- Allocates contiguous IP ranges
- Prevents subnet overlap
- Aligns subnets on CIDR boundaries

### Subnet Overlap Detection

**New in v0.3.2**: cidrly automatically detects and prevents subnet overlaps during calculation.

**How it works**:
- Validates each subnet doesn't overlap with existing subnets
- Checks for complete overlaps (one subnet entirely contains another)
- Checks for partial overlaps (subnets share some IP addresses)
- Displays conflict warnings with specific subnet names

**Overlap checking workflow**:
1. Add or edit subnets
2. Press `c` to calculate
3. If overlaps detected, calculation aborts with error message
4. Review conflicting subnets and resolve by adjusting base network or device counts
5. Recalculate after resolving conflicts

**Interpreting overlap warnings**:
- "Complete overlap": One subnet's range fully contains another
- "Partial overlap": Subnets share some but not all IP addresses
- Warning shows both subnet names involved in conflict

**Common causes**:
- Base network too small for requested subnets
- Manual IP address changes creating conflicts
- Importing configurations with existing overlaps

VLSM allocation inherently prevents overlaps during automatic calculation. Overlap detection provides validation and catches configuration errors.

### Growth Percentage

**Growth percentage** (default: 100%) doubles your expected device count for capacity planning:
- Expected devices: User-specified count
- Planned devices: Expected × (1 + Growth%)
- Example: 50 expected devices at 100% growth = 100 planned devices

Adjust growth via Preferences (`p` key).

### Dual Efficiency Metrics

cidrly shows two efficiency metrics:

**Supernet Efficiency** - How well the smallest supernet containing all subnets fits the base network:
```
Supernet Efficiency = (Supernet Size / Base Network Size) × 100%
```

**Range Efficiency** - How efficiently allocated subnets use the IP space from first to last subnet:
```
Range Efficiency = (Total Allocated / IP Range Span) × 100%
```

Both metrics help identify wasted IP space and optimization opportunities.

## Common Workflows

### Navigation Modes

cidrly has two navigation modes:

**Row Mode** (default):
- Navigate subnets with `↑`/`↓` or `k`/`j` (vim)
- Navigation wraps around: up at row 0 goes to last row, down at last row goes to row 0
- Select subnet to view, edit, or delete
- Press `Tab` or `t` to enter header mode

**Header Mode**:
- Navigate columns with `←`/`→` or `h`/`l` (vim)
- Press `Enter` or `Space` to sort by selected column
- Press `Tab`, `t`, `Esc`, or `q` to exit header mode

### Adding Subnets

**Keyboard shortcut**: `a`

1. Press `a` from the dashboard
2. Enter VLAN ID (1-4094)
3. Enter VLAN name (alphanumeric with spaces/hyphens)
4. Enter expected device count (positive integer)
5. Enter optional description (max 200 characters, or leave blank)
6. Confirm to add subnet

**Example:**
```
VLAN ID: 10
VLAN Name: Management
Expected Devices: 50
Description: Network infrastructure and admin access
```

After adding, press `c` to calculate subnet allocation.

### Editing Subnets

**Keyboard shortcut**: `e`

1. Press `e` from the dashboard
2. Select subnet from list (arrow keys + Enter)
3. Modify fields (leave blank to keep current value):
   - New VLAN ID
   - New VLAN name
   - New expected device count
   - New description
4. Confirm changes
5. Press `c` to recalculate

### Removing Subnets

**Keyboard shortcut**: `d`

1. Press `d` from the dashboard
2. Select subnet from list
3. Confirm deletion

**Note**: Plan auto-saves, but you can reload from file if needed.

### Calculating Network Plan

**Keyboard shortcut**: `c`

Press `c` to trigger VLSM calculation:
- Allocates IP ranges to all subnets
- Shows supernet and range efficiency
- Updates subnet table with network addresses and CIDR

Always calculate after adding/editing subnets.

### Sorting Columns

**Keyboard shortcuts**: `Tab` → `←`/`→` → `Enter`/`Space`

1. Press `Tab` to enter header mode
2. Use `←`/`→` (or `h`/`l`) to select column
3. Press `Enter` or `Space` to sort
4. Press again to toggle ascending/descending
5. Press `Tab`, `Esc`, or `q` to exit header mode

**Sortable columns**:
- Name (VLAN name)
- VLAN (VLAN ID)
- Expected (expected devices)
- Planned (planned devices with growth)
- Network (network address)
- CIDR (subnet prefix)
- Capacity (usable host addresses)
- Description

### Column Visibility Configuration

**Keyboard shortcut**: `p` → Select "Configure Columns"

1. Press `p` to open preferences
2. Select "Configure Columns"
3. Navigate columns with `↑`/`↓`
4. Press `Space` to toggle visibility (Name is locked)
5. Use `←`/`→` to reorder columns
6. Press `Enter` to save

Hidden columns are not displayed but can be shown later.

### Saving Plans

**Keyboard shortcut**: `s`

Press `s` to save current plan to `~/cidrly/saved-plans/<name>.json`

**Auto-save**: Plans automatically save after:
- Adding subnet
- Editing subnet
- Deleting subnet
- Calculating network plan
- Changing preferences

### Loading Plans

**Keyboard shortcut**: `l`

1. Press `l` from the dashboard
2. Select plan from file picker
3. Plan loads with all subnets and preferences

### Exporting Plans

**Keyboard shortcut**: `x`

Export network plan to various formats:

1. Press `x` from the dashboard
2. Select export format:
   - **YAML** - Infrastructure as Code workflows
   - **CSV** - Spreadsheet compatibility with metadata headers
   - **PDF** - Documentation and reports
   - **Terraform** - AWS, Azure, GCP configurations
   - **Vendor Configs** - Cisco IOS/NX-OS, Juniper JunOS, Arista EOS, FortiGate, Netgear, Ubiquiti

3. Files export to `~/cidrly/exports/`

**Export content**:
- Network plan metadata (name, base IP, prefix, growth percentage)
- All subnet details (VLAN, name, devices, description, network, CIDR)
- Supernet and range efficiency metrics

**Use cases:**
- **YAML**: Ansible playbooks, infrastructure as code
- **CSV**: Import to Excel, network management tools
- **PDF**: Stakeholder presentations, architecture documentation
- **Terraform**: Deploy subnets directly to cloud providers
- **Vendor configs**: Configure switches and routers directly

### Viewing Subnet Details

**Keyboard shortcut**: `i` or `Enter` (in row mode)

1. Select subnet with `↑`/`↓`
2. Press `i` or `Enter`
3. View detailed information:
   - VLAN ID and name
   - Expected and planned devices
   - Network address and CIDR
   - Usable hosts and broadcast address
   - Description (if set)

Press `Esc` or `q` to close.

## Advanced Features

### Growth Percentage Adjustment

**Keyboard shortcut**: `p` → Select "Adjust Growth"

Configure capacity planning multiplier:
1. Press `p` to open preferences
2. Select "Adjust Growth"
3. Enter growth percentage (0-200%)
4. Plan automatically recalculates

**Examples:**
- 0% growth: No capacity planning (planned = expected)
- 50% growth: 1.5x capacity (50 expected → 75 planned)
- 100% growth: 2x capacity (50 expected → 100 planned)
- 200% growth: 3x capacity (50 expected → 150 planned)

Growth percentage persists per-plan.

### Vim Navigation

Hidden vim-style navigation is available:
- `k` - Move up (↑)
- `j` - Move down (↓)
- `h` - Move left (← in header mode)
- `l` - Move right (→ in header mode, or Load in row mode)
- `t` - Toggle header mode (Tab)

These shortcuts work identically to arrow keys but are not shown in the footer.

### Context-Aware Keys

Some keys have dual purposes based on mode:

**`q` key**:
- Row mode: Quit application
- Header mode: Exit header mode
- Dialog mode: Close dialog

**`l` key**:
- Row mode: Load plan
- Header mode: Move right

### Base IP Change

**Keyboard shortcut**: `b`

Change base network without recreating plan:
1. Press `b`
2. Enter new base IP address
3. Enter new prefix length
4. Plan recalculates automatically

Useful when migrating networks or correcting initial allocation.

### Subnet Descriptions

Add context to subnets with descriptions (v0.3.0+):
- Set during Add or Edit operations
- Max 200 characters
- Visible in subnet info dialog
- Exported to CSV and YAML
- Optional Description column in table

### Column Reordering

Customize table layout:
1. Open Configure Columns dialog (`p` → Configure Columns)
2. Navigate to desired column
3. Use `←`/`→` to reorder
4. Name column cannot be reordered (locked first)
5. Press `Enter` to save

Column order persists across sessions.

### Manual Network Locking

**Keyboard shortcut**: `m`

Lock specific subnets to fixed network addresses:

1. Press `m` from the dashboard
2. Select "Lock Network" from menu
3. Select subnet to lock
4. Enter the fixed network address
5. Locked subnets retain their address during recalculation

**Use cases:**
- Reserve specific IP ranges for legacy systems
- Maintain existing network assignments during migration
- Prevent accidental reallocation of critical subnets

Locked subnets are marked with a lock indicator in the table. Use `m` → "Unlock Network" to remove the lock.

### Auto-Fit Blocks

**Keyboard shortcut**: `f`

Allocate subnets to specific IP blocks:

1. Press `f` from the dashboard
2. Define target IP blocks (e.g., 10.1.0.0/24, 10.2.0.0/24)
3. Select subnets to auto-fit
4. cidrly allocates subnets within the specified blocks

**Use cases:**
- Organize subnets into geographic or functional regions
- Enforce IP allocation policies
- Integrate with existing network infrastructure

### Import Plans

**Keyboard shortcut**: `i`

Import network plans from external sources:

1. Press `i` from the dashboard
2. Select import format:
   - **CSV** - Import from spreadsheets
   - **YAML** - Import from IaC configurations
   - **Vendor Configs** - Cisco IOS/NX-OS, Juniper JunOS, Arista EOS, FortiGate, Netgear, Ubiquiti
3. Select file to import
4. Review imported subnets
5. Press `c` to calculate allocation

**CSV Format**:
```csv
VLAN,Name,Expected Devices,Description
10,Management,50,Network infrastructure
100,Employees,200,Employee workstations
```

**YAML Format**:
```yaml
subnets:
  - vlan: 10
    name: Management
    expected_devices: 50
    description: Network infrastructure
```

**Vendor Config Import**:
Extract subnet and VLAN information from existing switch/router configurations.

## Troubleshooting

### Common Issues

#### "Invalid IP address format"

**Cause**: IP address doesn't match IPv4 format or has leading zeros.

**Solution**:
- Use dotted decimal notation: `192.168.1.0`
- Ensure octets are 0-255
- No leading zeros: `10.0.0.0` not `010.0.0.0`

#### "VLAN ID already exists"

**Cause**: Attempting to add subnet with duplicate VLAN ID.

**Solution**:
- Use unique VLAN ID within the plan
- Edit existing subnet instead of adding new one

#### "Not enough space for subnet"

**Cause**: Base network doesn't have enough IPs for requested device count.

**Solution**:
- Use larger base network prefix (e.g., /16 instead of /24)
- Reduce expected device count or growth percentage
- Remove unused subnets to free space

#### "File not found" when loading plan

**Cause**: Plan file doesn't exist in `~/cidrly/saved-plans/`

**Solution**:
- Verify file exists: `ls ~/cidrly/saved-plans/`
- Check plan name spelling (case-sensitive)
- Create new plan if file was deleted

#### Keyboard shortcuts not working

**Cause**: Terminal may not pass certain key combinations.

**Solution**:
- Use modern terminal emulator (iTerm2, Hyper, Windows Terminal)
- Check terminal settings for key binding conflicts
- Try vim alternatives (`k`/`j` instead of `↑`/`↓`)

#### Export fails with "Permission denied"

**Cause**: No write access to export directory.

**Solution**:
- Check directory permissions: `ls -la ~/cidrly/exports/`
- Create directory manually: `mkdir -p ~/cidrly/exports/`

### Getting Help

**In-app help**: Press `?` to view wiki documentation links

**Documentation**: [cidrly Wiki](https://github.com/chuckycastle/cidrly/wiki)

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

Delete preferences to restore defaults:

```bash
rm ~/cidrly/saved-plans/<plan-name>.json
```

Or edit JSON file manually to adjust specific preferences.

### Verify Installation

Check cidrly version:

```bash
cidrly --version
```

If command fails, reinstall:

```bash
npm uninstall -g cidrly
npm install -g cidrly
```

## Best Practices

### Network Planning

1. **Start with larger networks**: Use /16 or /8 for flexibility
2. **Group by function**: Organize VLANs logically (Management: 10-19, Users: 100-199)
3. **Use growth percentage**: Plan for future expansion (default 100% is reasonable)
4. **Document subnets**: Use description field for context
5. **Calculate frequently**: Press `c` after any changes to see results

### Workflow Optimization

1. **Use keyboard shortcuts**: Faster than mouse navigation
2. **Rely on auto-save**: Plans save automatically after major operations
3. **Sort strategically**: Use header mode to analyze data by different columns
4. **Export regularly**: Keep external backups in YAML format
5. **Configure columns**: Hide unused columns to reduce clutter

### Collaboration

1. **Export to YAML**: Share with team for review and IaC integration
2. **Version control**: Store exported YAML in Git repository
3. **Standardize naming**: Agree on VLAN ID ranges and naming conventions
4. **Document changes**: Use description field to explain subnet purpose

---

**Next**: [Keyboard Shortcuts Reference](Keyboard-Shortcuts) | [Examples and Tutorials](Examples)
