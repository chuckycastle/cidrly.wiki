# Tutorial: Getting Started with cidrly

Learn the basics of cidrly by creating your first network plan.

## Prerequisites

- cidrly installed (see [User Guide](User-Guide#installation))
- Basic understanding of IP addressing and subnets

## Goal

Create a simple office network plan with 3 VLANs:
- Management (50 devices)
- Staff (200 devices)
- Guest WiFi (100 devices)

## Step 1: Launch cidrly

Open your terminal and run:

```bash
cidrly
```

You'll see the welcome screen with two options:
- Create New Plan
- Load Existing Plan

## Step 2: Create New Network Plan

1. Press `n` to create a new plan
2. Enter the following details:

**Base IP Address**: `192.168.0.0`

**Prefix Length**: `16` (for /16 network)

**Plan Name**: `Office Network`

3. Press `Enter` to confirm

You now have an empty plan with base network `192.168.0.0/16`.

## Step 3: Add Management VLAN

Press `a` to add a subnet.

Enter the following:
- **VLAN ID**: `10`
- **VLAN Name**: `Management`
- **Expected Devices**: `50`
- **Description**: `Network infrastructure and admin access`

Press `Enter` to confirm.

## Step 4: Add Staff VLAN

Press `a` again to add another subnet.

Enter:
- **VLAN ID**: `100`
- **VLAN Name**: `Staff`
- **Expected Devices**: `200`
- **Description**: `Employee workstations and devices`

Press `Enter` to confirm.

## Step 5: Add Guest WiFi VLAN

Press `a` one more time.

Enter:
- **VLAN ID**: `200`
- **VLAN Name**: `Guest WiFi`
- **Expected Devices**: `100`
- **Description**: `Visitor wireless access`

Press `Enter` to confirm.

## Step 6: Calculate Subnet Allocation

Now that you have 3 subnets defined, press `c` to calculate the network plan.

cidrly will:
1. Sort subnets by size (largest first)
2. Calculate optimal CIDR for each subnet
3. Allocate IP ranges without overlaps
4. Show efficiency metrics

**Expected Results:**
```
Name         VLAN  Exp  Plan  CIDR  Capacity  Network
Staff         100  200   400  /23      510    192.168.0.0/23
Guest WiFi    200  100   200  /24      254    192.168.2.0/24
Management     10   50   100  /25      126    192.168.3.0/25
```

Note: Planned devices are doubled due to default 100% growth percentage.

## Step 7: View Subnet Details

To see detailed information for any subnet:

1. Use `↑`/`↓` arrows to select a subnet
2. Press `i` or `Enter`

You'll see:
- VLAN ID and name
- Expected and planned device counts
- Network address and broadcast address
- CIDR notation
- Usable host count
- Description

Press `Esc` to close the dialog.

## Step 8: Save Your Plan

Press `s` to save the plan.

The plan saves to `~/cidrly/saved-plans/Office Network.json`.

## Step 9: Export to CSV

Let's export the plan for documentation:

1. Press `x` to export
2. Select `CSV` format
3. Press `Enter`

File exports to `~/cidrly/exports/Office Network.csv`.

Open the CSV in Excel or any spreadsheet app to view your network design.

## What You Learned

- Creating a new network plan with base IP and prefix
- Adding subnets with VLAN IDs, names, and device counts
- Calculating optimal subnet allocation with VLSM
- Viewing detailed subnet information
- Saving and exporting network plans

## Next Steps

- Experiment with different growth percentages (press `p` → Adjust Growth)
- Try sorting columns (press `Tab` to enter header mode)
- Export to YAML or PDF format
- Learn advanced features in [Tutorial: Advanced Features](Tutorial:-Advanced-Features)

## Troubleshooting

**Problem**: "Not enough space for subnet"
**Solution**: Use a larger base network (e.g., /8 instead of /16)

**Problem**: Subnet doesn't appear after adding
**Solution**: Press `c` to calculate and allocate IP ranges

**Problem**: Export fails
**Solution**: Ensure `~/cidrly/exports/` directory exists

---

**Next Tutorial**: [Campus Network Design](Tutorial:-Campus-Network-Design)

---

**Note:** This tutorial has been updated for cidrly v0.4.0. New features include manual network address editing (`m` → Manual Edit) and auto-fit subnet allocation (`m` → Auto-Fit). See [Advanced Features](Tutorial:-Advanced-Features) for details.

**Last Updated:** v0.4.0 (2025-11-08)
