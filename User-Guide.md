# User Guide

Complete guide to using cidrly for network planning and subnet management.


## Table of Contents

- [Getting Started](#getting-started)
- [Basic Concepts](#basic-concepts)
  - [Subnet Overlap Detection](#subnet-overlap-detection)
- [Manual Network Address Editing](#manual-network-address-editing)
- [Auto-Fit Subnet Allocation](#auto-fit-subnet-allocation)
- [ModifyDialog Menu](#modifydialog-menu)
- [Common Workflows](#common-workflows)
- [Advanced Features](#advanced-features)
- [Troubleshooting](#troubleshooting)


## Getting Started

### Installation

**Requirements:** Node.js 24.0.0 or higher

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
- Import plan from external source (CSV, YAML, vendor configs)

### Creating Your First Network Plan

1. Press `n` to create a new plan
2. Enter network details:
   - Base IP (e.g., `10.0.0.0`)
   - Prefix length (e.g., `16` for /16)
   - Plan name (e.g., "Office Network")
3. Press Enter to confirm

You now have an empty network plan ready for subnet allocation.

### Terminal Requirements

**Minimum Terminal Size:** 106 columns × 31 rows

cidrly supports dynamic column widths and responsive layout. For best experience, use a terminal with at least 106x31 character display.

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
- Optional manual network address with lock capability

### Automatic Subnet Calculation

Press `c` to calculate subnet allocation using VLSM (Variable Length Subnet Masking):
- Sorts subnets by size (Largest First allocation)
- Determines minimum prefix length for device count
- Accounts for network and broadcast addresses
- Allocates contiguous IP ranges
- Prevents subnet overlap
- Aligns subnets on CIDR boundaries

### Subnet Overlap Detection

cidrly automatically detects and prevents subnet overlaps during calculation.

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

**Supernet Utilization** - How much address space is used relative to the smallest containing supernet:
```
Supernet Utilization = (Total Allocated / Supernet Size) × 100%
```
- Values >100% indicate over-allocation requiring larger supernet

**Range Efficiency** - How efficiently allocated subnets use the IP space from first to last subnet:
```
Range Efficiency = (Total Allocated / IP Range Span) × 100%
```

Both metrics help identify wasted IP space and optimization opportunities.

## Manual Network Address Editing
### Manual Network Address Editing
### Auto-Fit Subnet Allocation

**Keyboard shortcut:** `m` → Select "Auto-Fit"

Automatically allocate subnets into available IP address blocks.

**Use cases:**
- Filling gaps in existing networks
- Multi-site deployments with separate IP ranges
- Utilizing fragmented address space
- Migration to consolidated addressing

**Workflow:**
1. Press `m` from the dashboard
2. Select "Auto-Fit" from ModifyDialog menu
3. Enter available IP blocks (one per line or comma-separated):
   ```
   10.0.0.0/16
   192.168.0.0/20
   172.16.0.0/24
   ```
4. Preview shows:
   - Allocation results per subnet
   - Utilization metrics
   - VLAN-ordered allocation
5. Confirm to apply allocation

**Algorithm:**
- **Best-fit bin-packing**: Allocates subnets to minimize wasted space
- **VLAN-ordered**: Sorts by VLAN ID ascending, then size descending
- **Block selection**: Chooses smallest block that fits each subnet
- **Utilization tracking**: Shows space usage per block

**Multi-block format:**
```
10.1.241.0/24, 10.1.242.0/24, 10.1.244.0/22
```

**Preview dialog shows:**
- Which subnet allocated to which block
- Remaining capacity per block
- Total utilization percentage
- Allocation success/failure per subnet

### ModifyDialog Menu

**Keyboard shortcut:** `m`

Unified menu for subnet modification operations (new in v0.4.0).

**Options:**
1. **Manual Edit** - Edit network addresses directly with locking
2. **Auto-Fit** - Allocate subnets into available IP blocks

**Navigation:**
- Use `↑`/`↓` (or `j`/`k`) to navigate options
- Press `Enter` to select option
- Press `Esc` or `q` to cancel

**Benefits:**
- Consolidates subnet modification workflows
- Clear visual menu for operation selection
- Keyboard-driven navigation
- Integrated help text

## Common Workflows

### Navigation Modes

cidrly has two navigation modes:

**Row Mode** (default):
- Navigate subnets with `↑`/`↓` or `k`/`j` (vim)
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

### Modifying Network Addresses

**Keyboard shortcut**: `m`

See [ModifyDialog Menu](#modifydialog-menu) section for details.

Use for:
- Manual network address editing with locking
- Auto-fit allocation into available IP blocks

### Removing Subnets

**Keyboard shortcut**: `d`

1. Press `d` from the dashboard
2. Select subnet from list
3. Confirm deletion

**Note**: Plan auto-saves, but you can reload from file if needed.

### Calculating Network Plan

**Keyboard shortcut**: `c`

Press `c` to trigger VLSM calculation:
- Allocates IP ranges to unlocked subnets
- Skips locked subnets (manual addresses)
- Shows supernet utilization and range efficiency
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
- Network (network address, shows `*` for locked)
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

**Column Widths:**
- Name: 17 characters
- VLAN: 4 characters
- Expected: 3 characters
- Planned: 4 characters
- Usable: 4 characters
- Network: 19 characters (accommodates `*` lock indicator)
- CIDR: 5 characters
- Description: 30 characters (expands dynamically when columns hidden)

Hidden columns are not displayed but can be shown later.

### Saving Plans

**Keyboard shortcut**: `s`

Press `s` to save current plan. You can:
- Save to default directory: `~/cidrly/saved-plans/<name>.cidr`
- Enter custom filename for default directory
- Enter full path: `/path/to/file.cidr`
- Enter directory path: `/path/to/directory` (prompts for filename)
- Use tilde expansion: `~/my-plans/`

**Path handling**:
- If you enter a directory, you'll be prompted to enter a filename within that directory
- Supports absolute paths, relative paths, and tilde (`~`) expansion
- Automatically adds `.cidr` extension if missing
- Legacy `.json` files are still supported for loading

**Auto-save**: Plans automatically save after:
- Adding subnet
- Editing subnet
- Deleting subnet
- Calculating network plan
- Changing preferences
- Manual network address edits
- Auto-fit allocation

### Loading Plans

**Keyboard shortcut**: `l`

Load a saved network plan:

1. Press `l` from the dashboard
2. Select a plan from the list, or choose "→ Enter custom path..."
3. For custom path, enter:
   - Full path: `/path/to/plan.cidr`
   - Directory path: `/path/to/directory` (shows `.cidr` and `.json` files)
   - Tilde expansion: `~/my-plans/plan.cidr`
4. Plan loads with all subnets, preferences, and locked addresses

**From Welcome screen**:
- Select from recent plans
- Choose "→ Enter custom path..." to load from any location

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
3. Enter export path:
   - Filename only: saves to `~/cidrly/exports/<filename>`
   - Full path: `/path/to/file.{yaml,csv,pdf,tf}`
   - Directory path: `/path/to/directory` (prompts for filename)
   - Tilde expansion: `~/exports/`
4. Automatically adds correct extension

**Export content**:
- Network plan metadata (name, base IP, prefix, growth percentage)
- All subnet details (VLAN, name, devices, description, network, CIDR)
- Locked network addresses
- Supernet utilization and range efficiency metrics

**Use cases:**
- **YAML**: Ansible playbooks, infrastructure as code
- **CSV**: Import to Excel, network management tools
- **PDF**: Stakeholder presentations, architecture documentation
- **Terraform**: Deploy subnets directly to cloud providers (AWS, Azure, GCP)
- **Vendor configs**: Configure switches and routers directly

**VLAN Warnings for Vendor Exports**:

When exporting to vendor configurations, cidrly validates VLAN IDs and warns about reserved or potentially conflicting values:

| VLAN ID(s) | Scope | Reason |
|------------|-------|--------|
| 0 | All vendors | IEEE 802.1Q reserved |
| 1002-1005 | All vendors | Cisco Token Ring/FDDI legacy |
| 4095 | All vendors | IEEE 802.1Q reserved |
| 3968-4094 | Juniper JunOS | May conflict with internal VLANs on SRX Ethernet switching |
| 1006-4094 | Arista EOS | May conflict with dynamic internal VLAN allocation |
| 4094 | FortiGate | FortiLink default management VLAN |

cidrly displays warnings during export if any subnets use potentially conflicting VLAN IDs for the selected vendor. The export proceeds, but review the warnings before deploying configurations.

### Importing Plans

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
Extracts subnet and VLAN information from existing switch/router configurations.

### Viewing Subnet Details

**Keyboard shortcut**: `Enter` (in row mode)

1. Select subnet with `↑`/`↓`
2. Press `Enter`
3. View detailed information:
   - VLAN ID and name
   - Expected and planned devices
   - Network address and CIDR
   - Usable hosts and broadcast address
   - Description (if set)
   - Lock status (manual vs automatic)

Press `Esc` or `q` to close.

### Viewing Available Space

**Keyboard shortcut**: `v`

View unallocated IP address blocks within the base network:

1. Press `v` from the dashboard
2. Dialog shows available address space:
   - Gaps between allocated subnets
   - Unallocated IP ranges
   - Available space for new subnets

Use this for:
- IPAM planning and capacity assessment
- Finding available space for new subnets
- Identifying fragmented address space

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

**`m` key**:
- Row mode: Open ModifyDialog menu
- Dialog mode: N/A

### Base IP Change

**Keyboard shortcut**: `b`

Change base network without recreating plan:
1. Press `b`
2. Enter new base IP address
3. Enter new prefix length
4. Plan recalculates automatically
5. Validates locked addresses fit new base network

Useful when migrating networks or correcting initial allocation.

### Subnet Descriptions

Add context to subnets with descriptions:
- Set during Add or Edit operations
- Max 200 characters
- Visible in subnet info dialog
- Exported to CSV, YAML, and PDF
- Optional Description column in table (30 characters)

### Column Reordering

Customize table layout:
1. Open Configure Columns dialog (`p` → Configure Columns)
2. Navigate to desired column
3. Use `←`/`→` to reorder
4. Name column cannot be reordered (locked first)
5. Press `Enter` to save

Column order persists across sessions.

### Dynamic Column Widths

**NEW in v0.4.0**: Columns adjust automatically based on visibility.

**Behavior:**
- Description column expands to 30 characters when other columns hidden
- Name column expands when horizontal space available
- Responsive layout adapts to terminal width (minimum 106 columns)
- Optimal space utilization for visible columns

### Error Boundaries

**NEW in v0.4.0**: React error boundaries prevent crashes.

If a component error occurs:
- Error message displays with component stack trace
- Application remains functional
- Error details logged for debugging
- Report errors via GitHub Issues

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

#### "Network address overlaps with existing subnet"

**Cause** (v0.4.0): Manual network address conflicts with another subnet.

**Solution**:
- Choose different network address
- Adjust CIDR prefix to avoid overlap
- Use auto-fit allocation to find available space
- Review locked addresses with `i` (info dialog)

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
- Ensure terminal size is at least 106x31
- Check terminal settings for key binding conflicts
- Try vim alternatives (`k`/`j` instead of `↑`/`↓`)

#### Export fails with "Permission denied"

**Cause**: No write access to export directory.

**Solution**:
- Check directory permissions: `ls -la ~/cidrly/exports/`
- Create directory manually: `mkdir -p ~/cidrly/exports/`

#### "Invalid CIDR format" during manual edit

**Cause** (v0.4.0): Network address not on CIDR boundary or invalid format.

**Solution**:
- Use format: `192.168.10.0/24`
- Ensure IP is on network boundary (e.g., /24 must end in .0)
- Validate CIDR prefix is between 8 and 30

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
- Manual address edits and auto-fit allocation

### Reset Preferences

Delete preferences to restore defaults:

```bash
rm ~/cidrly/saved-plans/<plan-name>.cidr
```

Or edit JSON file manually to adjust specific preferences.

Fields:
- `networkLocked`: true/false for manual address lock
- `manualNetworkAddress`: custom network address (e.g., "192.168.10.0/24")

### Verify Installation

Check cidrly version:

```bash
cidrly --version
```

Expected: or higher

If command fails, reinstall:

```bash
npm uninstall -g cidrly
npm install -g cidrly
```

## Best Practices

### Network Planning

1. **Start with larger networks**: Use /16 or /8 base networks
2. **Group by function**: Organize VLANs logically (Management: 10-19, Users: 100-199)
3. **Use growth percentage**: Plan for future expansion (default 100%)
4. **Document subnets**: Use description field for context
5. **Calculate frequently**: Press `c` after any changes to see results
6. **Lock critical addresses** (v0.4.0): Use manual editing for fixed IP requirements

### Workflow Optimization

1. **Use keyboard shortcuts**: Faster than mouse navigation
2. **Rely on auto-save**: Plans save automatically after major operations
3. **Sort strategically**: Use header mode to analyze data by different columns
4. **Export regularly**: Keep external backups in YAML format
5. **Configure columns**: Hide unused columns to reduce clutter
6. **Use ModifyDialog** (v0.4.0): Unified menu for subnet modifications

### Collaboration

1. **Export to YAML**: Share with team for review and IaC integration
2. **Version control**: Store exported YAML in Git repository
3. **Standardize naming**: Agree on VLAN ID ranges and naming conventions
4. **Document changes**: Use description field to explain subnet purpose
5. **Lock shared addresses** (v0.4.0): Prevent accidental changes to production networks

### Auto-Fit Best Practices (v0.4.0)

1. **Specify all available blocks**: Include all IP ranges you can use
2. **Review preview**: Check allocation before applying
3. **VLAN ordering**: Subnets allocate by VLAN ID ascending for organization
4. **Utilization awareness**: Monitor space usage to avoid over-allocation
5. **Combine with manual locks**: Lock critical subnets, auto-fit the rest

---

**Next**: [Keyboard Shortcuts Reference](Keyboard-Shortcuts) | [Examples and Tutorials](Examples)
