# F5 Hub-and-Spoke Automation — Discovery Report

**Generated:** 2026-05-21  
**Queries run:** `F5 hub spoke automation`, `F5 hub-and-spoke`, `BIG-IP hub spoke automation`, `F5 networks hub spoke terraform`, `F5 hub spoke ansible`, `BIG-IP hub spoke inspection VPC firewall Terraform`  
**Search method:** GitHub web search + direct repo page fetches (api.github.com blocked by network policy; github.com allowed)

---

## Summary

No single public repo is titled "F5 hub-and-spoke automation" — the pattern is implemented across several repos, either as a primary use case or as a sub-architecture within broader F5 cloud deployment frameworks. The most directly relevant hub-spoke implementations are the Transit Gateway firewall sandwich (f5-tgw-examples) and the Secure Cloud Architecture (terraform-aws-f5-sca). The F5 Distributed Cloud XC examples also contain hub-spoke multi-cloud topologies. Supporting infrastructure (the Terraform provider, AWS BIG-IP module, and Ansible collections) are the building blocks used in all of these.

---

## Repos Found

---

### 1. f5devcentral/f5-tgw-examples

| Field | Value |
|---|---|
| **URL** | https://github.com/f5devcentral/f5-tgw-examples |
| **Stars** | 1 |
| **Forks** | 1 |
| **Language** | HCL (100%) |
| **License** | Apache-2.0 |
| **Last updated** | 2021 (33 commits) |
| **Org** | F5 DevCentral (community-supported) |

**What it does:** This is the closest match to a hub-and-spoke BIG-IP automation repo. It implements two patterns:

1. **TGW Connect** — Transit Gateway Connect demo (incomplete per the README).
2. **Firewall Sandwich (primary focus)** — BIG-IP load-balancing multiple firewall devices in an Active/Active inspection VPC, deployed behind AWS Transit Gateway. Traffic from a Client VPC is routed through an Inspection VPC transparently via TGW route tables. BIG-IP sits in the Inspection VPC, preserving source/destination IPs (translate-address disabled, translate-port disabled, fastL4 profile). BIG-IP uses Auto Lasthop to maintain connection symmetry with A/A firewalls.

**Topology:**
```
Client VPC (10.0.0.0/16)
    └─► TGW ─► Inspection VPC (10.1.0.0/16)
                    └─► BIG-IP (internal: 10.1.7.x, external: 10.1.3.x)
                            └─► FW-1, FW-2 (transparent inline)
                                    └─► TGW ─► Workload VPC (10.2.0.0/16)
```

**Automation:** Pure Terraform (`terraform/` and `vpc/` directories). Post-Terraform, BIG-IP TMSH commands are output for manual configuration of the virtual servers (not fully automated via ATC). Production-gap noted: single-AZ only, failover not fully wired to route table updates.

**Key patterns:**
- `fastL4` virtual servers with `translate-address disabled translate-port disabled` for transparent pass-through
- Floating self-IP for failover
- Pool members are the FW device IPs; return pool is a TGW attachment IP

**Reference:** Based on [AWS blog: Working with Route Tables in AWS Transit Gateway](https://aws.amazon.com/blogs/architecture/field-notes-working-with-route-tables-in-aws-transit-gateway/)

---

### 2. f5devcentral/terraform-aws-f5-sca

| Field | Value |
|---|---|
| **URL** | https://github.com/f5devcentral/terraform-aws-f5-sca |
| **Stars** | ~20+ (persisted output, exact not captured) |
| **Language** | HCL |
| **License** | Apache-2.0 |
| **Org** | F5 DevCentral |

**What it does:** The **Secure Cloud Architecture (SCA)** is F5's reference architecture for cloud deployments — described as "location & cloud agnostic, flexible and repeatable." It is designed as a conceptual deployment pattern that adapts to customer requirements. In AWS, it implements a hub-and-spoke-style security stack where BIG-IP serves as the security/inspection layer for traffic entering and leaving application VPCs. Uses the full F5 Automation Toolchain (DO, AS3, CFE) for device and app configuration.

**Automation:** Terraform with F5 ATC (Declarative Onboarding, Application Services 3, Cloud Failover Extension). BIG-IP runtime-init for initial bootstrap. CloudFormation/ARM integration optional.

**Key patterns:**
- Cloud-agnostic reference architecture
- DO for BIG-IP onboarding (hostname, NTP, licensing, HA)
- AS3 for application service configuration
- CFE for cloud failover (updates cloud route tables/EIPs during failover)
- Reusable Terraform modules

---

### 3. f5devcentral/f5-xc-terraform-examples

| Field | Value |
|---|---|
| **URL** | https://github.com/f5devcentral/f5-xc-terraform-examples |
| **Stars** | ~50+ (large active repo) |
| **Language** | HCL |
| **License** | Apache-2.0 |
| **Org** | F5 DevCentral |

**What it does:** Terraform examples for **F5 Distributed Cloud (XC)** — F5's SaaS-based network and security platform. XC natively implements hub-and-spoke multi-cloud networking (called "Multi-Cloud Networking" or MCN). Examples cover:
- Azure BIG-IP + XC integration (Bot Defense with BIG-IP Connector)
- Multi-cloud site connectivity (AWS, Azure, GCP)
- XC App Connect and Network Connect for hub-spoke VPC/VNet connectivity

**Automation:** Terraform-only (HCL). Both console-equivalent config and Terraform automation provided side-by-side. XC is itself a managed hub-spoke overlay network — this repo automates its deployment.

**Key distinction from traditional BIG-IP:** XC is the next-gen approach; no BIG-IP TMOS management required. The hub-spoke topology is baked into the XC platform.

---

### 4. JeffGiroux/f5_terraform

| Field | Value |
|---|---|
| **URL** | https://github.com/JeffGiroux/f5_terraform |
| **Stars** | 37 |
| **Forks** | 51 |
| **Language** | HCL (67%), Shell (33%) |
| **License** | Apache-2.0 |
| **Last updated** | Active (924 commits) |

**What it does:** Comprehensive Terraform deployment collection for BIG-IP in AWS, Azure, and GCP. Not hub-spoke-specific but contains the building blocks used in hub-spoke patterns — multi-NIC BIG-IP deployments, HA pairs, failover, and F5 ATC integration. Each cloud has its own subdirectory with standalone and HA examples.

**Automation:** Terraform + Shell scripts. Uses F5 runtime-init for BIG-IP bootstrap. DO for onboarding, AS3 for app config.

**Notable:** Jeff Giroux is an F5 Solutions Architect — this is an authoritative community reference. The Azure and AWS examples include scenarios deployable in hub-spoke VNet/VPC architectures (the Terraform deploys BIG-IP into existing subnets, so it slots into whatever hub/spoke topology is pre-built).

---

### 5. F5Networks/terraform-provider-bigip

| Field | Value |
|---|---|
| **URL** | https://github.com/F5Networks/terraform-provider-bigip |
| **Stars** | 111 |
| **Forks** | 130 |
| **Language** | Go (99.5%) |
| **License** | MPL-2.0 |
| **Latest release** | v1.26.0 (March 2026) |
| **Org** | F5Networks (official) |

**What it does:** The **official Terraform provider for BIG-IP**. Provides iControlREST-based resources to configure BIG-IP LTM, GTM, ASM, and more directly from Terraform. Supports BIG-IP 14.x–17.x. Used as the `bigip` provider in any Terraform-based hub-spoke automation that configures BIG-IP application services (virtual servers, pools, iRules, profiles) rather than just provisioning the VM.

**Key use in hub-spoke:** When a BIG-IP is deployed (via `terraform-aws-bigip-module` or `JeffGiroux/f5_terraform`), this provider handles configuring the traffic management layer — VIPs, load balancing, and policy — in the hub inspection VPC.

**Registry:** [registry.terraform.io/providers/F5Networks/bigip](https://registry.terraform.io/providers/F5Networks/bigip/latest/docs)

---

### 6. F5Networks/terraform-aws-bigip-module

| Field | Value |
|---|---|
| **URL** | https://github.com/F5Networks/terraform-aws-bigip-module |
| **Stars** | 10 |
| **Forks** | 26 |
| **Language** | HCL (71.8%), Shell (11.7%), Go (9.8%) |
| **License** | Apache-2.0 |
| **Latest release** | v1.2.6 (April 2025) |
| **Org** | F5Networks (official) |

**What it does:** Official Terraform module for deploying N-NIC BIG-IP instances in AWS. Supports 1-NIC through N-NIC configurations, HA pairs via `count`, dynamic or static private IP allocation, BYOL and PAYG licensing, and AWS Secrets Manager for password management. Installs the full F5 Automation Toolchain (DO, AS3, TS, FAST, CFE) at boot via runtime-init.

**Interfaces:**
- `mgmt_subnet_ids` — management NIC
- `external_subnet_ids` — external/untrust NIC (public IPs supported)
- `internal_subnet_ids` — internal/trust NIC

**Key use in hub-spoke:** This is the module used to drop a BIG-IP into the hub/inspection VPC in AWS. Combine with `terraform-provider-bigip` to configure traffic management post-deployment.

**InSpec testing:** Includes InSpec profile to verify ATC component readiness post-deploy (DO, AS3, TS, CFE endpoints).

---

### 7. F5Networks/f5-ansible

| Field | Value |
|---|---|
| **URL** | https://github.com/F5Networks/f5-ansible |
| **Stars** | 28 |
| **Forks** | 8 |
| **Language** | Python (99.6%) |
| **License** | GPL-3.0 |
| **Org** | F5Networks (official) |

**What it does:** The **imperative Ansible collection** for BIG-IP/BIG-IQ (`f5networks.f5_modules`). Provides Ansible modules for managing BIG-IP configuration imperatively — VIPs, pools, nodes, profiles, iRules, certificates, user management, etc. Red Hat Ansible Certified Content (supported via AAP).

**Requirements:** Ansible ≥ 2.16, Python ≥ 3.9.

**Install:** `ansible-galaxy collection install f5networks.f5_modules`

**Key use in hub-spoke:** Ansible playbooks using this collection can configure BIG-IP virtual servers and pools in an inspection/hub VPC after the infrastructure is provisioned by Terraform. Complements `f5-ansible-bigip` (declarative, AS3-based) for teams preferring imperative control.

---

### 8. tabernarious/f5-automation

| Field | Value |
|---|---|
| **URL** | https://github.com/tabernarious/f5-automation |
| **Stars** | 1 |
| **Forks** | 0 |
| **Language** | HTML (100%) — contains Ansible playbooks and AS3 JSON |
| **License** | None |

**What it does:** Personal learning/migration repo exploring F5 automation. Covers AS3 declarations, Ansible BIG-IP module usage (`ansible/2_bigip_upgrade`), and conceptual guidance on migrating from manual F5 management to automation-first. Goals document focuses on using AS3 and Ansible Tower for IaC-style BIG-IP management. Not hub-spoke-specific.

**Relevance:** Low for hub-spoke architecture; useful as an AS3 + Ansible pattern reference.

---

## Notable Code Patterns

### Transparent Firewall Sandwich (f5-tgw-examples)
```bash
# TMSH to set up transparent pass-through virtual servers
create /net self external-float address 10.1.3.86/24 traffic-group traffic-group-1 allow-service none vlan external
create /ltm pool fw_pool members replace-all-with { 10.1.3.240:0 10.1.3.182:0 }
create /ltm virtual to_fw_vs destination 10.0.0.0:0 ip-protocol any pool fw_pool \
  translate-address disabled translate-port disabled mask 255.0.0.0 \
  profiles replace-all-with { fastL4 } vlans replace-all-with { internal } vlans-enabled
```

### BIG-IP AWS Module (N-NIC hub placement)
```hcl
module bigip {
  source                     = "F5Networks/bigip-module/aws"
  prefix                     = "bigip-hub-inspection"
  ec2_key_name               = aws_key_pair.key.key_name
  mgmt_subnet_ids            = [{ subnet_id = aws_subnet.mgmt.id, public_ip = true, private_ip_primary = "" }]
  mgmt_securitygroup_ids     = [aws_security_group.mgmt.id]
  external_subnet_ids        = [{ subnet_id = aws_subnet.external.id, public_ip = true, private_ip_primary = "", private_ip_secondary = "" }]
  external_securitygroup_ids = [aws_security_group.external.id]
  internal_subnet_ids        = [{ subnet_id = aws_subnet.internal.id, public_ip = false, private_ip_primary = "" }]
  internal_securitygroup_ids = [aws_security_group.internal.id]
}
```

### Ansible BIG-IP Pool Configuration
```yaml
- name: Create hub inspection pool
  f5networks.f5_modules.bigip_pool:
    name: fw_inspection_pool
    lb_method: round-robin
    state: present
  delegate_to: localhost
```

---

## Architecture Patterns Observed

### Pattern 1: AWS Transit Gateway + BIG-IP Firewall Sandwich
**Repos:** f5-tgw-examples  
**Stack:** Terraform (HCL) + manual TMSH  
**Use case:** Centralized inspection in hub VPC; BIG-IP load-balances A/A firewalls; TGW routes spoke traffic through inspection subnet  
**Maturity:** Proof-of-concept; single-AZ, failover incomplete

### Pattern 2: F5 Secure Cloud Architecture (SCA)
**Repos:** terraform-aws-f5-sca  
**Stack:** Terraform + DO + AS3 + CFE + runtime-init  
**Use case:** Hub-and-spoke reference architecture adaptable to any cloud; BIG-IP as security service insertion point  
**Maturity:** Production reference; used by F5 Professional Services

### Pattern 3: F5 Distributed Cloud (XC) MCN
**Repos:** f5-xc-terraform-examples  
**Stack:** Terraform + XC platform  
**Use case:** SaaS-managed hub-spoke overlay across AWS/Azure/GCP; no BIG-IP TMOS required  
**Maturity:** Production; actively maintained by F5

### Pattern 4: Terraform + Provider (general BIG-IP in cloud)
**Repos:** JeffGiroux/f5_terraform, F5Networks/terraform-aws-bigip-module, terraform-provider-bigip  
**Stack:** Terraform + iControlREST  
**Use case:** BIG-IP provisioning + config in any VPC/VNet; composable building block for hub-spoke  
**Maturity:** Production; official F5 modules

### Pattern 5: Ansible Imperative Configuration
**Repos:** F5Networks/f5-ansible  
**Stack:** Ansible Galaxy collection  
**Use case:** Day-2 operations, incremental config changes, CI/CD pipelines for BIG-IP in hub VPC  
**Maturity:** Production; Red Hat AAP certified

---

## Gaps / What's Missing

1. **No single "F5 Hub-and-Spoke" reference repo** — the pattern is assembled from multiple components (networking Terraform + BIG-IP module + provider + ATC declarations).
2. **f5-tgw-examples is the best match** but is 4 years old, single-AZ, and not fully automated (TMSH output requires manual execution).
3. **Azure hub-spoke with BIG-IP** — no direct F5 repo found. `JeffGiroux/f5_terraform/Azure` is the closest, but not hub-spoke-specific.
4. **Ansible hub-spoke end-to-end** — no repo automates full hub-spoke provisioning (VPC + BIG-IP + config) via Ansible alone.
5. **ARM templates** — no F5-maintained ARM templates for hub-spoke found in public repos.

---

## Recommended Starting Point

If building F5 hub-and-spoke automation on AWS:
1. Use `F5Networks/terraform-aws-bigip-module` to place BIG-IP in the inspection/hub VPC
2. Wire TGW route tables to send spoke traffic to the inspection subnet (see `f5-tgw-examples` topology)
3. Use `F5Networks/terraform-provider-bigip` or DO/AS3 declarations to configure transparent virtual servers
4. Use `F5Networks/f5-ansible` for Day-2 config management
5. Reference `f5devcentral/terraform-aws-f5-sca` for the overall security architecture pattern

For Azure, use `JeffGiroux/f5_terraform/Azure` as the BIG-IP deployment base and build hub VNet peering around it.

For next-gen (no TMOS), evaluate `f5devcentral/f5-xc-terraform-examples` — XC handles the hub-spoke overlay natively.

---

## Sources

| Repo | URL |
|---|---|
| f5devcentral/f5-tgw-examples | https://github.com/f5devcentral/f5-tgw-examples |
| f5devcentral/terraform-aws-f5-sca | https://github.com/f5devcentral/terraform-aws-f5-sca |
| f5devcentral/f5-xc-terraform-examples | https://github.com/f5devcentral/f5-xc-terraform-examples |
| JeffGiroux/f5_terraform | https://github.com/JeffGiroux/f5_terraform |
| F5Networks/terraform-provider-bigip | https://github.com/F5Networks/terraform-provider-bigip |
| F5Networks/terraform-aws-bigip-module | https://github.com/F5Networks/terraform-aws-bigip-module |
| F5Networks/f5-ansible | https://github.com/F5Networks/f5-ansible |
| tabernarious/f5-automation | https://github.com/tabernarious/f5-automation |
| aws-ia/terraform-aws-network-hubandspoke | https://github.com/aws-ia/terraform-aws-network-hubandspoke |
