# Tutorial: Multi-VLAN Configuration

Learn to organize and manage complex VLAN structures with cidrly.

## Scenario

Enterprise network with multiple departments and functions.

## VLAN Numbering Strategy

Organize VLANs by function using ranges:
- **1-9**: Infrastructure
- **10-99**: User departments
- **100-199**: Servers and applications
- **200-299**: Guest and wireless
- **900-999**: Management

## Step-by-Step Configuration

### 1. Create Enterprise Plan

Base: `10.0.0.0/8` (16,777,216 addresses for large enterprise)

### 2. Add Infrastructure VLANs

**VLAN 1**: Native (not recommended, example only)
**VLAN 5**: Network devices (50 switches/routers)

### 3. Add Department VLANs

**VLAN 10**: Finance (80 users)
**VLAN 20**: HR (30 users)
**VLAN 30**: Engineering (200 users)
**VLAN 40**: Sales (150 users)
**VLAN 50**: Marketing (60 users)

### 4. Add Server VLANs

**VLAN 100**: Web servers (20 servers)
**VLAN 110**: Database servers (10 servers)
**VLAN 120**: File servers (15 servers)

### 5. Add Wireless VLANs

**VLAN 200**: Employee wireless (300 devices)
**VLAN 210**: Guest wireless (100 devices)

### 6. Add Management VLAN

**VLAN 999**: Out-of-band management (10 devices)

### 7. Calculate and Sort

1. Press `c` to calculate
2. Press `Tab` to enter header mode
3. Navigate to VLAN column
4. Press `Enter` to sort by VLAN ID

View subnets in logical VLAN order.

### 8. Configure Column Visibility

Hide unnecessary columns:

1. Press `p` → Configure Columns
2. Hide `Expected` and `Planned` columns
3. Keep: Name, VLAN, CIDR, Capacity, Network, Description
4. Press `Enter` to save

### 9. Reorder Columns

Customize table layout:

1. Press `p` → Configure Columns
2. Navigate to `VLAN` column
3. Press `←` to move left (next to Name)
4. Press `Enter` to save

Now VLAN ID appears second in table.

## Best Practices

### VLAN Numbering
- Use logical ranges for easy identification
- Document numbering scheme in descriptions
- Reserve ranges for future expansion

### Subnet Planning
- Group similar functions in adjacent VLANs
- Use consistent naming conventions
- Add detailed descriptions for each VLAN

### Growth Planning
- User VLANs: 100-200% growth
- Server VLANs: 50-100% growth
- Infrastructure: 20-50% growth

## Exporting Multi-VLAN Plans

Export to YAML for network automation:

```yaml
vlans:
  - id: 10
    name: Finance
    subnet: 10.0.2.0/25
    devices: 80
  - id: 20
    name: HR
    subnet: 10.0.3.0/27
    devices: 30
```

Use with Ansible or Terraform to deploy VLAN configurations.

---

**Previous**: [Data Center](Tutorial:-Data-Center-Planning) | **Next**: [Advanced Features](Tutorial:-Advanced-Features)

---

**Note:** This tutorial has been updated for cidrly v0.4.0. New features include manual network address editing (`m` → Manual Edit) and auto-fit subnet allocation (`m` → Auto-Fit). See [Advanced Features](Tutorial:-Advanced-Features) for details.

**Last Updated:** v0.4.0 (2025-11-08)
