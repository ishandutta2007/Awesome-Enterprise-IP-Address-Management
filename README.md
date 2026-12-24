# Awesome-Enterprise-IP-Address-Management

## Top Enterprise IP Address Management Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on IP Address Management (IPAM), Bring Your Own IP (BYOIP) & BGP Anycast Routing, RPKI ROA Validation, Data Center Infrastructure Management (DCIM), DHCP/DNS DDI Appliances & Kubernetes IPAM*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise IP Address Management (IPAM)**. These platforms, BGP routing daemons, and DDI (DNS-DHCP-IPAM) engines manage enterprise IPv4/IPv6 prefix allocations, Bring Your Own IP (BYOIP) BGP Anycast advertisements, RPKI cryptographic route origin validation, VLAN/VRF segmentation, automated DHCP leases, and cloud-native Kubernetes CNI IP allocation.



**Examples** include Cloudflare BYOIP (Bring Your Own IP), AWS BYOIP, Google Cloud BYOIP, Azure Custom IP Prefix, Fastly BYOIP, Akamai BYOIP, Equinix Metal BGP & IPAM, Vultr BGP/IPAM, DigitalOcean Reserved IPs, and Akamai Linode IPv4/IPv6 BGP (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship IPAM & DCIM sources of truth (NetBox, Nautobot, phpIPAM, Nipap, GestióIP), BGP Anycast & RPKI routing engines (FRRouting, BIRD, GoBGP, Routinator), DDI DHCP/DNS servers (ISC Kea, Technitium DNS, CoreDNS), and Kubernetes BGP/IPAM controllers (MetalLB, Cilium LB-IPAM) — ideal for network architects, NOC/SRE teams, ASN operators, and infrastructure engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limits |
| :--- | :--- | :--- | :--- |
| **[Cloudflare BYOIP (Bring Your Own IP)](https://cloudflare.com)** | Global Anycast IP address onboarding and BGP advertisement service allowing enterprises to announce their own RPKI-signed IPv4 and IPv6 prefixes across Cloudflare's 300+ edge locations. | Enterprise plan required (custom contract, typically starting in the thousands of $/month); BYOIP is a paid add-on. | No free tier or self-serve trial for BYOIP (Free/Pro/Business plans exclude BYOIP); Enterprise PoC available via sales. |
| **[AWS BYOIP & Amazon VPC IP Address Manager (IPAM)](https://amazon.com)** | Cloud IP address planning, hierarchical CIDR allocation, and Bring Your Own IP service enabling organizations to advertise owned IPv4/IPv6 ranges across AWS Elastic IPs and Global Accelerator. | $0 for BYOIP management; Advanced IPAM tier is $0.00027 per active IP/hour. | Always-free IPAM Free Tier: single AWS account & region, includes BYOIP (IPv4/IPv6) management and Public IP Insights. |
| **[Google Cloud BYOIP](https://google.com)** | Enterprise cloud IP management service enabling customers to provision, validate via ROA, and announce their own public IPv4/IPv6 prefixes across Google's global network. | $0 management/idle fee for BYOIP addresses; standard Compute/egress rates apply for attached resources. | No dedicated BYOIP free tier; new customers get $300 free trial credit (90 days) applicable to underlying VM/egress costs. |
| **[Microsoft Azure Custom IP Prefix (BYOIP)](https://microsoft.com)** | Cloud IP allocation service allowing enterprises to commission and advertise contiguous customer-owned IPv4 and IPv6 prefixes across Azure regions and public load balancers. | $0 to provision/hold Custom IP Prefix or derived IPs; standard regional internet egress rates apply. | No BYOIP-specific free tier; Azure Free Account includes $200 credit for 30 days for underlying compute/network resources. |
| **[Fastly Bring Your Own IP (BYOIP)](https://fastly.com)** | Edge cloud IP management capability enabling enterprises to route and announce dedicated customer-owned IP prefixes across Fastly's global Anycast CDN and security edge. | Enterprise contract + mandatory Enterprise Support package required (custom enterprise pricing). | No free tier for BYOIP/SPP; general developer free tier includes 100 GB CDN bandwidth, 1M CDN requests, and 10M Compute requests/month (shared IPs only). |
| **[Akamai Bring Your Own IP (BYOIP)](https://akamai.com)** | Carrier-distributed edge network service supporting custom customer IP prefix announcements, BGP routing control, and DDoS scrubbing across Akamai's global edge. | Enterprise contract required (e.g., Akamai Prolexic / IP Accelerator; custom volume-based pricing). | No self-serve free tier for BYOIP; custom enterprise PoC/guided demo via sales (Akamai Cloud offers $100/60-day new-user credit for standard compute). |
| **[Equinix Metal (BGP & Elastic IPAM)](https://equinix.com)** | Bare-metal cloud infrastructure platform offering native BGP peering, BYOIP prefix announcements, global Anycast Elastic IPs, and automated VLAN/subnet provisioning. | Service discontinued (platform wound down; no active pricing). | No active free tier or trial (platform discontinued). |
| **[Vultr (BGP & Reserved IP Management)](https://vultr.com)** | Cloud compute platform enabling ASN holders to establish BGP sessions, announce custom IPv4/IPv6 prefixes (BYOIP), and manage floating reserved IPs globally. | $0/mo to enable BGP routing; Reserved IPs cost $3.00/mo ($0.004/hr) plus underlying compute instance costs. | No permanent free tier; new accounts may receive limited-time promotional trial credits (e.g., $100–$300 for 30 days). |
| **[DigitalOcean (Reserved IPs & VPC IPAM)](https://digitalocean.com)** | Developer-centric cloud networking suite providing instant reassignable Reserved IPs, automated RFC 1918 VPC subnet allocation, and cloud firewalls. | $0/mo for assigned Reserved IPs, IPv6, BYOIP, and VPCs; $5.00/mo ($0.01/hr) per unassigned Reserved IPv4; VPC NAT Gateway $40/mo. | Always-free VPCs, intra-datacenter traffic, and assigned Reserved IPs/BYOIP; new users get $200 credit for 60 days. |
| **[Akamai Linode (BGP & IPv4/IPv6 Range Management)](https://linode.com)** | Cloud infrastructure platform supporting BGP Anycast failover, IPv6 `/56` and `/64` prefix routing, and automated private VLAN IP management. | $2.00/mo per additional/reserved IPv4 address (assigned or unassigned); $0 for IPv6. | No permanent free tier for Reserved IPv4; new accounts get $100 credit for 60 days (IPv6 is always free). |



## Open-Source GitHub Projects



- **[NetBox (`netbox-community/netbox`)](https://github.com)**  

  Flagship open-source IP Address Management (IPAM) and Data Center Infrastructure Management (DCIM) source of truth tracking IPv4/IPv6 prefixes, VRFs, VLANs, ASNs, racks, and cables with REST/GraphQL APIs.



- **[Nautobot (`nautobot/nautobot`)](https://github.com)**  

  Extensible open-source Network Source of Truth and Network Automation platform forked from NetBox featuring Git-backed config contexts, GraphQL, custom jobs, and dynamic IPAM plugins.



- **[phpIPAM (`phpipam/phpipam`)](https://github.com)**  

  Popular, mature open-source web IP address management application built on PHP/MySQL featuring visual subnet calculators, VRF/VLAN support, automated ping/ARP discovery scans, and PowerDNS integration.



- **[GestióIP (`gestioip/gestioip`)](https://github.com)**  

  Automated, web-based open-source IPv4/IPv6 IPAM software featuring SNMP/DNS network discovery, VLAN management, and automated subnet utilization auditing.



- **[NIPAP (`SpriteLink/NIPAP`)](https://github.com)**  

  Sleek, high-scale open-source IPAM built by network engineers with a PostgreSQL backend, XML-RPC API, CLI client, and web UI designed to handle hundreds of thousands of prefixes effortlessly.



- **[FRRouting (`FRRouting/frr`)](https://github.com)**  

  Industry-standard open-source IP routing protocol suite implementing BGP-4/MP-BGP, OSPF, IS-IS, BFD, and RPKI RTR—the core engine for self-hosted BYOIP Anycast announcements.



- **[BIRD Internet Routing Daemon (`CZ-NIC/bird`)](https://nic.cz)**  

  Ultra-fast, programmable open-source BGP routing daemon developed by CZ.NIC trusted by Internet Exchange Points (IXPs) and CDN operators worldwide for BGP Anycast and route filtering.



- **[GoBGP (`osrg/gobgp`)](https://github.com)**  

  Modern, cloud-native open-source BGP implementation written in Go featuring gRPC APIs, RPKI validation, FlowSpec DDoS mitigation, and seamless Kubernetes/container networking integration.



- **[Routinator (`NLnetLabs/routinator`)](https://github.com)**  

  Fast, memory-safe open-source RPKI Relying Party software written in Rust that validates Route Origin Authorizations (ROAs) and feeds verified prefix origins to FRR, BIRD, and Cisco/Juniper routers.



- **[Krill (`NLnetLabs/krill`)](https://github.com)**  

  Open-source RPKI Certificate Authority and publication server enabling enterprises and LIRs to self-host cryptographic ROA signing for their BYOIP prefixes.



- **[ISC Kea (`isc-projects/kea`)](https://isc.org)**  

  Modern, high-performance open-source DHCPv4/DHCPv6 server engineered by Internet Systems Consortium with REST APIs, PostgreSQL/MySQL lease backends, and HA failover.



- **[Technitium DNS Server (`TechnitiumSoftware/DnsServer`)](https://github.com)**  

  Full-featured open-source authoritative/recursive DNS and built-in DHCP server offering an intuitive web console for unified DDI (DNS-DHCP-IPAM) administration.



- **[MetalLB (`metallb/metallb`)](https://github.com)**  

  CNCF open-source load-balancer implementation for bare-metal Kubernetes clusters assigning external IPAM pools and announcing service IPs via BGP or Layer 2 ARP/NDP.



- **[Cilium LB-IPAM & BGP Control Plane (`cilium/cilium`)](https://github.com)**  

  CNCF graduated eBPF networking platform featuring native LoadBalancer IPAM (`CiliumLoadBalancerIPPool`) and BGP Control Plane to advertise Kubernetes pod/service CIDRs directly to top-of-rack routers.



- **[Kube-OVN (`kubeovn/kube-ovn`)](https://github.com)**  

  Enterprise-grade CNCF open-source Kubernetes SDN networking system bringing subnet-level IPAM, static pod IPs, VPC isolation, and Underlay/Overlay hybrid routing to containers.



- **[MAAS (Metal As A Service - Canonical `canonical/maas`)](https://github.com)**  

  Open-source bare-metal data center provisioning platform featuring integrated IPAM, PXE boot, automated DHCP/DNS management, and VLAN/fabric subnet tracking.



- **[Foreman (`theforeman/foreman`)](https://github.com)**  

  Complete open-source lifecycle management tool for physical and virtual servers integrating automated IP address allocation, DHCP/DNS orchestration, and configuration management.



- **[PowerDNS Authoritative Server (`PowerDNS/pdns`)](https://github.com)**  

  Leading open-source authoritative DNS server with REST APIs and SQL backends frequently paired with NetBox or phpIPAM to automate forward (`A`/`AAAA`) and reverse (`PTR`) DNS zones.



- **[Peering Manager (`peering-manager/peering-manager`)](https://github.com)**  

  Open-source BGP session and Internet Exchange (IXP) orchestration tool complementing NetBox to automate BGP peering configurations, prefix-lists, and IRR/RPKI filters.



- **[NetBox DNS (`peteeckel/netbox-plugin-dns`) & NetBox BGP](https://github.com)**  

  Popular open-source NetBox plugins unifying IPAM prefix management with authoritative DNS zones, reverse `PTR` record automation, and BGP session tracking.



### Additional Strong Open-Source Options
