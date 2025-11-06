# Tutorial: Advanced Features

Master advanced cidrly features for power users.

## Topics Covered

- Growth percentage optimization
- Column customization
- Keyboard shortcuts
- Efficiency optimization
- Export automation

## Growth Percentage Optimization

### Understanding Growth Impact

Growth percentage affects planned capacity:
- 0%: No growth (exact capacity)
- 50%: 1.5x capacity
- 100%: 2x capacity (default)
- 200%: 3x capacity

### Example: Optimizing for Different Scenarios

**Scenario 1: Home Lab (No Growth Needed)**
```
Base: 192.168.1.0/24
Growth: 0%
VLANs: IoT (20), Workstations (5), Servers (3)
Result: Minimal IP waste, exact sizing
```

**Scenario 2: Growing Startup (High Growth)**
```
Base: 10.0.0.0/16
Growth: 200%
VLANs: Engineering (50), Sales (30)
Result: 3x capacity for rapid expansion
```

### Adjusting Growth Per-Plan

1. Create/Load plan
2. Press `p` → Adjust Growth
3. Enter percentage (0-200)
4. Plan recalculates automatically

Growth setting persists with saved plan.

## Column Customization Mastery

### Hiding Columns

Simplify view for specific use cases:

**For Network Documentation (Hide Technical Details)**:
- Hide: Expected, Planned, CIDR
- Show: Name, VLAN, Network, Description

**For Capacity Planning (Hide Network Info)**:
- Hide: Network, CIDR
- Show: Name, Expected, Planned, Capacity

### Reordering Columns

Organize columns by priority:

1. Press `p` → Configure Columns
2. Navigate to column with `↑`/`↓`
3. Move with `←`/`→`
4. Name column is locked (always first)

**Example Order for Operations**:
`Name → VLAN → Network → CIDR → Capacity`

## Keyboard Shortcuts Deep Dive

### Hidden Vim Navigation

Power users can use vim bindings:
- `k` = Up
- `j` = Down
- `h` = Left (header mode)
- `l` = Right (header mode) or Load (row mode)
- `t` = Toggle header mode

### Context-Aware Keys

Keys that change based on mode:

**`q` key**:
- Row mode: Quit app
- Header mode: Exit header mode
- Dialog: Cancel dialog

**`Esc` key**:
- Dialog: Cancel
- Header mode: Exit to row mode
- Info view: Close view

### Rapid Workflow Shortcuts

Speed up common workflows:

**Add Multiple Subnets**:
1. Press `a`
2. Fill dialog
3. Press `Enter`
4. Repeat (dialog reopens automatically)

**Edit and Recalculate**:
```
e → Enter changes → c
```

**Export Multiple Formats**:
```
x → Select YAML → Enter
x → Select CSV → Enter
x → Select PDF → Enter
```

## Efficiency Optimization

### Maximizing Supernet Efficiency

**Goal**: Achieve >90% supernet efficiency

**Techniques**:
1. Use appropriately sized base network
2. Remove unused subnets
3. Avoid excessive growth percentages
4. Group similar-sized subnets

**Example**:
```
Base: /24 (256 addresses)
Subnets: 2x /26 (64 hosts each)
Supernet: /25 (128 addresses)
Efficiency: 128/256 = 50% (poor)

Solution: Use /25 base instead
New Efficiency: 128/128 = 100%
```

### Maximizing Range Efficiency

Range efficiency shows IP utilization between first and last subnet.

**High range efficiency (>90%)**: Subnets tightly packed
**Low range efficiency (<70%)**: Large gaps between subnets

Improve by:
- Removing small isolated subnets
- Consolidating subnet sizes
- Adjusting growth percentage

## Export Automation

### Batch Export Workflow

For regular documentation updates:

1. Load plan
2. Update subnets if needed
3. Calculate (`c`)
4. Export all formats:
   - YAML for automation
   - CSV for spreadsheets
   - PDF for documentation

### Integration with CI/CD

Export YAML and commit to Git:

```bash
# After exporting from cidrly
cd ~/cidrly/exports/
git add "Network Plan.yaml"
git commit -m "Update network plan"
git push
```

Trigger Ansible playbooks on commit to deploy VLAN configurations.

## Advanced Sorting Techniques

### Multi-Column Analysis

Use sorting to analyze different aspects:

1. **Sort by Capacity**: Identify largest subnets
2. **Sort by VLAN**: Review logical grouping
3. **Sort by Network**: Check IP allocation order
4. **Sort by Expected**: Find under-utilized VLANs

### Finding Inefficiencies

1. Sort by Capacity (descending)
2. Look for subnets with capacity >> planned devices
3. Consider reducing growth percentage

## Tips and Tricks

### Quick Plan Comparison

Compare two network designs:

1. Save Plan A
2. Modify subnets
3. Note efficiency metrics
4. Load Plan A to revert
5. Decide which design is better

### Backup Before Major Changes

Before changing base IP or growth:

1. Press `x` → Export YAML
2. Make changes
3. If unhappy, load from YAML backup

### Keyboard-Only Workflow

Never touch the mouse:
- Navigate: `↑``↓``←``→`
- Sort: `Tab` `→` `Enter`
- Add: `a`
- Edit: `e`
- Calculate: `c`
- Save: `s`
- Export: `x`
- Quit: `q`

---

**Previous**: [Multi-VLAN](Tutorial:-Multi-VLAN-Configuration) | **See Also**: [User Guide](User-Guide), [Keyboard Shortcuts](Keyboard-Shortcuts)
