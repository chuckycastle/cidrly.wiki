# Tutorial: Data Center Network Planning

Design a data center network with segregated tiers and strict capacity planning.

## Scenario

Small data center with:
- Web tier (20 servers)
- Application tier (30 servers)
- Database tier (10 servers)
- Storage network (15 devices)
- Management network (5 devices)

## Network Requirements

**Base Network**: `172.16.0.0/16`
**Strategy**: Isolated tiers with no growth (exact capacity)

## Implementation

### 1. Create Plan with No Growth

```bash
cidrly
```

Create plan:
- Base IP: `172.16.0.0`
- Prefix: `16`
- Name: `DataCenter Primary`

Immediately adjust growth:
1. Press `p` → Adjust Growth
2. Enter `0` (no growth, exact capacity)

### 2. Add Tier VLANs

**Web Tier** (VLAN 10):
- Expected: 20
- Description: Frontend web servers

**Application Tier** (VLAN 20):
- Expected: 30
- Description: Application servers and APIs

**Database Tier** (VLAN 30):
- Expected: 10
- Description: Database servers and replicas

**Storage Network** (VLAN 40):
- Expected: 15
- Description: SAN and NAS devices

**Management** (VLAN 100):
- Expected: 5
- Description: Out-of-band management

### 3. Calculate and Verify

Press `c` to calculate.

**With 0% growth, subnets are sized exactly:**
- Application: /27 (30 hosts)
- Web: /27 (20 hosts)
- Storage: /28 (15 hosts)
- Database: /28 (10 hosts)
- Management: /29 (5 hosts)

### 4. Review Efficiency Metrics

Check supernet efficiency:
- Should be >95% with exact sizing
- Range efficiency shows IP utilization

### 5. Export for Documentation

Export to multiple formats:
1. Press `x` → Select `YAML`
2. Press `x` → Select `CSV`
3. Press `x` → Select `PDF`

Use YAML for automation, CSV for inventory, PDF for documentation.

## Data Center Best Practices

- **Zero growth**: Data centers plan exact capacity
- **Tier isolation**: Separate VLANs for each application tier
- **Management network**: Always have out-of-band access
- **Storage network**: Dedicated VLAN for SAN/NAS traffic
- **Documentation**: Export to multiple formats for different audiences

## Advanced Considerations

- Add redundancy VLANs for HA configurations
- Plan for DR site with identical layout
- Consider using /8 or /12 base network for large deployments

---

**Previous**: [Campus Network](Tutorial:-Campus-Network-Design) | **Next**: [Multi-VLAN Configuration](Tutorial:-Multi-VLAN-Configuration)

---

**Note:** This tutorial has been updated for cidrly v0.4.0. New features include manual network address editing (`m` → Manual Edit) and auto-fit subnet allocation (`m` → Auto-Fit). See [Advanced Features](Tutorial:-Advanced-Features) for details.

**Last Updated:** v0.4.0 (2025-11-08)
