# Examples and Tutorials

Practical examples using cidrly v0.4.0 for network planning.

**Last Updated:** v0.4.0 (2025-11-08)

## Table of Contents

- [New in v0.4.0](#new-in-v040)
- [Basic Examples](#basic-examples)
- [Advanced Scenarios](#advanced-scenarios)
- [Export Integration](#export-integration)

## New in v0.4.0

### Example 4: Manual Network Address Editing

**Scenario**: Migrating subnets to specific IP ranges for integration with existing infrastructure.

**Use Case**: DMZ requires fixed 10.99.10.0/24 network, other subnets auto-allocated.

**Steps**:

1. Create plan with base 10.0.0.0/16
2. Add subnets:
   ```
   VLAN 10: DMZ, 50 devices, "Public-facing services"
   VLAN 20: Internal, 200 devices, "Internal applications"
   VLAN 30: Database, 30 devices, "Database tier"
   ```
3. Press `m` → Select "Manual Edit"
4. Select "DMZ" subnet
5. Enter network address: `10.99.10.0/24`
6. DMZ subnet now locked with `*` indicator
7. Press `c` to calculate remaining subnets

**Result**:
```
VLAN 10 (DMZ): 10.99.10.0/24 *   (254 hosts) - Locked manual address
VLAN 20:       10.0.0.0/23        (510 hosts) - Auto-allocated
VLAN 30:       10.0.2.0/26        (62 hosts)  - Auto-allocated
```

**Benefits**:
- Fixed IP for external integration
- Automatic allocation for internal subnets
- Validation prevents overlaps
- Locked indicator shows manual addresses

---

### Example 5: Auto-Fit Subnet Allocation

**Scenario**: Allocating subnets across multiple fragmented IP blocks.

**Use Case**: Multi-site deployment with separate IP ranges per location.

**Available Blocks**:
```
10.1.241.0/24 - Site A
10.1.242.0/24 - Site B  
10.1.244.0/22 - Site C (larger block)
```

**Steps**:

1. Create plan and add subnets:
   ```
   VLAN 10: Site A Users, 100 devices
   VLAN 20: Site B Users, 80 devices
   VLAN 30: Site C Users, 500 devices
   VLAN 40: Site C Servers, 30 devices
   ```
2. Press `m` → Select "Auto-Fit"
3. Enter available blocks:
   ```
   10.1.241.0/24
   10.1.242.0/24
   10.1.244.0/22
   ```
4. Preview shows allocation:
   ```
   VLAN 30 (500 planned) → 10.1.244.0/23 in block 10.1.244.0/22
   VLAN 10 (200 planned) → 10.1.241.0/24 in block 10.1.241.0/24
   VLAN 20 (160 planned) → 10.1.242.0/24 in block 10.1.242.0/24
   VLAN 40 (60 planned)  → 10.1.246.0/26 in block 10.1.244.0/22
   ```
5. Confirm to apply allocation

**Result**: Subnets optimally packed into available blocks with 95%+ utilization.

**Benefits**:
- Automatic best-fit allocation
- VLAN-ordered for organization
- Utilization metrics per block
- Multi-site address management

---

### Example 6: ModifyDialog Workflow

**Scenario**: Combining manual editing and auto-fit for hybrid network.

**Workflow**:

1. **Lock critical subnets** (press `m` → Manual Edit):
   - DMZ: 192.168.99.0/24
   - Management: 192.168.1.0/24

2. **Auto-fit remaining subnets** (press `m` → Auto-Fit):
   - Specify available ranges
   - Let algorithm allocate

3. **Review allocation** (`Tab` → sort by Network)
4. **Export to YAML** (`x`) for IaC deployment

**Benefits**: Best of both worlds - fixed addresses where needed, automatic elsewhere.

---


## Table of Contents

- [Basic Examples](#basic-examples)
- [Advanced Scenarios](#advanced-scenarios)
- [Export Integration](#export-integration)

## Basic Examples

### Example 1: Small Office Network

**Scenario**: 3-department office network.

**Requirements**:
- Management: 10 devices
- Employees: 50 devices
- Guest WiFi: 30 devices
- Base network: 192.168.1.0/24

**Steps**:

1. **Create new plan** (`n`):
   ```
   Base IP: 192.168.1.0
   Prefix: 24
   Plan Name: Small Office
   ```

2. **Add subnets** (`a`):
   ```
   VLAN 10: Management, 10 devices, "Network infrastructure"
   VLAN 100: Employees, 50 devices, "Employee workstations"
   VLAN 200: Guest WiFi, 30 devices, "Guest network access"
   ```

3. **Calculate** (`c`): VLSM allocates IP ranges

4. **Review results** (`Tab` → sort by Network):
   ```
   VLAN 10:  192.168.1.0/28   (14 hosts) - Management
   VLAN 100: 192.168.1.16/26  (62 hosts) - Employees  
   VLAN 200: 192.168.1.80/27  (30 hosts) - Guest WiFi
   ```

5. **Export** (`x` → YAML) for documentation

**Efficiency**:
- Supernet: 192.168.1.0/26 (25% of base /24)
- Range: 106 allocated / 113 span = 94% efficient

---

### Example 2: Multi-Floor Building

**Scenario**: 4-floor building with isolated networks.

**Requirements**:
- Floor 1-4: 100, 150, 120, 80 devices respectively
- Base network: 10.10.0.0/16
- 100% growth (default)

**Steps**:

1. Create plan with 10.10.0.0/16

2. Add subnets with descriptions:
   ```
   VLAN 10: Floor 1 Lobby, 100 devices, "Reception and public areas"
   VLAN 20: Floor 2 Operations, 150 devices, "Operations department"
   VLAN 30: Floor 3 Admin, 120 devices, "Administration offices"
   VLAN 40: Floor 4 Management, 80 devices, "Executive management"
   ```

3. Calculate (`c`) - Planned devices doubled (200, 300, 240, 160)

4. Results:
   ```
   VLAN 20: 10.10.0.0/23   (510 hosts) - Floor 2 Operations
   VLAN 30: 10.10.2.0/24   (254 hosts) - Floor 3 Admin
   VLAN 10: 10.10.3.0/24   (254 hosts) - Floor 1 Lobby
   VLAN 40: 10.10.4.0/25   (126 hosts) - Floor 4 Management
   ```

5. Export to CSV for capacity tracking

**Note**: Largest First allocation means Floor 2 (300 planned) gets first subnet.

---

### Example 3: Home Lab with Services

**Scenario**: Home lab with management, servers, IoT, and guest.

**Requirements**:
- Management: 5 devices
- Servers: 20 devices
- IoT: 50 devices
- Guest: 10 devices
- Base: 192.168.0.0/16
- 50% growth (lower overhead)

**Steps**:

1. Create plan 192.168.0.0/16

2. Adjust growth (`p` → Adjust Growth → 50%)

3. Add subnets:
   ```
   VLAN 1: Management, 5 devices, "Admin and monitoring"
   VLAN 10: Servers, 20 devices, "Infrastructure services"
   VLAN 50: IoT Devices, 50 devices, "Smart home devices"
   VLAN 100: Guest Network, 10 devices, "Visitor access"
   ```

4. Calculate - Planned: 8, 30, 75, 15 devices

5. Results:
   ```
   VLAN 50: 192.168.0.0/25  (126 hosts) - IoT Devices
   VLAN 10: 192.168.0.128/27 (30 hosts) - Servers
   VLAN 100: 192.168.0.160/28 (14 hosts) - Guest Network
   VLAN 1: 192.168.0.176/28  (14 hosts) - Management
   ```

6. Export to YAML for firewall configuration

---

## Advanced Scenarios

### Scenario 1: High-Density Network with VLSM

**Challenge**: Optimize large network with varying sizes.

**Requirements**:
- Base: 10.0.0.0/8
- Data Center: 5000 devices
- Corporate: 2000 devices
- 10 Branch Offices: 100 devices each
- Management: 50 devices

**Strategy**: Add largest subnets first for optimal allocation.

**Steps**:

1. Create plan 10.0.0.0/8

2. Add subnets in size order:
   ```
   VLAN 10: Data Center, 5000 devices
   VLAN 100: Corporate Users, 2000 devices
   VLAN 201-210: Branch Office 1-10, 100 devices each
   VLAN 1: Management, 50 devices
   ```

3. Calculate:
   ```
   VLAN 10: 10.0.0.0/19 (8190 hosts) - Data Center
   VLAN 100: 10.0.32.0/21 (2046 hosts) - Corporate
   VLAN 201: 10.0.40.0/25 (126 hosts) - Branch 1
   ...
   VLAN 210: 10.0.44.128/25 (126 hosts) - Branch 10
   VLAN 1: 10.0.45.0/26 (62 hosts) - Management
   ```

**Key Takeaway**: Largest First allocation minimizes wasted IP space.

---

### Scenario 2: Segmented Security Zones

**Challenge**: Strict security isolation between zones.

**Strategy**: Use separate network plans per zone.

**DMZ Network (172.16.0.0/24)**:
```
VLAN 10: Web Servers, 10 devices
VLAN 20: Mail Servers, 5 devices
VLAN 30: DNS Servers, 5 devices
```

**Internal Network (10.0.0.0/16)**:
```
VLAN 100: Corporate Users, 200 devices
VLAN 200: Guest WiFi, 50 devices
```

**Development Network (192.168.0.0/16)**:
```
VLAN 10: Dev Servers, 30 devices
VLAN 20: Test Lab, 20 devices
```

Export each plan to YAML and configure firewall rules between zones.

---

### Scenario 3: Growth Planning

**Challenge**: Design network with capacity for 18-month growth.

**Current**:
- Users: 100 devices
- Servers: 20 devices
- IoT: 50 devices

**Projected Growth**:
- Users: +50% → 150 devices
- Servers: +100% → 40 devices
- IoT: +200% → 150 devices

**Strategy**: Use growth percentage to plan capacity.

**Steps**:

1. Create plan 10.0.0.0/16

2. Set growth to 100% (default doubles capacity)

3. Add current device counts:
   ```
   VLAN 100: Users, 100 devices (planned: 200)
   VLAN 10: Servers, 20 devices (planned: 40)
   VLAN 50: IoT, 50 devices (planned: 100)
   ```

4. Calculate and review:
   ```
   VLAN 100: 10.0.0.0/24 (254 hosts) - Users
   VLAN 50: 10.0.1.0/25 (126 hosts) - IoT
   VLAN 10: 10.0.1.128/26 (62 hosts) - Servers
   ```

5. Utilization tracking:
   - Users: 100/254 (39% current, 79% at growth)
   - IoT: 50/126 (40% current, 79% at growth)  
   - Servers: 20/62 (32% current, 65% at growth)

**Result**: Capacity for 2x growth without redesign. Increase growth % for more headroom.

---

### Scenario 4: Column Configuration

**Challenge**: Hide unused columns to reduce dashboard clutter.

**Steps**:

1. Open preferences (`p`)

2. Select "Configure Columns"

3. Hide unused columns:
   - Press `Space` on "Description" to hide (if not using descriptions)
   - Press `Space` on "Usable" to hide (redundant with CIDR)

4. Reorder columns:
   - Navigate to "VLAN" column
   - Press `→` to move right (swap with "Expected")
   - Result: Name, Expected, VLAN, Planned, Network, CIDR

5. Press Enter to save

**Result**: Cleaner table with only relevant columns in preferred order.

---

## Export Integration

### Ansible Integration

Export to YAML for Ansible playbook:

```yaml
# cidrly export: office-network.yaml
network:
  base: 192.168.1.0/24
  prefix: 24
  growth_percentage: 100
  subnets:
    - vlan: 10
      name: Management
      expected_devices: 10
      planned_devices: 20
      network: 192.168.1.0/28
      cidr: 28
      description: "Network infrastructure"

# Ansible playbook: configure-vlans.yml
---
- name: Configure VLANs
  hosts: switches
  vars_files:
    - office-network.yaml
  tasks:
    - name: Create VLANs
      ios_vlan:
        vlan_id: "{{ item.vlan }}"
        name: "{{ item.name }}"
      loop: "{{ network.subnets }}"
```

---

### Terraform Integration

Export to YAML, convert to Terraform:

```hcl
# variables.tf
variable "subnets" {
  type = map(object({
    cidr_block = string
    vlan_id    = number
    name       = string
  }))
}

# terraform.tfvars (from cidrly YAML)
subnets = {
  management = {
    cidr_block = "192.168.1.0/28"
    vlan_id    = 10
    name       = "Management"
  }
  employees = {
    cidr_block = "192.168.1.16/26"
    vlan_id    = 100
    name       = "Employees"
  }
}

# main.tf
resource "aws_subnet" "subnets" {
  for_each   = var.subnets
  vpc_id     = aws_vpc.main.id
  cidr_block = each.value.cidr_block
  
  tags = {
    Name    = each.value.name
    VLAN_ID = each.value.vlan_id
  }
}
```

---

### CSV Spreadsheet Tracking

Export to CSV for capacity tracking:

```csv
# Network Plan: Office Network
# Base IP: 192.168.1.0/24
# Growth: 100%
# Supernet Efficiency: 44.9%
# Range Efficiency: 94.0%
VLAN,Name,Expected Devices,Planned Devices,Network,CIDR,Usable Hosts,Description
10,Management,10,20,192.168.1.0,28,14,"Network infrastructure"
100,Employees,50,100,192.168.1.16,26,62,"Employee workstations"
200,Guest WiFi,30,60,192.168.1.80,27,30,"Guest network access"
```

Open in Excel/Google Sheets for:
- Utilization formulas
- Capacity planning charts
- Device tracking

---

### Python Scripting

Export to YAML for automation:

```python
import yaml

# Load cidrly YAML export
with open('office-network.yaml', 'r') as f:
    plan = yaml.safe_load(f)

# Generate firewall rules
for subnet in plan['subnets']:
    vlan = subnet['vlan']
    network = f"{subnet['network']}/{subnet['cidr']}"
    name = subnet['name']
    
    print(f"# VLAN {vlan}: {name}")
    print(f"iptables -A FORWARD -s {network} -j ACCEPT")
    print(f"iptables -A FORWARD -d {network} -m state --state ESTABLISHED,RELATED -j ACCEPT")
    print()

# Output:
# VLAN 10: Management
# iptables -A FORWARD -s 192.168.1.0/28 -j ACCEPT
# iptables -A FORWARD -d 192.168.1.0/28 -m state --state ESTABLISHED,RELATED -j ACCEPT
```

---

## Complete Workflow Tutorial

### Planning, Documenting, and Deploying Office Network

**Phase 1: Planning**

1. Gather requirements from stakeholders
2. Count devices per department
3. Estimate 2-year growth
4. Create plan in cidrly (`n`)
5. Set appropriate growth percentage (`p` → Adjust Growth)

**Phase 2: Design**

1. Add all subnets with descriptions (`a`)
2. Calculate allocation (`c`)
3. Review efficiency metrics
4. Sort by different columns to analyze layout (`Tab` → sort)
5. Adjust if efficiency is too low (<50%)

**Phase 3: Documentation**

1. Export to YAML for IaC workflows (`x` → YAML)
2. Export to CSV for capacity tracking (`x` → CSV)
3. Export to PDF for stakeholder presentation (`x` → PDF)
4. Save plan for future reference (`s`)

**Phase 4: Review**

1. Sort by IP range (`Tab` → Network → `Enter`) to visualize layout
2. Check utilization (should be 50-70% for growth headroom)
3. Validate VLAN IDs match organizational standards
4. Get stakeholder approval

**Phase 5: Deployment**

1. Use YAML export in Ansible/Terraform
2. Configure switches with VLAN IDs
3. Assign IP ranges to DHCP servers
4. Configure firewall rules between VLANs
5. Test connectivity per VLAN

**Phase 6: Maintenance**

1. Update plan as devices are added (`e` → Calculate)
2. Monitor utilization quarterly (check CSV export)
3. Plan expansions before hitting 80% capacity
4. Adjust growth percentage if needed

---

**Next**: [User Guide](User-Guide) | [Keyboard Shortcuts](Keyboard-Shortcuts)
