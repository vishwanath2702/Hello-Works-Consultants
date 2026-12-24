# Hello Works Consultants - R&D Checkpoint

Date: 24 December 2026
Status: Experimental development
Test platform: Pragna laptop
Development platform: Loom development desktop

## Project boundaries

- Hello Works maintains its own private GitHub repository.
- Loom is the intended reusable appliance engineering platform.
- Hello Works will have a separate appliance ISO.
- Pragna is a temporary R&D platform only.
- No production recruitment data is intended for the laboratory.
- Prefer free and self-hosted components during initial development.

## Business objectives

- Indian and international client acquisition.
- Candidate sourcing and recruitment automation.
- Human-reviewed candidate matching and client communications.
- Jurisdiction-specific and platform-specific compliance controls.
- No unauthorized scraping, bulk messaging or platform circumvention.
- Legal and platform compliance requires individual validation.

## Verified n8n laboratory components

- Self-hosted n8n 3.7.6.
- Dedicated PostgreSQL 17.12 database.
- Independent internal Docker network.
- Local n8n editor at http://127.0.0.1:5678.
- n8n health endpoint verified.
- Existing Pragna containers preserved.
- No public n8n exposure intended.

## Local AI integration

- Existing Ollama service retained.
- Qwen3.5-9B used as an experimental model.
- OpenAI-compatible local API gateway tested.
- Laboratory gateway:
  http://172.20.0.1:11435/v1
- Model discovery verified.
- AI Assistant model validation passed.
- Gateway adaptation for reasoning_effort tested.
- Default-deny host firewall retained.
- Narrow temporary firewall exception tested.
- Unauthorized connection tests passed.
- No additional model downloads required.

Laboratory addresses are not production defaults.
The final appliance must discover or configure its own endpoints.

## AI Assistant sandbox

The AI Assistant requires additional sandbox infrastructure.

The upstream deployment includes a privileged
Docker-in-Docker runner. The project selected a dedicated
KVM guest rather than running this runner on the Pragna host.

Verified guest configuration:

- Debian 13.8 amd64.
- Linux kernel 6.12.122+deb13-amd64.
- QEMU/KVM hardware acceleration.
- 2 virtual CPUs.
- 4 GiB RAM.
- Independent 25 GiB QCOW2 disk.
- Read-only cloud-init seed.
- SSH bound to host loopback port 2228.
- Restricted QEMU user-mode networking.
- QEMU process sandbox enabled.
- No host filesystem shares or host Docker socket.
- Selected IPv4, IPv6 and host-access isolation tests passed.

Intel SMT was temporarily disabled during R&D.
Persistent CPU configuration was not changed.

## Sandbox provisioning status

- Official upstream Compose definition acquired.
- Sandbox release v1.20.0 identified.
- Guest boot and SSH verified.
- Temporary provisioning network tested.
- Restricted guest networking subsequently recovered.
- Guest Docker and Compose installation not yet verified.
- Sandbox API and runner not yet deployed.
- AI Assistant end-to-end execution remains unverified.

Latest reviewed laboratory report: HW-LAB-0010B.

## Planned appliance storage

- Operating system: 2 x 500 GB RAID 1.
- Application and business data: 2 x 1 TB RAID 1.
- Separate NAS or SAN for backups.
- GParted requested for storage administration.
- OS must be replaceable independently of business data.
- Encrypted backups and restoration tests required.
- RAID is not a substitute for backup.

Storage provisions remain design requirements,
not completed implementation.

## Pending development

- [ ] Preserve original laboratory source and configuration.
- [ ] Complete dedicated guest Docker provisioning.
- [ ] Deploy and verify matching sandbox service components.
- [ ] Complete n8n AI Assistant integration.
- [ ] Verify isolation and authentication end to end.
- [ ] Implement declarative application deployment.
- [ ] Implement compliant client acquisition workflows.
- [ ] Implement candidate acquisition and matching workflows.
- [ ] Implement approval and audit controls.
- [ ] Implement storage and disaster recovery.
- [ ] Validate backup and restore.
- [ ] Integrate the separate appliance profile with Loom.
- [ ] Build and verify a dedicated Hello Works ISO.

## Repository security

Never commit:

- Passwords, tokens or encryption keys.
- Live environment files containing secrets.
- SSH private keys or TLS private keys.
- Client records, resumes or candidate databases.
- Database dumps or live Docker volumes.
- VM disk images or cloud-init secret material.
- Unsanitized runtime reports.

## Checkpoint limitations

This document records observed R&D results.
It is not a complete deployment implementation or backup.

The original experimental files and runtime state on Pragna
require separate preservation before any destructive reinstall.

No production readiness or universal legal compliance
is claimed by this checkpoint.
