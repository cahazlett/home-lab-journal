# Home Lab Journal

This is my running log of the cybersecurity home lab I'm building at home. I'm moving from a long career in B2B sales into hands-on IT and security work, and this lab is where I practice.

## The setup

- **X-Wing (Linux desktop):** the main VM host. Ryzen 9 with 61 GiB of RAM. It runs Wazuh and the target machines.
- **Surface Book 2 (Ubuntu laptop):** the attack box. It runs a Kali VM that I use to go after the targets on X-Wing.
- **Hypervisor:** KVM/QEMU with libvirt and virt-manager on both machines.

## What I'm working on

1. Wazuh as the SIEM, with attacks from Kali so I can see what the alerts look like.
2. Microsoft Sentinel and KQL using Azure free credit.
3. An OT lab with a Modbus simulator and Wireshark captures.
4. An AI agent that reads Wazuh alerts and writes a first triage note.

## How this journal works

Each day I work on the lab gets its own entry in the `logs/` folder, named by date. Each entry covers what I did, what broke, how I fixed it, and what's next. Some days are mostly troubleshooting. Those count too.
