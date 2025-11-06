# Keyboard Shortcuts Reference

Complete reference for all keyboard shortcuts in cidrly dashboard.

## Quick Reference Card

| Key | Action | Category |
|-----|--------|----------|
| `a` | Add subnet | Actions |
| `e` | Edit subnet | Actions |
| `x` | Remove subnet | Actions |
| `Space` | Sort subnets | Actions |
| `s` | Save plan | File Operations |
| `l` | Load plan | File Operations |
| `n` | New plan | File Operations |
| `p` | Export plan | File Operations |
| `Shift+P` | Preferences | Settings |
| `?` | Show help | Help |
| `q` | Quit application | Navigation |
| `Esc` | Close dialog/cancel | Navigation |
| `Tab` | Navigate fields | Navigation |
| `Enter` | Confirm action | Navigation |

## Actions

### Add Subnet (`a`)

Add new subnet to network plan.

**Process**:
1. Press `a`
2. Enter VLAN ID (1-4094)
3. Enter VLAN name
4. Enter device count
5. Press Enter to confirm

**Validation**: VLAN ID must be unique, device count must fit in available space

---

### Edit Subnet (`e`)

Modify existing subnet properties.

**Process**:
1. Press `e`
2. Enter VLAN ID to edit
3. Modify fields (blank = keep current)
4. Press Enter to confirm

---

### Remove Subnet (`x`)

Delete subnet from network plan.

**Process**:
1. Press `x`
2. Enter VLAN ID to remove
3. Confirm deletion

**Warning**: Cannot be undone unless plan is reloaded from file

---

### Sort Subnets (`Space`)

Cycle through sort modes:
1. By VLAN ID (ascending)
2. By VLAN Name (alphabetical)
3. By IP Range (network order)

Current mode displays in dashboard header.

---

## File Operations

### Save Plan (`s`)

Save current plan to `~/cidrly/saved-plans/<name>.json`

**Auto-save**: Plans automatically save after add/edit/remove operations

---

### Load Plan (`l`)

Load existing plan from `~/cidrly/saved-plans/<name>.json`

**Process**:
1. Press `l`
2. Enter plan name (without `.json`)
3. Plan loads and displays

---

### New Plan (`n`)

Create new network plan.

**Process**:
1. Press `n`
2. Enter base IP address
3. Enter prefix length (0-32)
4. Enter plan name
5. Optionally add description

**Warning**: Unsaved changes in current plan will be lost

---

### Export Plan (`p`)

Export plan to various formats:
- **YAML**: Infrastructure as Code integration
- **CSV**: Spreadsheet compatibility
- **JSON**: Machine-readable backup
- **PDF**: Documentation and reports

Files export to `~/cidrly/exports/`

---

## Settings

### Preferences (`Shift+P`)

Configure application settings:
- Theme (dark/light/auto)
- Auto-save interval
- Export directory path
- Validation strictness

Preferences save to `~/cidrly/preferences.json`

---

## Help

### Show Help (`?`)

Display keyboard shortcuts overlay. Press `Esc` or `?` to close.

For detailed help, see [User Guide](User-Guide)

---

## Navigation

### Close Dialog (`Esc`)

Cancel current action and close dialog. Returns to dashboard.

---

### Navigate Fields (`Tab`)

Move between input fields in dialogs.
- `Tab`: Move forward
- `Shift+Tab`: Move backward

---

### Confirm Action (`Enter`)

Submit form or confirm action. Shows validation errors if input is invalid.

---

### Quit Application (`q`)

Exit cidrly. Confirmation dialog appears if unsaved changes exist.

---

## Terminal Compatibility

### Fully Supported
- iTerm2 (macOS)
- Terminal.app (macOS)
- Hyper (cross-platform)
- Windows Terminal (Windows 10+)
- GNOME Terminal (Linux)
- Konsole (Linux)

### Limited Support
- PuTTY (some key combinations may not work)
- Cmder (modifier keys may conflict)
- Git Bash (limited Ink support)

### Not Supported
- Basic Windows Command Prompt (use Windows Terminal)

---

## Accessibility

### Screen Readers

Compatible with:
- VoiceOver (macOS)
- NVDA (Windows)
- Orca (Linux)

**Best practices**: Use keyboard navigation exclusively, listen for confirmation messages

---

**Next**: [Examples and Tutorials](Examples) | [User Guide](User-Guide)
