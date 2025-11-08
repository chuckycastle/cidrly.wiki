# Tutorial: Campus Network Design

Learn to design a multi-building campus network with cidrly.

## Scenario

University campus with:
- Administration building (100 users)
- Student center (500 users)
- Library (200 users)
- IT infrastructure (30 servers)
- Security cameras (50 devices)

## Network Requirements

**Base Network**: `10.0.0.0/16` (65,536 addresses)
**VLAN Strategy**: Organize by building and function

## Step-by-Step Design

### 1. Create Plan

```bash
cidrly
```

Press `n` for new plan:
- Base IP: `10.0.0.0`
- Prefix: `16`
- Name: `Campus Network`

### 2. Add Building VLANs

**Administration** (VLAN 10):
- Expected devices: 100
- Description: Admin offices and staff workstations

**Student Center** (VLAN 20):
- Expected devices: 500
- Description: Student access points and devices

**Library** (VLAN 30):
- Expected devices: 200
- Description: Public computers and WiFi

### 3. Add Infrastructure VLANs

**IT Servers** (VLAN 100):
- Expected devices: 30
- Description: Application and database servers

**Security** (VLAN 150):
- Expected devices: 50
- Description: IP cameras and access control

### 4. Calculate and Review

Press `c` to calculate allocation.

**Expected Output:**
- Student Center: /23 (largest)
- Library: /24
- Administration: /25
- Security: /26
- IT Servers: /27

### 5. Adjust Growth for Infrastructure

Infrastructure needs less growth capacity:

1. Press `p` → Adjust Growth
2. Enter `50` (50% growth for entire plan)
3. Review recalculated allocation

### 6. Sort by VLAN ID

To view in VLAN order:

1. Press `Tab` to enter header mode
2. Navigate to VLAN column with `→`
3. Press `Enter` to sort by VLAN ID

### 7. Export to PDF

Generate documentation for stakeholders:

1. Press `x`
2. Select `PDF`
3. Share `~/cidrly/exports/Campus Network.pdf`

## Best Practices

- **Logical VLAN numbering**: Group related functions (10-19 admin, 20-39 users, 100+ infrastructure)
- **Growth planning**: Infrastructure needs less growth than user-facing VLANs
- **Documentation**: Use description field for each subnet
- **Review efficiency**: Aim for >80% supernet efficiency

## Next Steps

- Add guest WiFi networks
- Plan for future buildings
- Export to YAML for Ansible automation

---

**Previous**: [Getting Started](Tutorial:-Getting-Started) | **Next**: [Data Center Planning](Tutorial:-Data-Center-Planning)

---

**Note:** This tutorial has been updated for cidrly v0.4.0. New features include manual network address editing (`m` → Manual Edit) and auto-fit subnet allocation (`m` → Auto-Fit). See [Advanced Features](Tutorial:-Advanced-Features) for details.

**Last Updated:** v0.4.0 (2025-11-08)
