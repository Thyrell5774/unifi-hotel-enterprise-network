# UniFi Hotel Enterprise Network + VoIP

![UniFi](https://img.shields.io/badge/UniFi-Enterprise_WiFi-0066CC?style=flat-square)

![Grandstream](https://img.shields.io/badge/Grandstream-UCM6304-FF6B00?style=flat-square)

![Structured Cabling](https://img.shields.io/badge/Structured-Cabling-4CAF50?style=flat-square)

![UDM SE](https://img.shields.io/badge/UDM-SE_Gateway-9C27B0?style=flat-square)

**Role:** Network & VoIP Engineer  
**Scale:** 2 blocks · 3 floors · 5 conference rooms · 6 offices · 22 APs  
**Hardware:** UniFi UDM-SE · U6 Enterprise · U6 Pro · U6 Mesh · UCM6304  
**Status:** Completed — live  

---

## Project Overview

Designed, cabled, and deployed a full enterprise Wi-Fi and VoIP 
infrastructure for a hotel spanning two blocks and three floors. 
The project covered complete structured cabling from scratch, 
22 access point installations across all corridors, conference 
rooms and offices, a segmented multi-SSID network with dedicated 
VLANs for guests, staff, VoIP, and management — all managed 
through a UniFi Dream Machine SE.

VoIP was deployed on a Grandstream UCM6304 serving all offices 
and conference rooms with WiFi phones and cordless handsets. 
Every cable in the building was run personally — from trunking 
and conduit through to patch panels and rack termination.

---

## Infrastructure Summary

| Component | Detail |
|---|---|
| Gateway | UniFi Dream Machine SE (UDM-SE) |
| Switching | 2x UniFi USW Pro 24 PoE |
| Access Points | 22 total (see breakdown below) |
| Building Layout | 2 blocks · 3 floors · dual corridors per floor |
| Conference Rooms | 5 |
| Offices | 6 |
| SSIDs | 4 — Guest · Staff · VoIP · Management |
| VoIP PBX | Grandstream UCM6304 |
| VoIP Phones | Grandstream WP810 WiFi phones · Grandstream cordless |
| Structured Cabling | Full installation — all cables run personally |
| CCTV | Not in scope |

---

## Access Point Deployment

| Model | Qty | Placement |
|---|---|---|
| UniFi U6 Enterprise | 6 | Conference rooms and main office areas |
| UniFi U6 Pro | 10 | Guest corridors across both blocks and floors |
| UniFi U6 Mesh | 4 | Hard-to-cable areas and pathway coverage |
| UniFi AC Mesh Pro | 1 | Outdoor / inter-block coverage |
| UniFi U7 Lite | 1 | Specialised coverage area |
| **Total** | **22** | Full building coverage |

---

## Network Architecture

### Gateway & Switching
- **UniFi Dream Machine SE** handles routing, firewall, IDS/IPS, 
  and UniFi Network application — single management interface for 
  the entire site
- **2x USW Pro 24 PoE** distribute PoE to all 22 access points 
  and VoIP phones across both blocks
- All switching and AP uplinks terminate back to a central rack

### SSID & VLAN Segmentation
- **Guest SSID** — internet access only, isolated from all 
  internal resources and other guests
- **Staff SSID** — access to internal resources and management 
  systems, separate from guests
- **VoIP SSID** — dedicated to Grandstream WiFi phones and 
  cordless handsets, DSCP marked for call quality
- **Management SSID** — restricted access for IT administration 
  of network devices only

### VoIP Network
- Grandstream **UCM6304** deployed on-site as the hotel PBX
- **Grandstream WP810 WiFi phones** connect via the dedicated 
  VoIP SSID — no cabling required for phone deployment
- **Grandstream cordless handsets** deployed in conference rooms 
  and reception areas
- Extensions configured per office and conference room with 
  custom IVR and ring groups for reception routing

---

## Structured Cabling

All cabling was designed and installed personally:

- **Cable runs** from central rack to every AP location across 
  both blocks and all three floors
- **Conduit and trunking** installed throughout corridors and 
  pathways to protect cables and maintain clean aesthetics
- **Patch panels** terminated and labelled at the rack for 
  every run
- **AP mounting** — ceiling and wall mounting across all areas 
  including conference rooms, corridors, and outdoor spaces
- Full cable testing performed on every run before AP installation

---

## Challenges & Solutions

**Challenge:** Running cables across two separate blocks with 
three floors each required routing through walls, ceilings, and 
conduit over long distances — some cable runs broke or had 
continuity faults during installation in tight pathways.  
**Solution:** Each run was tested with a cable tester before 
termination. Faulty runs were identified early and re-pulled 
before patching — no broken runs made it to the live network.

---

**Challenge:** Maintaining consistent Wi-Fi coverage across 
long dual-corridor floor layouts with guest rooms on both sides 
without creating interference between APs on the same floor.  
**Solution:** Planned AP placement to space units correctly 
along each corridor. Channel planning configured in UniFi — 
2.4GHz and 5GHz channels manually assigned per AP to prevent 
co-channel interference. Transmit power tuned per AP to match 
coverage zone without bleed into adjacent APs.

---

**Challenge:** VoIP call quality on WiFi phones can degrade 
when devices roam between APs or when the VoIP SSID shares 
bandwidth with guest traffic.  
**Solution:** VoIP devices placed on a dedicated SSID with 
DSCP EF marking applied — voice packets prioritised at the 
switch and AP level. Fast roaming enabled on the VoIP SSID 
so phones maintain call quality when moving between APs 
without re-registration drops.

---

**Challenge:** Guest network isolation needed to prevent 
guests from accessing each other's devices or any internal 
hotel systems.  
**Solution:** Guest SSID placed on an isolated VLAN with 
client isolation enabled in UniFi — guests have internet 
access only with no visibility of internal subnets or 
other guest devices.

---

## Key Outcomes

- **Full building coverage** across 2 blocks, 3 floors, 
  all corridors, 5 conference rooms and 6 offices — 
  zero dead zones
- **Clean network segmentation** — guests, staff, VoIP, 
  and management completely isolated from each other
- **WiFi VoIP deployment** across the entire property 
  with no additional cabling required for phones
- **Professional structured cabling installation** — 
  every run personally installed, tested, and labelled
- **Single management interface** via UDM-SE for the 
  entire network — APs, switches, firewall, and VoIP 
  visibility in one place

---

## Related Projects

| Project | Scale | Stack |
|---|---|---|
| 🔧 [FreePBX Enterprise Multi-Site VoIP](https://github.com/Thyrell5774/freepbx-enterprise-multisite) | 11 branches · 180+ users | FreePBX · MikroTik · SIP |
| 🔧 [MikroTik Multi-Site VPN Network](https://github.com/Thyrell5774/mikrotik-vpn-multisite) | 11 sites · 165+ users | MikroTik · L2TP · QoS |
| 🔧 [Grandstream UCM Enterprise Deployment](https://github.com/Thyrell5774/grandstream-ucm-enterprise) | 10 branches · 150+ users | Grandstream UCM · MikroTik · SIP |
| 🔧 Multi-Tenant FreePBX *(coming soon)* | 5 tenants · 150+ users | FreePBX · VPN · DID |

---

## About

**Thyrell Naidoo** — Senior Network & VoIP Engineer, Johannesburg SA  
7+ years managing enterprise VoIP and networking infrastructure across South Africa.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-thyrellnaidoo-0077B5?style=flat-square&logo=linkedin)](https://linkedin.com/in/thyrellnaidoo)

[![Credly](https://img.shields.io/badge/Credly-Certifications-FF6B00?style=flat-square&logo=credly)](https://credly.com/users/thyrell-naidoo)

[![Email](https://img.shields.io/badge/Email-Thyrell.naidoo@gmail.com-D14836?style=flat-square&logo=gmail)](mailto:Thyrell.naidoo@gmail.com)
