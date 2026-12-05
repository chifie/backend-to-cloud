# Day 1 — Types of Servers, sudo User, SSH Keys
**Date:** Wednesday, 2 Dec 2026 (Week 1 · Servers)
**Where:** Killercoda Ubuntu 24.04 playground

## Concepts
| Type | What it is | Who manages the hardware | When to use |
| --- | --- | --- | --- |
| Physical (on-prem) | A machine I own | Me | Data must stay on-site, full control |
| Dedicated | A whole physical machine I rent | Provider | Full power, no sharing |
| VPS | A VM on a shared host with a guaranteed slice | Provider | Small apps, learning, staging |
| Cloud server | A VM inside a platform (VPC, IAM, auto scaling, API) | Provider | Traffic changes, need to scale fast |

- A VPS and a cloud server are both **virtual machines**. A hypervisor (e.g. KVM) splits one physical server into many VMs.
- Vertical scaling = a bigger machine. Horizontal scaling = more machines.
- On any VPS/cloud server, I am still responsible for the OS, updates, firewall, SSH and my app.

## What I found on my server
- `hostnamectl` → `Chassis: vm`, `Virtualization: kvm`, `Hardware Vendor: KubeVirt`
- 1 CPU, 1.9 GB RAM (only ~450 MB used at idle), 19 GB disk
- Proof: my server is a VM running on Kubernetes, on someone else's physical server.

## Users and sudo
- Never work as root. One mistake as root can break the whole server.
- Create a normal user and give admin rights only when needed with `sudo`.

## SSH keys
- **Private key** (`id_ed25519`) stays with me. Never share it.
- **Public key** (`id_ed25519.pub`) goes on the server (`~/.ssh/authorized_keys`).
- Keys are safer than passwords: they can't be guessed.

## Commands I used
```bash
whoami
hostnamectl
nproc && free -h && df -h /
adduser levina
usermod -aG sudo levina
su - levina
sudo whoami                  # prints root = sudo works
ssh-keygen -t ed25519
ssh-copy-id levina@localhost
ssh levina@localhost         # logged in without a password
echo $SSH_CONNECTION
```

## Lessons
- Silence after a Linux command usually means success.
- Passwords don't show while typing in the terminal. That's normal.
