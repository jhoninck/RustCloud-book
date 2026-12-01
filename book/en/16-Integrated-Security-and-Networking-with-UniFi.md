# Chapter 16 — Integrated Security and Networking with Ubiquiti UniFi

*RustCloud — The Open Business Cloud*

**Copyright © 2026 Infochain N.V. and respective contributors.**  
**License:** [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).  
**Status:** Proposed architecture, subject to hardware and security validation.

## 16.1 Why a managed network option exists

RustCloud is intended to arrive at a customer's premises as a managed business appliance, not as a request to rebuild the company's entire IT network. Nevertheless, some customers need more than a standard internet router: segmented employee and guest networks, managed switches, documented firewall policies, and a repeatable installation that an accredited telecom or installation partner can support.

A **Ubiquiti UniFi gateway** is one possible way to deliver that managed-network option. It is not a requirement for RustCloud, and it does not replace the security controls built into the appliance. The role of this chapter is to describe when a UniFi-based deployment adds value, how the responsibilities are divided, and what we must prove before selling it as a supported configuration.

> **Design rule:** The network gateway protects the network boundary. RustCloud protects its own host, virtual machines, data, and management interfaces. Both are needed in a defense-in-depth design.

## 16.2 Security objectives

The UniFi option must achieve the same baseline outcomes as every RustCloud deployment:

1. Business applications remain reachable by authorized users on approved networks.
2. Neither the Ubuntu management plane nor Cloud Hypervisor's API is directly reachable from the public internet.
3. Customers, guests, administrators, and optional external workloads have appropriately separated trust zones.
4. Remote management is authenticated, encrypted, audited, and revocable.
5. A network configuration mistake cannot silently remove all administrative access.
6. IPv4 **and IPv6** traffic follow equivalent least-privilege policies.
7. Restores and replacement appliances can reconstruct the intended network configuration from version-controlled definitions.
8. The customer understands what traffic is processed locally, what leaves the premises, and who operates each security component.

Security is measured through tests and operational evidence—not by the UniFi logo, by the Rust programming language, or by the presence of a firewall alone.

## 16.3 Logical topology

```text
                  Internet / fixed or dynamic public IP
                                  |
                         ISP modem / ONT
                                  |
                     UniFi gateway and firewall
                       /                 \
          Employee/management VLAN     Guest/other VLANs
                       |
                 RustCloud appliance
                 Ubuntu 26.04 LTS
                  /           \
          Rust network     Cloud Hypervisor
           controller       application VMs
                 |                |
             nftables       isolated virtual networks
                 |
          outbound encrypted tunnel
                 |
       RustCloud remote management / optional backup
```

This is a **logical** picture. Actual VLAN tagging, cabling, switches, and firewall rules depend on the customer's existing equipment. Where the UniFi gateway becomes the main router, its loss can interrupt connectivity; it must not be presented as an automatically redundant device.

## 16.4 What UniFi provides

In a supported deployment, a UniFi gateway can supply:

- Internet routing, NAT where needed, and network-edge firewall policy.
- Virtual networks and VLAN segmentation.
- Zone-based rules restricting traffic among employee, guest, management, and other zones.
- Network visibility, troubleshooting, and gateway-policy management.
- VPN options for selected use cases, subject to the model and installed software version.
- A common configuration model for telecom installation partners.

UniFi documents its VLAN, zone-based firewall, and VPN facilities. These capabilities are **model- and configuration-dependent**; a VLAN name without correct routed and switched controls is not meaningful isolation. In particular, traffic between devices on the *same* VLAN may never traverse the gateway's routed firewall; switch or host controls are still necessary.

## 16.5 What RustCloud still provides

Even with UniFi in front, RustCloud retains its own controls:

| Responsibility | RustCloud implementation boundary |
|---|---|
| Appliance host firewall | Linux Netfilter/nftables, configured by a restricted Rust controller |
| Host networking | Linux Netlink/Netplan and documented interface definitions |
| Application VM isolation | Cloud Hypervisor virtual NICs, TAP/bridges, and host filtering |
| Secure remote operations | Authenticated outbound WireGuard tunnel and authorization policies |
| Identity | Per-administrator credentials, least privilege, and audit records |
| Secrets | Restricted storage, rotation, removal on decommissioning |
| Software supply chain | Pinned releases, signed or verified artifacts, controlled updates |
| Recovery | Versioned network configuration and tested rollback |

**Rust-first** means the management and policy orchestration code can be written in Rust. It does *not* mean the Linux firewall or WireGuard kernel implementation is written in Rust. Reusing the Linux kernel is an intentional engineering decision.

## 16.6 Trust zones, not merely subnets

A practical site might define:

| Zone | Intended role | Typical direction of access |
|---|---|---|
| Employee | Managed desktops and phones | Approved RustCloud application endpoints |
| RustCloud services | Application VM endpoints | Limited access from employee zone |
| Host management | Ubuntu and VM administration | Restricted to authorized operators via secure management path |
| Guest | Visitors and untrusted devices | Internet only, no management or application-network access by default |
| Backup/operations tunnel | Offsite backup and central operations | Only explicitly authorized services |
| Optional external compute | Experimental or approved third-party workloads | Strictly separated; unavailable until independently approved |

The actual subnets and VLAN IDs are site-specific parameters, not universal constants. The security contract should be expressed as *allowed traffic between named roles*, so the same policy intent can be checked across customers and across alternative router manufacturers.

## 16.7 The management-plane boundary

The most sensitive APIs are not the customer-facing file interfaces; they are the interfaces that can change the host, create VMs, alter firewall policy, or retrieve secrets.

The Cloud Hypervisor management API uses a local Unix socket. RustCloud should restrict socket access to its privileged controller, never forward it through the public gateway, and never expose it as an unauthenticated network endpoint. Administrative commands must be authenticated and logged before the restricted controller performs them.

UniFi administration is a *separate* privileged surface. Access to it should require an appropriately secured administrator identity, appropriate multi-factor authentication where supported, careful management of remote administration, and a documented procedure for recovering a locked-out gateway.

## 16.8 Remote access and VPN ownership

A UniFi VPN and a RustCloud outbound tunnel serve different purposes:

- **UniFi-managed VPN:** potentially useful for a customer's employees or technicians to access its private network, if explicitly approved by the customer.
- **RustCloud outbound tunnel:** used by Infochain N.V.'s fleet operations and optional remote services, and configured so the customer does not need inbound port forwarding to the appliance.

RustCloud should avoid using a general-purpose employee VPN as a substitute for service-level authentication. Reaching a private IP address does not itself authorize access to customer data.

A public fixed IP is convenient in some installations but is **not a prerequisite** for RustCloud when the necessary outbound connection can be established through NAT. Neither gateway option guarantees connectivity during ISP failure; multi-WAN or cellular backup is a separate, optional design.

## 16.9 Configuration as code—and the limits of automation

RustCloud should record the intended network state in a versioned, reviewable manifest. A simplified, illustrative example:

```toml
[site]
profile = "managed-unifi"
customer_id = "example-customer"

[network]
application_zone = "rustcloud-services"
management_zone = "rustcloud-management"
remote_operations = "outbound-wireguard"

[policy]
inbound_internet_to_host = "deny"
guest_to_management = "deny"
management_access = "authorized-operators-only"
```

This is **not** a UniFi configuration file or an executable firewall policy. It is a desired-state contract. Adapters would translate approved policies into a given gateway's supported configuration method and into the RustCloud host's firewall rules. A gateway adapter must never assume undocumented or unstable APIs remain compatible across firmware releases.

Before applying changes, the controller should validate the manifest, generate a policy diff, preserve a recovery configuration, and test that a secure administrative path will survive. Risky changes need a maintenance window, explicit approval, and time-bounded automatic rollback if connectivity checks fail.

## 16.10 Telecom channel-partner deployment

The UniFi profile may suit a partner who already installs managed networks. But responsibilities should be contractually distinct:

- **Telecom/network partner:** ISP handoff, gateway, switches, VLAN assignments, local cabling, gateway support, and agreed network diagnostics.
- **Infochain N.V.:** appliance ownership, RustCloud software, host security, VM configuration, application support, and optional backup.
- **Customer:** authorized administrators, local access policy, employee/device management, and approval of relevant data flows.

A network partner should not automatically receive privileged access to RustCloud application data or VM disks merely because it supports the gateway.

## 16.11 Risks and disadvantages

A managed UniFi installation adds real benefits, but also has costs:

1. Additional hardware, power, cabling, spares, and support obligations.
2. Dependency on gateway availability, firmware updates, vendor product lifecycle, and model-specific capabilities.
3. Possible complexity where a customer already has a managed firewall and cannot replace it.
4. Two policy planes—gateway and host—which can drift apart unless tested.
5. Risk of an unsafe remote change disconnecting the site.
6. Centralized network administration introduces its own credential and supply-chain risks.

UniFi is therefore an **optional managed-network offering**, not proof that the rest of the RustCloud design is insecure without it.

## 16.12 Acceptance tests

A UniFi-based installation should not be approved solely because application traffic works. Required verification includes:

- Confirm authorized employees reach the intended applications.
- Confirm guest clients cannot reach RustCloud management or restricted business services.
- Attempt prohibited access between all relevant network zones, including IPv6.
- Verify no public route or port forwarding exposes SSH, the Rust controller, or the Cloud Hypervisor socket.
- Verify an outbound operations tunnel can be revoked and re-established securely.
- Confirm a VM compromise does not automatically grant host management privileges.
- Simulate router reboot, disconnected WAN, invalid firewall policy, and failed configuration rollback.
- Verify independent access logs, documented configuration versions, and a tested restore procedure.
- Test remote backup behavior only when the backup add-on is enabled.

Pass/fail outcomes and hardware/firmware versions must be recorded for reproducibility.

## 16.13 GDPR, NIS2, and accountability

A managed network is one technical control among many. GDPR suitability still requires a lawful processing model, restricted access, encryption policies, retention and deletion practices, breach handling, and appropriate processor arrangements. NIS2 requirements depend on the legal classification of Infochain N.V., its customers, and the services concerned; installing UniFi does not confer NIS2 compliance.

The relevant RustCloud promise is **auditable security controls and explicit responsibility boundaries**, not automatic certification.

## 16.14 Decision and next step

Choose the **UniFi profile** when the customer wants a managed network redesign, has appropriate hardware, or contracts a telecom channel partner to operate its gateway and VLANs. Choose the **router-independent profile** in the next chapter when retaining the existing router is cheaper and sufficient.

The decision should follow requirements and testing, not brand preference. Both profiles expose the *same RustCloud application and management interfaces* and should be validated against the *same baseline security tests*.

### References

- [Ubiquiti: Implementing Network and Client Isolation](https://help.ui.com/hc/en-us/articles/18965560820247-Implementing-Network-and-Client-Isolation-in-UniFi)
- [Ubiquiti: Creating Virtual Networks (VLANs)](https://help.ui.com/hc/en-us/articles/9761080275607-Creating-Virtual-Networks-VLANs)
- [Ubiquiti: Zone-Based Firewalls in UniFi](https://help.ui.com/hc/en-us/articles/115003173168-Zone-Based-Firewalls-in-UniFi)
- [Ubiquiti: UniFi Gateway VPN Introduction](https://help.ui.com/hc/en-us/articles/7951513517079-UniFi-Gateway-Introduction-to-VPNs)
- [Ubuntu: nftables](https://documentation.ubuntu.com/security/security-features/network/firewall/nftables/)
- [Cloud Hypervisor: Device Model](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/main/docs/device_model.md)

---

*This chapter describes a proposed product architecture. Hardware support, vendor integrations and legal obligations must be verified before commercial deployment.*
