# Keyboard Shortcuts Reference

Complete reference for all keyboard shortcuts in cidrly v0.5.0 dashboard.

## Quick Reference Card

### Row Mode (Default)

| Key | Action | Notes |
|-----|--------|-------|
| `↑` / `k` | Move selection up | Wraps to last row, vim key hidden |
| `↓` / `j` | Move selection down | Wraps to first row, vim key hidden |
| `Enter` | Show subnet details | Same as `i` |
| `Tab` / `t` | Enter header mode | Toggle mode, `t` hidden |
| `a` | Add new subnet | 4-step dialog with description |
| `e` | Edit selected subnet | Select from list |
| `d` | Delete selected subnet | Select from list |
| `m` | Modify subnet | Lock network, edit network address |
| `c` | Calculate network plan | VLSM allocation |
| `f` | Auto-fit subnets | Allocate to specific IP blocks |
| `s` | Save plan to file | Auto-save also enabled |
| `l` | Load plan from file | File picker |
| `n` | Create new plan | Replaces current plan |
| `x` | Export plan | YAML, CSV, PDF, Terraform, Vendor configs |
| `i` | Import plan | CSV, YAML, Vendor configs |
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

---

## Navigation

### Row Mode Navigation

Navigate between subnets in the table.

**Arrow Keys**: `↑` / `↓`

**Vim Keys (Hidden)**: `k` / `j`

**Wrap-around**: Navigation wraps at boundaries. Up at row 0 goes to last row, down at last row goes to row 0.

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

### Delete Subnet (`d`)

Select from list, confirm deletion. Plan auto-saves.

---

### Calculate Network Plan (`c`)

VLSM allocation with Largest First sorting. Always calculate after add/edit operations.

---

### Show Subnet Details (`i` or `Enter`)

View VLAN ID, devices, network, CIDR, description. Press `Esc` or `q` to close.

---

## File Operations

### Save Plan (`s`)

Manual save to `~/cidrly/saved-plans/<name>.json`. Auto-save enabled after most operations.

---

### Load Plan (`l`)

File picker displays plans. Navigate with `↑`/`↓`, Enter to load.

---

### Create New Plan (`n`)

Enter base IP, prefix, and name. Current plan replaced.

---

### Change Base IP (`b`)

Modify base network without recreating plan. Recalculates automatically.

---

### Export Plan (`x`)

Select format (YAML, CSV, PDF, Terraform, Vendor configs). Exports to `~/cidrly/exports/`.

---

### Import Plan (`i`)

Select format (CSV, YAML, Vendor configs). Import from existing configurations or spreadsheets.

---

### Modify Subnet (`m`)

Access subnet modification options: Lock network address, edit network address. Locked subnets retain their address during recalculation.

---

### Auto-Fit Subnets (`f`)

Allocate subnets to specific IP blocks. Define target blocks and assign subnets to fit within them.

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

✅ **Supported**: iTerm2, Terminal.app, Hyper, Windows Terminal, GNOME Terminal, Konsole

⚠️ **Limited**: PuTTY, Cmder, Git Bash

❌ **Not Supported**: Windows Command Prompt

---

**Next**: [Examples and Tutorials](Examples) | [User Guide](User-Guide)
