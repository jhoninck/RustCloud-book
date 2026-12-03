# Chapter 17 — Integrated Security and Networking Without Ubiquiti UniFi

*RustCloud — The Open Business Cloud*

**Copyright © 2026 Infochain N.V. and respective contributors.**  
**License:** [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).  
**Status:** Proposed default deployment profile, subject to security and compatibility validation.

## 17.1 A product that works on an existing business network

RustCloud is meant to be adopted by ordinary small and medium-sized businesses. A customer should not have to replace an otherwise satisfactory internet connection, purchase a specific brand of router, or engage a network redesign project simply to install a private AI and business-cloud appliance.

This chapter describes **RustCloud's default deployment profile**: keep the customer's existing ISP or business router and implement the appliance's own firewall, encrypted remote-access path, and virtual-machine network isolation on the same physical RustCloud computer.

This is not equivalent to placing an unprotected server directly on a public fixed IP. A working upstream router/firewall and a hardened host are both part of the design. Where an existing router cannot provide the necessary basic protections, it must be reconfigured or replaced; a software firewall cannot repair every weakness in the customer's wider network.

> **Design rule:** RustCloud must be secure behind a supported ordinary business router, without being the customer's primary internet gateway.

## 17.2 What we are—and are not—replacing

RustCloud replaces the **requirement for a dedicated UniFi gateway**. It does not eliminate the need for:

- an ISP modem/router or other approved internet gateway;
- safe local switching and Wi-Fi;
- an operating-system firewall;
- authenticated application and administrative access;
- isolation between application VMs and the host;
- backups, updates, logs, and incident-response procedures.

The RustCloud appliance remains a **network endpoint**, not an inline router carrying every employee's traffic. This is deliberate: if the appliance is restarted, fails, or is removed for replacement, the customer's internet connection and unrelated business devices can continue operating.

## 17.3 Logical topology

```text
                 Internet / fixed or dynamic IP
                               |
                    Existing ISP/business router
                       (basic edge firewall)
                               |
                     Customer LAN or VLAN
                               |
                        RustCloud appliance
                      Ubuntu 26.04 LTS host
                       /                \
            Restricted Rust       Linux nftables
            network manager      host firewall
                       \                /
                        Cloud Hypervisor
                           /        \
                       VM A          VM B
                    application    isolated service
                               |
                     outbound WireGuard tunnel
                               |
                 Central operations / optional EU backup
```

The virtual-machine links are logical, not physical cables. The site may have an existing VLAN, but RustCloud must remain supportable even where the ISP router offers no advanced VLAN administration.

## 17.4 The security model: zero exposed management services

The default should be **deny unsolicited inbound connections from the internet** to the RustCloud host. Do not configure public port forwarding for SSH, Cloud Hypervisor, internal storage administration, debugging endpoints, or the Rust infrastructure controller. Avoid UPnP-created openings and check IPv6 exposure independently of IPv4 NAT behavior.

Customer-facing application access can be provided locally over authenticated HTTPS. Approved external access can travel through centrally operated gateways and an outbound encrypted tunnel, with application-level identity checks. Reaching the VPN is not a substitute for authorization to use an application or read a file.

A fixed public IP is not required for this model. A dynamic address or carrier-grade NAT may be acceptable if the outbound tunnel works reliably and the upstream network permits it.

## 17.5 Rust-controlled, Linux-enforced security

This design is Rust-first, not a pure-Rust networking kernel.

| Capability | Proposed technology | Boundary |
|---|---|---|
| Firewall enforcement | Linux Netfilter/nftables | Linux kernel / host |
| Firewall policy generation | Restricted Rust network manager | Privileged management process |
| Link, address, route management | Linux Netlink / Netplan | Host networking |
| Secure tunnel | Kernel WireGuard, managed by Rust | Host-to-approved service |
| VM virtual NICs | Cloud Hypervisor virtio-net + TAP | Guest/host boundary |
| VM traffic filtering | Host nftables and appropriate virtual networking | Inter-VM and host boundary |
| User interface | Dioxus or selected client | Unprivileged application |
| Logging and health probes | Rust service + OS facilities | Operations plane |

Rust can validate desired-state manifests, generate rulesets, invoke established kernel APIs, and monitor the outcome. It should not run with unrestricted root privileges merely because its user interface allows an administrator to request network changes. Use a minimal privileged helper with strict input validation and authenticated local communication.

## 17.6 Defense in depth on a single appliance

Without UniFi, the appliance host becomes particularly important. The network policy should explicitly distinguish:

1. **User-accessible applications** — HTTPS endpoints available to authorized customer devices.
2. **Application VMs** — services isolated according to application and data requirements.
3. **Host administration** — restricted access to Ubuntu configuration, VM control, and secrets.
4. **Operations tunnel** — narrowly scoped, authenticated connectivity to Infochain's management services.
5. **Optional third-party workloads** — prohibited by default; only permitted in separately evaluated, isolated configurations.

The Linux host's firewall must control traffic to the host itself and, where required, traffic being forwarded to or between VMs. These are different packet paths and should be tested separately. The Cloud Hypervisor VM manager must keep its Unix-socket API private to an authorized controller.

The appliance should be patched and rebooted under a controlled maintenance policy, and disk encryption, Secure Boot/TPM integration where supported, and credential management should be included in the hardware acceptance plan.

## 17.7 An illustrative security policy

The following shows policy intent rather than executable commands:

```toml
[site]
profile = "existing-router"
customer_id = "example-customer"

[host]
public_management_ports = false
ipv4_inbound_default = "deny"
ipv6_inbound_default = "deny"

[application_access]
customer_lan_https = "allow-authenticated"
guest_access = "deny-by-default"

[remote_operations]
transport = "outbound-wireguard"
allowed_targets = ["management-gateway"]

[virtual_machines]
inter_vm_traffic = "deny-by-default"
management_socket = "local-only"
```

The intended result should be testable independently of the specific firewall syntax. It is safer to compile approved policy intent into a validated nftables ruleset than to let arbitrary plugins or AI-generated scripts edit host networking as root.

## 17.8 How applications reach the network

Cloud Hypervisor exposes virtual NICs to guests through virtio networking and host TAP devices. A RustCloud controller can create suitable host networking and assign VM NICs according to a versioned configuration. The architecture must distinguish:

- connections initiated by an application VM;
- application access from the customer LAN;
- traffic between guest VMs;
- traffic to the Ubuntu host's privileged interfaces;
- traffic to the remote-management or backup tunnel.

A VM's network permissions should follow its **declared application role**, rather than assuming that every VM may contact every other VM or the internet. Marketplace extensions must request and justify any extra network permissions.

## 17.9 Remote work and mobile clients

RustCloud must serve browser, desktop, and mobile clients. Local LAN access is useful in the office, but offsite users also need a secure path. The default approach is:

1. User opens an approved RustCloud endpoint over HTTPS.
2. The public access gateway applies TLS and routing controls.
3. Traffic reaches the appliance through an already established outbound encrypted tunnel.
4. The RustCloud application authenticates and authorizes the user and requested action.
5. Audit logs record relevant access without collecting unnecessary personal information.

A tunnel protects transport. It does not guarantee application security, nor does it mean all external access must be enabled for every customer. Remote access and offsite backup are separate products and permissions.

## 17.10 The customer LAN is not automatically trusted

Even when an appliance sits behind a router, an infected employee computer may attempt to connect directly to internal services. Therefore:

- Local users must authenticate to applications.
- Management APIs must not listen on general LAN interfaces.
- Sensitive VM endpoints must not be freely addressable from every client.
- Lateral movement between guests must be restricted.
- Local DNS names must not be mistaken for an access-control boundary.
- IPv6 must receive explicit firewall treatment.

Where customers already have VLANs, RustCloud should support them. Where they do not, host-based policy must enforce the minimum boundaries necessary for secure operation. Some deeper protections, such as isolating compromised employee devices from each other, belong to the customer network and cannot be guaranteed by the RustCloud host.

## 17.11 Safe policy changes and recovery from mistakes

Networking has a particularly severe failure mode: a single incorrect rule can disconnect the very system meant to fix it. The Rust network manager should therefore:

- produce a diff before applying a change;
- reject malformed or overbroad policies;
- keep a known-good configuration;
- apply rule changes atomically where possible;
- check management connectivity after applying changes;
- revert automatically if essential connectivity fails within a defined window;
- provide a local, documented recovery mechanism when remote access is impossible.

The ruleset and the controller must start safely after reboot, including when a tunnel cannot yet connect. **Fail closed for privileged management** must not translate into unnecessarily disconnecting customer LAN access to approved local applications.

## 17.12 Fixed IP, NAT, and the temptation to plug in directly

Customers sometimes ask whether RustCloud can be connected directly to a fixed public-IP network. Technically, a hardened host can be placed on a public network with strictly configured firewall and service exposure. That does not make it the right default for a small-business appliance.

A public interface increases the importance of IPv6 policy, service-binding configuration, patch discipline, incident response, and exposure monitoring. It also removes some protective separation provided by an upstream router.

**RustCloud's default is to remain behind the existing business router.** Direct public attachment, if supported at all, requires a separately reviewed deployment profile and acceptance testing. It is not part of this chapter's standard configuration.

## 17.13 Operational advantages of the router-independent approach

For Infochain N.V., supporting an existing router has major commercial benefits:

- No mandatory purchase of additional network equipment.
- Faster installation through telecom dealers with diverse ISP relationships.
- Fewer vendor-specific hardware SKUs to stock and replace.
- Less dependency on a single networking manufacturer.
- Lower risk that appliance servicing interrupts the customer's wider internet connection.
- A consistent host-security baseline across customers.
- Easier deployment to customers with existing professional network teams.

These advantages come with a trade-off: RustCloud cannot centrally enforce every LAN or Wi-Fi policy unless the customer permits integration with its network infrastructure.

## 17.14 Limitations and residual risks

A host firewall cannot protect the appliance against every threat. We must acknowledge:

- Compromised or badly configured upstream routers.
- Unsafe customer Wi-Fi or unmanaged endpoints.
- A malicious local device that can reach allowed application interfaces.
- Hardware compromise, stolen disks, or firmware vulnerabilities.
- Invalid credentials, weak application permissions, or vulnerable extensions.
- ISP outages and local power failures.
- Management connectivity loss during a network change.

These risks are addressed through defense in depth, customer prerequisites, operating procedures, updates, and optional network-management packages—not by claiming the Rust language makes all attacks impossible.

## 17.15 Minimum supported-router requirements

A standard customer router must at least permit stable outbound HTTPS and the approved VPN traffic, support appropriate inbound firewall behavior, and avoid automatically exposing host-management services. The installer should verify IPv6 behavior, DNS reliability, basic segmentation if promised, and the ability to disable or limit UPnP where appropriate.

If the router fails the installation checklist, Infochain can request a supported configuration change, propose an optional managed UniFi deployment (Chapter 16), or decline the installation until the network meets baseline requirements.

## 17.16 Acceptance tests for the MVP

Before labeling the router-independent profile production-ready, demonstrate:

| Test | Required outcome |
|---|---|
| Install on representative ISP routers | Consistent local operation without router-specific hacks |
| Port exposure scan (IPv4/IPv6) | No unauthorized host-management exposure |
| Local app access | Authorized clients can use approved services |
| Host privilege boundary | Guest compromise does not automatically grant host control |
| Inter-VM traffic checks | Unauthorized lateral access blocked |
| VPN disconnection/reconnection | Predictable behavior, logged and recoverable |
| Invalid network policy | Rejected or rolled back without permanent lockout |
| Host reboot | Firewall and VM networks return to approved state |
| Offline operation | Approved local workflows remain available during ISP outage |
| Restore onto standby appliance | Versioned network settings reconstruct safely |

These tests should be automated where feasible and repeated after relevant upgrades. Evidence belongs with the release, so a customer's installation can be audited against the software and configuration actually deployed.

## 17.17 GDPR, NIS2, and marketplace extensions

Host-local processing reduces exposure to third-party infrastructure, but it does not automatically establish GDPR compliance. RustCloud still needs appropriate data-access controls, documentation, retention policies, and processor arrangements for any services operated by Infochain N.V. NIS2 applicability depends on the regulated organization and supplier role; the design should provide evidence for applicable risk management rather than claim blanket compliance.

Marketplace applications must declare network permissions and be tested in isolated environments. An AI-generated feature must never acquire unrestricted firewall or VPN privileges merely because it passes compilation or unit tests. Network-affecting contributions require additional security review and independent acceptance testing.

## 17.18 Decision and relationship to Chapter 16

The **existing-router profile is RustCloud's preferred standard offering**: it avoids mandatory additional hardware, preserves the customer's internet gateway, and secures the appliance using Rust-managed Linux controls.

The **UniFi profile in Chapter 16** is the managed-network alternative for customers who want centrally administered segmentation, gateway policies and telecom-partner network support. Both profiles must satisfy the same RustCloud security requirements and maintain the same application interfaces.

The choice is commercial and operational, not ideological: choose the simplest secure solution appropriate to the customer's existing network.

### References

- [Ubuntu Server: About Netplan](https://ubuntu.com/server/docs/explanation/networking/about-netplan/)
- [Ubuntu Security: nftables](https://documentation.ubuntu.com/security/security-features/network/firewall/nftables/)
- [Ubuntu Server: Introduction to WireGuard VPN](https://ubuntu.com/server/docs/introduction-to-wireguard-vpn/)
- [Cloud Hypervisor: Device Model](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/device_model.md)
- [Cloud Hypervisor: HTTP API](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/api.md)
- [Ubuntu Server: Security Architecture](https://ubuntu.com/server/docs/reference/security-architecture/)

---

*This chapter describes a proposed architecture and deployment policy. It is not a claim that RustCloud has already passed these tests or is certified for government deployment.*
