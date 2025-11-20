# Final Exam - CPE212 Infrastructure Automation

**Name:** Aries C. Rio  
**Course:** CPE 212-CPE31S2  
**Instructor:** Engr. Robin Valenzuela  
**Date:** November 20, 2025

## Overview
This repository contains Ansible automation for deploying:
- **Enterprise Service:** Nginx Web Server
- **Monitoring Tool:** Grafana
- Supports both Debian and CentOS distributions

## File Structure
Final_Exam_RIO/
├── ansible.cfg # Ansible configuration
├── inventory.ini # Host inventory with Debian and CentOS servers
├── config.yaml # Configuration variables
├── site.yml # Main playbook
├── roles/
│ ├── nginx/ # Nginx enterprise service role
│ └── grafana/ # Grafana monitoring tool role
└── README.md # This file
