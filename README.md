![Awesome Enterprise IP Address Management](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-IP-Address-Management/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-IP-Address-Management?style=flat-square&logo=github" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-IP-Address-Management/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <img src="https://img.shields.io/badge/Focus-IPAM%20%7C%20BYOIP%20%7C%20BGP%20%7C%20DDI-0ea5e9?style=flat-square" alt="Focus"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome Enterprise IP Address Management (IPAM, BYOIP, BGP & DDI)

**Curated List of Enterprise IPAM SaaS Platforms & Open-Source GitHub Projects**  
*Focused on IP Address Management (IPAM), Bring Your Own IP (BYOIP), BGP Anycast Routing, RPKI ROA Validation, Data Center Infrastructure Management (DCIM), DHCP/DNS DDI Appliances & Kubernetes CNI IPAM.*  

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise IP Address Management (IPAM)**, **DNS-DHCP-IPAM (DDI)**, **BGP Anycast**, and **RPKI route origin validation**. Whether you are a network architect, NOC/SRE engineer, ASN operator, or platform engineer managing IPv4/IPv6 prefix allocations, VLAN/VRF segmentation, or Kubernetes LoadBalancer IPAM, this guide provides a structured comparison of the leading tools.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)

---

## 📊 Sector Overview & Market Dynamics

The global **Enterprise IP Address Management (IPAM)** tools market is valued at approximately **$2.5B–$2.8B** (with the broader **DDI — DNS, DHCP, and IPAM** suite market scaling past **$1B+** at an 18%–22% CAGR), driven by IPv4 exhaustion, IPv6 dual-stack mandates, and multi-cloud network automation. The sector is **moderately fragmented** across mid-market and DevOps/open-source tooling (e.g., NetBox, phpIPAM), while remaining **concentrated** at the enterprise core among major hyperscalers and Tier-1 DDI vendors.

---

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS BYOIP & Amazon VPC IPAM](https://amazon.com)** | Cloud IP address planning, hierarchical CIDR allocation, and Bring Your Own IP service enabling organizations to advertise owned IPv4/IPv6 ranges across AWS Elastic IPs and Global Accelerator. | $0 for BYOIP management; Advanced IPAM tier is $0.00027 per active IP/hour. | Always-free IPAM Free Tier: single AWS account & region, includes BYOIP (IPv4/IPv6) management and Public IP Insights. | ~$638B+ annual revenue / ~$2T+ market cap (Amazon) |
| **[Google Cloud BYOIP](https://google.com)** | Enterprise cloud IP management service enabling customers to provision, validate via ROA, and announce their own public IPv4/IPv6 prefixes across Google's global network. | $0 management/idle fee for BYOIP addresses; standard Compute/egress rates apply for attached resources. | No dedicated BYOIP free tier; new customers get $300 free trial credit (90 days) applicable to underlying VM/egress costs. | ~$350B+ annual revenue / ~$2T+ market cap (Alphabet) |
| **[Microsoft Azure Custom IP Prefix (BYOIP)](https://microsoft.com)** | Cloud IP allocation service allowing enterprises to commission and advertise contiguous customer-owned IPv4 and IPv6 prefixes across Azure regions and public load balancers. | $0 to provision/hold Custom IP Prefix or derived IPs; standard regional internet egress rates apply. | No BYOIP-specific free tier; Azure Free Account includes $200 credit for 30 days for underlying compute/network resources. | ~$245B+ annual revenue / ~$3T+ market cap (Microsoft) |
| **[Cloudflare BYOIP (Bring Your Own IP)](https://cloudflare.com)** | Global Anycast IP address onboarding and BGP advertisement service allowing enterprises to announce their own RPKI-signed IPv4 and IPv6 prefixes across Cloudflare's 300+ edge locations. | Enterprise plan required (custom contract, typically starting in the thousands of $/month); BYOIP is a paid add-on. | No free tier or self-serve trial for BYOIP (Free/Pro/Business plans exclude BYOIP); Enterprise PoC available via sales. | ~$2.96B annual revenue / ~$134B–$143B market cap |
| **[Equinix Metal (BGP & Elastic IPAM)](https://equinix.com)** | Bare-metal cloud infrastructure platform offering native BGP peering, BYOIP prefix announcements, global Anycast Elastic IPs, and automated VLAN/subnet provisioning. | Service discontinued (platform wound down; no active pricing). | No active free tier or trial (platform discontinued). | ~$10B+ annual revenue / ~$97B market cap (Equinix) |
| **[Akamai Bring Your Own IP (BYOIP)](https://akamai.com)** | Carrier-distributed edge network service supporting custom customer IP prefix announcements, BGP routing control, and DDoS scrubbing across Akamai's global edge. | Enterprise contract required (e.g., Akamai Prolexic / IP Accelerator; custom volume-based pricing). | No self-serve free tier for BYOIP; custom enterprise PoC/guided demo via sales (Akamai Cloud offers $100/60-day new-user credit for standard compute). | ~$4.39B annual revenue (Akamai Technologies) |
| **[Akamai Linode (BGP & IPv4/IPv6 Range Management)](https://linode.com)** | Cloud infrastructure platform supporting BGP Anycast failover, IPv6 `/56` and `/64` prefix routing, and automated private VLAN IP management. | $2.00/mo per additional/reserved IPv4 address (assigned or unassigned); $0 for IPv6. | No permanent free tier for Reserved IPv4; new accounts get $100 credit for 60 days (IPv6 is always free). | ~$4.39B annual revenue (Akamai Technologies) |
| **[DigitalOcean (Reserved IPs & VPC IPAM)](https://digitalocean.com)** | Developer-centric cloud networking suite providing instant reassignable Reserved IPs, automated RFC 1918 VPC subnet allocation, and cloud firewalls. | $0/mo for assigned Reserved IPs, IPv6, BYOIP, and VPCs; $5.00/mo ($0.01/hr) per unassigned Reserved IPv4; VPC NAT Gateway $40/mo. | Always-free VPCs, intra-datacenter traffic, and assigned Reserved IPs/BYOIP; new users get $200 credit for 60 days. | ~$1.17B annual revenue / ~$9.9B market cap |
| **[Vultr (BGP & Reserved IP Management)](https://vultr.com)** | Cloud compute platform enabling ASN holders to establish BGP sessions, announce custom IPv4/IPv6 prefixes (BYOIP), and manage floating reserved IPs globally. | $0/mo to enable BGP routing; Reserved IPs cost $3.00/mo ($0.004/hr) plus underlying compute instance costs. | No permanent free tier; new accounts may receive limited-time promotional trial credits (e.g., $100–$300 for 30 days). | ~$3.5B valuation (privately held) |
| **[Fastly Bring Your Own IP (BYOIP)](https://fastly.com)** | Edge cloud IP management capability enabling enterprises to route and announce dedicated customer-owned IP prefixes across Fastly's global Anycast CDN and security edge. | Enterprise contract + mandatory Enterprise Support package required (custom enterprise pricing). | No free tier for BYOIP/SPP; general developer free tier includes 100 GB CDN bandwidth, 1M CDN requests, and 10M Compute requests/month (shared IPs only). | ~$739M annual revenue (NYSE: FSLY) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending):

- **[Cilium LB-IPAM & BGP Control Plane (`cilium/cilium`)](https://github.com/cilium/cilium)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  CNCF graduated eBPF networking platform featuring native LoadBalancer IPAM (`CiliumLoadBalancerIPPool`) and BGP Control Plane to advertise Kubernetes pod/service CIDRs directly to top-of-rack routers.

- **[NetBox (`netbox-community/netbox`)](https://github.com/netbox-community/netbox)** [![GitHub_Stars](https://img.shields.io/github/stars/netbox-community/netbox?style=social&color=white)](https://github.com/netbox-community/netbox/stargazers)  
  Flagship open-source IP Address Management (IPAM) and Data Center Infrastructure Management (DCIM) source of truth tracking IPv4/IPv6 prefixes, VRFs, VLANs, ASNs, racks, and cables with REST/GraphQL APIs.

- **[CoreDNS (`coredns/coredns`)](https://github.com/coredns/coredns)** [![GitHub_Stars](https://img.shields.io/github/stars/coredns/coredns?style=social&color=white)](https://github.com/coredns/coredns/stargazers)  
  CNCF graduated, extensible DNS server written in Go, widely used as the default service discovery and DNS engine in Kubernetes and cloud-native DDI stacks.

- **[Technitium DNS Server (`TechnitiumSoftware/DnsServer`)](https://github.com/TechnitiumSoftware/DnsServer)** [![GitHub_Stars](https://img.shields.io/github/stars/TechnitiumSoftware/DnsServer?style=social&color=white)](https://github.com/TechnitiumSoftware/DnsServer/stargazers)  
  Full-featured open-source authoritative/recursive DNS and built-in DHCP server offering an intuitive web console for unified DDI (DNS-DHCP-IPAM) administration.

- **[MetalLB (`metallb/metallb`)](https://github.com/metallb/metallb)** [![GitHub_Stars](https://img.shields.io/github/stars/metallb/metallb?style=social&color=white)](https://github.com/metallb/metallb/stargazers)  
  CNCF open-source load-balancer implementation for bare-metal Kubernetes clusters assigning external IPAM pools and announcing service IPs via BGP or Layer 2 ARP/NDP.

- **[Project Calico (`projectcalico/calico`)](https://github.com/projectcalico/calico)** [![GitHub_Stars](https://img.shields.io/github/stars/projectcalico/calico?style=social&color=white)](https://github.com/projectcalico/calico/stargazers)  
  High-performance open-source Kubernetes networking and network security solution featuring native BGP peering, IPAM block management, and eBPF/iptables dataplanes.

- **[PowerDNS Authoritative Server (`PowerDNS/pdns`)](https://github.com/PowerDNS/pdns)** [![GitHub_Stars](https://img.shields.io/github/stars/PowerDNS/pdns?style=social&color=white)](https://github.com/PowerDNS/pdns/stargazers)  
  Leading open-source authoritative DNS server with REST APIs and SQL backends frequently paired with NetBox or phpIPAM to automate forward (`A`/`AAAA`) and reverse (`PTR`) DNS zones.

- **[FRRouting (`FRRouting/frr`)](https://github.com/FRRouting/frr)** [![GitHub_Stars](https://img.shields.io/github/stars/FRRouting/frr?style=social&color=white)](https://github.com/FRRouting/frr/stargazers)  
  Industry-standard open-source IP routing protocol suite implementing BGP-4/MP-BGP, OSPF, IS-IS, BFD, and RPKI RTR—the core engine for self-hosted BYOIP Anycast announcements.

- **[GoBGP (`osrg/gobgp`)](https://github.com/osrg/gobgp)** [![GitHub_Stars](https://img.shields.io/github/stars/osrg/gobgp?style=social&color=white)](https://github.com/osrg/gobgp/stargazers)  
  Modern, cloud-native open-source BGP implementation written in Go featuring gRPC APIs, RPKI validation, FlowSpec DDoS mitigation, and seamless Kubernetes/container networking integration.

- **[Foreman (`theforeman/foreman`)](https://github.com/theforeman/foreman)** [![GitHub_Stars](https://img.shields.io/github/stars/theforeman/foreman?style=social&color=white)](https://github.com/theforeman/foreman/stargazers)  
  Complete open-source lifecycle management tool for physical and virtual servers integrating automated IP address allocation, DHCP/DNS orchestration, and configuration management.

- **[phpIPAM (`phpipam/phpipam`)](https://github.com/phpipam/phpipam)** [![GitHub_Stars](https://img.shields.io/github/stars/phpipam/phpipam?style=social&color=white)](https://github.com/phpipam/phpipam/stargazers)  
  Popular, mature open-source web IP address management application built on PHP/MySQL featuring visual subnet calculators, VRF/VLAN support, automated ping/ARP discovery scans, and PowerDNS integration.

- **[Kube-OVN (`kubeovn/kube-ovn`)](https://github.com/kubeovn/kube-ovn)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeovn/kube-ovn?style=social&color=white)](https://github.com/kubeovn/kube-ovn/stargazers)  
  Enterprise-grade CNCF open-source Kubernetes SDN networking system bringing subnet-level IPAM, static pod IPs, VPC isolation, and Underlay/Overlay hybrid routing to containers.

- **[Nautobot (`nautobot/nautobot`)](https://github.com/nautobot/nautobot)** [![GitHub_Stars](https://img.shields.io/github/stars/nautobot/nautobot?style=social&color=white)](https://github.com/nautobot/nautobot/stargazers)  
  Extensible open-source Network Source of Truth and Network Automation platform forked from NetBox featuring Git-backed config contexts, GraphQL, custom jobs, and dynamic IPAM plugins.

- **[ISC Kea (`isc-projects/kea`)](https://github.com/isc-projects/kea)** [![GitHub_Stars](https://img.shields.io/github/stars/isc-projects/kea?style=social&color=white)](https://github.com/isc-projects/kea/stargazers)  
  Modern, high-performance open-source DHCPv4/DHCPv6 server engineered by Internet Systems Consortium with REST APIs, PostgreSQL/MySQL lease backends, and HA failover.

- **[Routinator (`NLnetLabs/routinator`)](https://github.com/NLnetLabs/routinator)** [![GitHub_Stars](https://img.shields.io/github/stars/NLnetLabs/routinator?style=social&color=white)](https://github.com/NLnetLabs/routinator/stargazers)  
  Fast, memory-safe open-source RPKI Relying Party software written in Rust that validates Route Origin Authorizations (ROAs) and feeds verified prefix origins to FRR, BIRD, and Cisco/Juniper routers.

- **[NIPAP (`SpriteLink/NIPAP`)](https://github.com/SpriteLink/NIPAP)** [![GitHub_Stars](https://img.shields.io/github/stars/SpriteLink/NIPAP?style=social&color=white)](https://github.com/SpriteLink/NIPAP/stargazers)  
  Sleek, high-scale open-source IPAM built by network engineers with a PostgreSQL backend, XML-RPC API, CLI client, and web UI designed to handle hundreds of thousands of prefixes effortlessly.

- **[Peering Manager (`peering-manager/peering-manager`)](https://github.com/peering-manager/peering-manager)** [![GitHub_Stars](https://img.shields.io/github/stars/peering-manager/peering-manager?style=social&color=white)](https://github.com/peering-manager/peering-manager/stargazers)  
  Open-source BGP session and Internet Exchange (IXP) orchestration tool complementing NetBox to automate BGP peering configurations, prefix-lists, and IRR/RPKI filters.

- **[MAAS (`canonical/maas`)](https://github.com/canonical/maas)** [![GitHub_Stars](https://img.shields.io/github/stars/canonical/maas?style=social&color=white)](https://github.com/canonical/maas/stargazers)  
  Open-source bare-metal data center provisioning platform by Canonical featuring integrated IPAM, PXE boot, automated DHCP/DNS management, and VLAN/fabric subnet tracking.

- **[Whereabouts (`k8snetworkplumbingwg/whereabouts`)](https://github.com/k8snetworkplumbingwg/whereabouts)** [![GitHub_Stars](https://img.shields.io/github/stars/k8snetworkplumbingwg/whereabouts?style=social&color=white)](https://github.com/k8snetworkplumbingwg/whereabouts/stargazers)  
  Cluster-wide IP Address Management (IPAM) CNI plugin for Kubernetes that assigns IPv4/IPv6 addresses across nodes without requiring a DHCP server.

- **[NetBox DNS (`peteeckel/netbox-plugin-dns`)](https://github.com/peteeckel/netbox-plugin-dns)** [![GitHub_Stars](https://img.shields.io/github/stars/peteeckel/netbox-plugin-dns?style=social&color=white)](https://github.com/peteeckel/netbox-plugin-dns/stargazers)  
  Popular open-source NetBox plugin unifying IPAM prefix management with authoritative DNS zones and reverse `PTR` record automation.

- **[Krill (`NLnetLabs/krill`)](https://github.com/NLnetLabs/krill)** [![GitHub_Stars](https://img.shields.io/github/stars/NLnetLabs/krill?style=social&color=white)](https://github.com/NLnetLabs/krill/stargazers)  
  Open-source RPKI Certificate Authority and publication server enabling enterprises and LIRs to self-host cryptographic ROA signing for their BYOIP prefixes.

- **[BIRD Internet Routing Daemon (`CZ-NIC/bird`)](https://github.com/CZ-NIC/bird)** [![GitHub_Stars](https://img.shields.io/github/stars/CZ-NIC/bird?style=social&color=white)](https://github.com/CZ-NIC/bird/stargazers)  
  Ultra-fast, programmable open-source BGP routing daemon developed by CZ.NIC trusted by Internet Exchange Points (IXPs) and CDN operators worldwide for BGP Anycast and route filtering.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update an entry in the appropriate section (keeping descriptions factual and links official).
3. Submit a Pull Request!

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-IP-Address-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-IP-Address-Management&type=date&legend=top-left)

---

## ☕ Support

Thank you for visiting **Awesome Enterprise IP Address Management**! If you found this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing updates
- 📢 **Sharing** it with your network and SRE/NOC teams
- ☕ **[Buying me a coffee via GitHub Sponsors](https://github.com/sponsors/ihhandutta2007)**
