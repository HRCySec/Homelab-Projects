# Homelab Projects

Hands-on cybersecurity, networking, infrastructure, observability, and automation projects built in my personal homelab.

This repository serves as the **portfolio index** for the individual projects. Each project has its own repository so the architecture, implementation details, troubleshooting history, and technical depth can be documented independently.

## Featured Projects

### SOC / SIEM Homelab

**Technologies:** Proxmox VE · OPNsense · Wazuh · Windows · Linux · VLANs

A virtualized SOC/SIEM lab designed to simulate enterprise-style security monitoring in a segmented homelab environment. The project focuses on generating and reviewing endpoint, firewall, and system telemetry while practicing alert investigation and response documentation.

**Skills demonstrated:** virtualization, network segmentation, firewalling, SIEM operations, Windows/Linux telemetry, security monitoring, investigation, and documentation.

[View the SOC / SIEM Homelab →](https://github.com/HRCySec/SIEM-Homelab)

---

### OPNsense Grafana Network Observability

**Technologies:** OPNsense · Grafana Alloy · Loki · LogQL · Grafana · GeoIP/ASN · Docker

A firewall-telemetry pipeline that collects OPNsense events, parses and enriches them with Grafana Alloy, stores them in Loki, and visualizes destination activity in Grafana.

The project adds city, country, and network-owner context to public destinations and provides an investigation workflow from dashboard observations back to the underlying firewall events.

**Skills demonstrated:** network observability, centralized logging, syslog, log parsing, GeoIP/ASN enrichment, Loki, LogQL, Grafana dashboards, Docker, and network investigation.

[View the OPNsense Grafana Network Observability project →](https://github.com/HRCySec/Opnsense-Grafana-Network-Observability)

## Portfolio at a Glance

| Project | Primary Focus | Key Technologies |
| --- | --- | --- |
| [SOC / SIEM Homelab](https://github.com/HRCySec/SIEM-Homelab) | Security monitoring and investigation | Proxmox, OPNsense, Wazuh, Windows, Linux, VLANs |
| [OPNsense Grafana Network Observability](https://github.com/HRCySec/Opnsense-Grafana-Network-Observability) | Firewall telemetry and network visibility | OPNsense, Alloy, Loki, LogQL, Grafana, GeoIP/ASN |

## Skills Represented Across the Lab

- Network architecture, routing, firewalling, and segmentation
- Linux and Windows administration
- Proxmox virtualization
- Docker and containerized services
- Centralized logging and observability pipelines
- SIEM monitoring and security investigation
- Grafana, Loki, LogQL, and Grafana Alloy
- OPNsense firewall administration and telemetry
- Troubleshooting and root-cause analysis
- Secure documentation and configuration practices

## About This Portfolio

The goal of these projects is not simply to make services run. Each project is used to understand how the components interact, how telemetry can be validated, how problems can be isolated, and how the resulting environment can be documented and maintained.

Projects are kept in separate repositories so each one can show its own technical depth while this repository provides a single entry point for a résumé or professional profile.

More projects will be added here as they reach a documented, portfolio-ready state.
