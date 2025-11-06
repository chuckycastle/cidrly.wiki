# Examples and Tutorials

Practical examples and step-by-step tutorials for common network planning scenarios.

## Table of Contents

- [Basic Examples](#basic-examples)
- [Advanced Scenarios](#advanced-scenarios)
- [Real-World Use Cases](#real-world-use-cases)
- [Integration Examples](#integration-examples)

## Basic Examples

### Example 1: Small Office Network

**Scenario**: Plan network for small office with 3 departments.

**Requirements**:
- Management: 10 devices
- Employees: 50 devices
- Guest WiFi: 30 devices
- Base network: 192.168.1.0/24

**Implementation**:

1. Create new plan:
   ```
   Base IP: 192.168.1.0
   Prefix: 24
   Plan Name: Small Office Network
   ```

2. Add Management subnet:
   ```
   VLAN ID: 10
   VLAN Name: Management
   Device Count: 10
   Result: 192.168.1.0/28 (14 hosts)
   ```

3. Add Employees subnet:
   ```
   VLAN ID: 100
   VLAN Name: Employees
   Device Count: 50
   Result: 192.168.1.16/26 (62 hosts)
   ```

4. Add Guest WiFi subnet:
   ```
   VLAN ID: 200
   VLAN Name: Guest WiFi
   Device Count: 30
   Result: 192.168.1.80/27 (30 hosts)
   ```

5. Save and export:
   - Press `s` to save
   - Press `p` to export to YAML/CSV

**Result**:
```
Network: 192.168.1.0/24 (254 hosts total)
Allocated: 106 hosts
Available: 148 hosts
Efficiency: 42%
```

---

### Example 2: Multi-Floor Office Building

**Scenario**: 4-floor building with isolated networks per floor.

**Requirements**:
- Floor 1: 100 devices (lobby)
- Floor 2: 150 devices (operations)
- Floor 3: 120 devices (administration)
- Floor 4: 80 devices (management)
- Base network: 10.10.0.0/16

**Implementation**:

1. Create plan with base 10.10.0.0/16

2. Add subnets:
   ```
   VLAN 10: Floor 1 - Lobby (100 devices) -> 10.10.0.0/25 (126 hosts)
   VLAN 20: Floor 2 - Operations (150 devices) -> 10.10.0.128/24 (254 hosts)
   VLAN 30: Floor 3 - Administration (120 devices) -> 10.10.1.128/25 (126 hosts)
   VLAN 40: Floor 4 - Management (80 devices) -> 10.10.2.0/25 (126 hosts)
   ```

3. Sort by IP range to visualize network layout

---

### Example 3: Home Lab with Services

**Scenario**: Home lab with management, servers, IoT, and guest network.

**Requirements**:
- Management: 5 devices
- Servers: 20 devices
- IoT Devices: 50 devices
- Guest Network: 10 devices
- Base network: 192.168.0.0/16

**Implementation**:

```
VLAN 1: Management (5 devices) -> 192.168.0.0/29 (6 hosts)
VLAN 10: Servers (20 devices) -> 192.168.0.8/27 (30 hosts)
VLAN 50: IoT Devices (50 devices) -> 192.168.0.40/26 (62 hosts)
VLAN 100: Guest Network (10 devices) -> 192.168.0.104/28 (14 hosts)
```

Export to YAML for firewall rules integration.

---

## Advanced Scenarios

### Scenario 1: High-Density Network with VLSM

**Challenge**: Optimize large network with varying subnet sizes using VLSM.

**Requirements**:
- Base network: 10.0.0.0/8
- Data Center: 5000 devices
- Corporate Users: 2000 devices
- Branch Offices: 10 locations × 100 devices
- Management: 50 devices

**Strategy**: Add largest subnets first for optimal VLSM allocation.

**Implementation**:

1. Data Center (largest):
   ```
   VLAN 10: 5000 devices -> 10.0.0.0/19 (8190 hosts, 61% efficiency)
   ```

2. Corporate Users:
   ```
   VLAN 100: 2000 devices -> 10.0.32.0/21 (2046 hosts, 97% efficiency)
   ```

3. Branch Offices (10 subnets):
   ```
   VLAN 201-210: 100 devices each -> /25 allocations (126 hosts each)
   ```

4. Management (smallest):
   ```
   VLAN 1: 50 devices -> 10.0.45.0/26 (62 hosts, 80% efficiency)
   ```

**Key takeaway**: VLSM automatically optimizes allocation across diverse subnet sizes.

---

### Scenario 2: Segmented Security Zones

**Challenge**: Network with strict security isolation between zones.

**Security zones**:
- DMZ: Public-facing servers
- Internal: Trusted users
- Development: Dev/test environments
- Management: Network infrastructure

**Strategy**: Use separate network plans per security zone.

**DMZ Network** (172.16.0.0/24):
```
VLAN 10: Web Servers (10 devices) -> 172.16.0.0/28
VLAN 20: Mail Servers (5 devices) -> 172.16.0.16/29
VLAN 30: DNS Servers (5 devices) -> 172.16.0.24/29
```

**Internal Network** (10.0.0.0/16):
```
VLAN 100: Corporate Users (200 devices) -> 10.0.0.0/24
VLAN 200: Guest WiFi (50 devices) -> 10.0.1.0/26
```

**Development Network** (192.168.0.0/16):
```
VLAN 10: Dev Servers (30 devices) -> 192.168.0.0/27
VLAN 20: Test Lab (20 devices) -> 192.168.0.32/27
```

Export each plan to YAML and configure firewall rules between zones.

---

### Scenario 3: Dynamic Network with Growth Planning

**Challenge**: Design network with 50% growth capacity over 18 months.

**Current requirements**:
- Users: 100 devices
- Servers: 20 devices
- IoT: 50 devices

**Growth plan**:
- Users: +50% (150 devices)
- Servers: +100% (40 devices)
- IoT: +200% (150 devices)

**Strategy**: Allocate subnets based on projected sizes, not current needs.

**Implementation**:

```
Base IP: 10.0.0.0/16

VLAN 100: Users (plan for 150) -> 10.0.0.0/24 (254 hosts)
  Current: 100/254 (39%)
  At growth: 150/254 (59%)

VLAN 50: IoT (plan for 150) -> 10.0.1.0/24 (254 hosts)
  Current: 50/254 (19%)
  At growth: 150/254 (59%)

VLAN 10: Servers (plan for 40) -> 10.0.2.0/26 (62 hosts)
  Current: 20/62 (32%)
  At growth: 40/62 (64%)
```

**Key takeaway**: Plan for growth by allocating larger subnets upfront.

---

## Real-World Use Cases

### Use Case 1: ISP Subnet Delegation

**Scenario**: ISP assigns /22 to business customer.

**Implementation**:
```
Base IP: 203.0.113.0/22 (public IP block)

VLAN 10: Office Network (200 devices) -> 203.0.113.0/24 (254 hosts)
VLAN 20: Guest WiFi (100 devices) -> 203.0.114.0/25 (126 hosts)
VLAN 30: VoIP Phones (50 devices) -> 203.0.114.128/26 (62 hosts)

Reserved: 203.0.115.0/24 (future expansion)
```

Export to CSV for customer documentation.

---

### Use Case 2: Multi-Tenant Data Center

**Scenario**: Data center with multiple customers.

**Implementation**:
```
Base IP: 10.0.0.0/8

VLAN 100: Tenant A (500 VMs) -> 10.0.0.0/23 (510 hosts)
VLAN 200: Tenant B (200 VMs) -> 10.0.2.0/24 (254 hosts)
VLAN 300: Tenant C (100 VMs) -> 10.0.3.0/25 (126 hosts)
VLAN 1: Management (50 devices) -> 10.0.3.128/26 (62 hosts)
```

Export to JSON for automation scripts.

---

### Use Case 3: Campus Network

**Scenario**: University campus with 10 buildings.

**Strategy**: Create separate plan per building.

**Building 1 Example** (10.1.0.0/16):
```
VLAN 10: Students -> 10.1.0.0/23 (510 hosts)
VLAN 20: Faculty -> 10.1.2.0/25 (126 hosts)
VLAN 30: Labs -> 10.1.2.128/24 (254 hosts)
VLAN 40: Guest -> 10.1.3.128/26 (62 hosts)
```

Repeat for buildings 2-10 with base networks 10.2.0.0/16 through 10.10.0.0/16.

Export all plans to YAML for centralized management.

---

## Integration Examples

### Ansible Integration

Export to YAML, use in Ansible playbook:

```yaml
# Ansible playbook
---
- name: Configure VLANs from cidrly export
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

### NetBox Integration

Export to CSV, import to NetBox IPAM:

```python
import csv
import pynetbox

nb = pynetbox.api('https://netbox.example.com', token='TOKEN')

with open('office-network.csv', 'r') as f:
    reader = csv.DictReader(f)
    for row in reader:
        nb.ipam.prefixes.create(
            prefix=row['IP Range'],
            vlan=row['VLAN ID'],
            description=row['VLAN Name']
        )
```

---

### Python Scripting

Export to JSON, process with Python:

```python
import json

with open('office-network.json', 'r') as f:
    plan = json.load(f)

# Generate firewall rules
for subnet in plan['subnets']:
    vlan_id = subnet['vlan']
    network = subnet['network']
    name = subnet['name']
    
    print(f"# VLAN {vlan_id}: {name}")
    print(f"iptables -A FORWARD -s {network} -j ACCEPT")
```

---

## Tutorial: Complete Workflow

### Phase 1: Planning

1. Gather requirements from stakeholders
2. Count devices per department
3. Determine security requirements
4. Plan for 2-year growth
5. Create initial plan in cidrly

### Phase 2: Documentation

1. Export to YAML for architecture documentation
2. Export to CSV for spreadsheet tracking
3. Export to PDF for stakeholder presentation

### Phase 3: Review

1. Sort by IP range to review layout
2. Check utilization (target 50-70% for growth)
3. Validate VLAN IDs match standards
4. Get stakeholder approval

### Phase 4: Deployment

1. Export to YAML for automation
2. Configure switches with VLAN IDs
3. Assign IP ranges to DHCP servers
4. Configure firewall rules between VLANs
5. Test connectivity per VLAN

### Phase 5: Maintenance

1. Save plan for future reference
2. Update plan as devices are added
3. Monitor utilization quarterly
4. Plan expansions before hitting 80% capacity

---

**Next**: [User Guide](User-Guide) | [Keyboard Shortcuts](Keyboard-Shortcuts)
