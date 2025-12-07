# Keyboard Shortcuts Reference

Complete reference for all keyboard shortcuts in the cidrly dashboard.


## Quick Reference Card

### Row Mode (Default)

| Key | Action | Notes |
|-----|--------|-------|
| `↑` / `k` | Move selection up | Wraps to last row, vim key hidden |
| `↓` / `j` | Move selection down | Wraps to first row, vim key hidden |
| `Enter` | Show subnet details | Info dialog |
| `Tab` / `t` | Enter header mode | Toggle mode, `t` hidden |
| `a` | Add new subnet | 4-step dialog with description |
| `e` | Edit selected subnet | Select from list |
| `m` | **Mod subnets** | Manual edit or auto-fit menu |
| `d` | Delete selected subnet | Select from list |
| `c` | Calculate network plan | VLSM allocation |
| `v` | View available space | Shows unallocated IP blocks |
| `s` | Save plan to file | Auto-save also enabled |
| `x` | Export plan | YAML, CSV, PDF, Terraform, Vendor configs |
| `i` | Import plan | CSV, YAML, Vendor configs |
| `l` | Load plan from file | File picker |
| `n` | Create new plan | Replaces current plan |
| `b` | Change base IP | Recalculates plan |
| `p` | Open preferences | Growth/Columns config |
| `q` | Quit application | Confirmation if unsaved |

### Header Mode

| Key | Action | Notes |
|-----|--------|-------|
| `←` / `h` | Move column left | Vim key hidden |
| `→` / `l` | Move column right | Vim key hidden |
| `Enter` | Sort by column | Toggle asc/desc |
| `Space` | Sort by column | Same as Enter |
| `Tab` / `t` / `Esc` / `q` | Exit header mode | Multiple options |

### Context-Aware Keys

| Key | Row Mode | Header Mode | Dialog Mode |
|-----|----------|-------------|-------------|
| `q` | Quit app | Exit header mode | Close dialog |
| `l` | Load plan | Move right | N/A |
| `Tab` | Enter header mode | Exit header mode | N/A |
| `Enter` | Subnet details | Sort column | Submit/Confirm |
| `m` | Mod subnets menu | N/A | N/A |

---

## Navigation

### Row Mode Navigation

Navigate between subnets in the table.

**Arrow Keys**: `↑` / `↓`

**Vim Keys (Hidden)**: `k` / `j`

**Special**: At top of table, pressing `k` enters header mode.

---

### Header Mode Navigation

Navigate between columns in the header.

**Arrow Keys**: `←` / `→`

**Vim Keys (Hidden)**: `h` / `l`

**Enter**: Press `Tab` or `t` from row mode

**Exit**: Press `Tab`, `t`, `Esc`, or `q`

---

## Actions

### Add Subnet (`a`)

4-step dialog: VLAN ID → Name → Devices → Description (optional)

Press `c` after adding to calculate IP allocation.

---

### Edit Subnet (`e`)

Select from list, modify fields (blank = keep current), press `c` to recalculate.

---

### Mod Subnets (`m`)

Opens ModifyDialog menu with two options:

**1. Manual Edit** - Edit network addresses directly
- Lock network addresses to prevent auto-calculation changes
- Validation prevents overlaps and invalid CIDR ranges
- Locked subnets show `*` indicator in Network column
- Locked count displayed in table header

**2. Auto-Fit** - Allocate subnets into available IP blocks
- Specify available IP ranges (e.g., "10.0.0.0/16, 192.168.0.0/20")
- Best-fit bin-packing algorithm for space utilization
- VLAN-ordered allocation (sorts by VLAN ID ascending, then size descending)
- Preview shows allocation results and utilization metrics

**Navigation:**
- Use `↑`/`↓` (or `j`/`k`) to navigate between options
- Press `Enter` to select option
- Press `Esc` or `q` to cancel

---

### Delete Subnet (`d`)

Select from list, confirm deletion. Plan auto-saves.

---

### Calculate Network Plan (`c`)

VLSM allocation with Largest First sorting. Always calculate after add/edit operations.

---

### View Available Space (`v`)

Shows unallocated IP address blocks within the base network:
- Displays gaps between allocated subnets
- Shows available address space for new subnets
- Useful for IPAM planning and capacity assessment

---

### Show Subnet Details (`Enter`)

View VLAN ID, devices, network, CIDR, description. Press `Esc` or `q` to close.

---

## File Operations

### Save Plan (`s`)

Save plan to file. Supports:
- Filename only: saves to `~/cidrly/saved-plans/<filename>.cidr`
- Full path: `/path/to/file.cidr`
- Directory path: `/path/to/directory` (prompts for filename)
- Tilde expansion: `~/my-plans/plan.cidr`

Auto-save enabled after most operations.

---

### Load Plan (`l`)

Load saved plan from file picker or custom path.

**File picker**: Select from `~/cidrly/saved-plans/`

**Custom path** (choose "Enter custom path..."):
- Full path: `/path/to/plan.cidr`
- Directory path: shows `.cidr` and `.json` files (legacy)
- Tilde expansion: `~/my-plans/`

---

### Create New Plan (`n`)

Enter base IP, prefix, and name. Current plan replaced.

---

### Change Base IP (`b`)

Modify base network without recreating plan. Recalculates automatically.

---

### Export Plan (`x`)

Select format:
- **YAML** - Infrastructure as Code workflows
- **CSV** - Spreadsheet compatibility
- **PDF** - Documentation and reports
- **Terraform** - AWS, Azure, GCP configurations
- **Vendor Configs** - Cisco IOS/NX-OS, Juniper JunOS, Arista EOS, FortiGate, Netgear, Ubiquiti

Enter export path:
- Filename only: saves to `~/cidrly/exports/<filename>`
- Full path: `/path/to/file.{yaml,csv,pdf,tf}`
- Directory path: prompts for filename
- Automatically adds correct extension

---

### Import Plan (`i`)

Import network plans from external sources:
- **CSV** - Import from spreadsheets
- **YAML** - Import from IaC configurations
- **Vendor Configs** - Cisco IOS/NX-OS, Juniper JunOS, Arista EOS, FortiGate, Netgear, Ubiquiti

Extracts subnet and VLAN information from existing configurations.

---

## Settings

### Open Preferences (`p`)

**Adjust Growth**: 0-200% capacity planning multiplier

**Configure Columns**: Show/hide/reorder columns (Space to toggle, `←`/`→` to reorder)

---

## Sorting

### Sort by Column (Header Mode)

1. Press `Tab` to enter header mode
2. Navigate with `←`/`→` (or `h`/`l`)
3. Press `Enter` or `Space` to sort
4. Press again to toggle ascending/descending

**Sortable**: Name, VLAN, Expected, Planned, Network, CIDR, Usable, Description

---

## Hidden Shortcuts

**Vim keys**: `k`/`j` (up/down), `h`/`l` (left/right in header mode), `t` (toggle mode)

Not shown in footer but work identically to arrow keys.

---

## Terminal Compatibility

**Minimum Terminal Size:** 106 columns × 31 rows

**Fully Supported**: iTerm2, Terminal.app, Hyper, Windows Terminal, GNOME Terminal, Konsole

**Limited Support**: PuTTY, Cmder, Git Bash (may have rendering issues with narrow terminals)

**Not Supported**: Windows Command Prompt

**Note:** Dynamic column widths adjust when columns are hidden. Description column expands to 30 characters when other columns are hidden.

---

**Next**: [Examples and Tutorials](Examples) | [User Guide](User-Guide)
