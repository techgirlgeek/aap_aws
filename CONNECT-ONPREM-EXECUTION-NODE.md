# Connect an on-premises execution node to AAP on AWS

**Audience:** customer presentation / architecture review  
**Scope:** how a private on-premises RHEL host joins a self-managed Ansible Automation Platform controller in AWS — without publishing the customer site to the internet.  
**Applies to:** containerized AAP 2.7 growth (all-in-one) on AWS; the same Receptor direction applies to other containerized topologies.

For the full AWS VPC and host build, see [BUILD.md](BUILD.md). This document is only the **connectivity and mesh** story.

---

## The problem

Jobs must run next to on-premises targets (firewalls, air-gapped networks, local credentials). The control plane (UI, API, hub, database) stays in AWS. The customer will not open inbound ports from the internet into the site.

## The answer

The on-premises host is an **execution node**. It runs jobs only. It dials **out** to the controller and keeps that session open. AWS never needs a path back to the private on-premises address.

```mermaid
flowchart LR
  subgraph site [Customer site]
    EN[Execution node<br/>RHEL]
    T[Local targets]
  end
  subgraph aws [AWS]
    CTL[AAP controller<br/>public DNS / Elastic IP]
    GW[Platform gateway :443]
  end
  host[Installer host]
  EN -->|"outbound TCP 27199<br/>Receptor TLS"| CTL
  EN -->|"outbound TCP 443<br/>pull execution environments"| GW
  host -->|"SSH"| EN
  host -->|"SSH"| CTL
  EN --> T
```

| Direction | Required? | Why |
| --- | --- | --- |
| On-prem → AWS TCP **27199** | Yes | Receptor mesh. Execution node is the client. |
| On-prem → AWS TCP **443** | Yes | Pull execution-environment images through the platform gateway / hub. |
| On-prem → `registry.redhat.io:443` | Yes for online installs | Image pulls during install and later EE use. |
| AWS → on-prem (any port) | **No** | Do not port-forward 27199 (or anything else) on the site edge. |
| Installer host → both hosts SSH **22** | Yes at install time | The containerized installer SSHes to controller and execution node. |

Receptor traffic is its own TLS protocol. An HTTPS application load balancer will not carry 27199. Use the instance security group (or a TCP network load balancer). If the site forces an HTTP proxy, **27199 must be a proxy exception**.

---

## Design rules that make this work

### 1. Controller is reachable from the site

The controller (or a TCP front end in front of it) has a stable public name and address — typically an Elastic IP and the instance public DNS name. The site’s egress NAT is allowed to that address on 443 and 27199.

The security group source is the **site’s public address** (often a `/32`), not the execution node’s private RFC1918 address. From AWS’s point of view, both the host and the execution node appear as that public address when they connect outbound.

### 2. Architecture matches

Execution environments are built per CPU architecture. The AWS controller and the on-premises node must both be `x86_64` or both be `aarch64`. Use the matching containerized installer bundle.

### 3. Same service account on every node

One non-root user (commonly `aap`) on the controller and on the execution node, with:

- SSH key authentication from the installer host  
- passwordless `sudo`  
- a local home directory  

### 4. Mesh hostname is the public DNS name

Inside AWS, the instance public DNS name often resolves to the **private** IP. Outside AWS, it resolves to the **Elastic IP**. That split is expected.

- Inventory hostname and `routable_hostname` on the controller = **public DNS name**  
- `ansible_host` for SSH from the host = Elastic IP (or that same name)  
- Do not use the `ip-…compute.internal` name as the mesh id; on-prem cannot dial it  

### 5. Peer direction is outbound from on-prem

| Host | `receptor_peers` |
| --- | --- |
| Controller | `[]` (empty) |
| Execution node | `[ "<controller-public-dns-name>" ]` |

If `receptor_peers` is left unset on the controller, the installer tells the controller to dial the execution node. That dial targets the node’s private address, which AWS cannot reach. An empty list on the controller and a one-element list on the execution node is the required shape.

---

## What we validate before the installer

Nothing listens on 27199 until Receptor is installed. Before install, **connection refused** (packet reached the host) is success. **Timed out** (no packet) means the firewall or security group dropped it.

On the controller (watch for the SYN):

```bash
sudo tcpdump -n -i any 'tcp port 443 or tcp port 27199'
```

From the execution node (use the controller public DNS name):

```bash
curl --noproxy '*' --connect-timeout 5 -v https://<controller-public-dns>:443/
curl --noproxy '*' --connect-timeout 5 -v telnet://<controller-public-dns>:27199
```

`--noproxy '*'` matters so a site HTTP proxy does not intercept the test. After AAP is installed, 443 should speak HTTPS and 27199 should accept Receptor; before install, refused is enough to close a network ticket.

---

## Inventory shape (containerized growth)

Installer runs on a host (or jump host) that can SSH to **both** machines. Remove `ansible_connection=local` from `[all:vars]` so remote hosts are not treated as the host.

```ini
[automationgateway]
controller.example.com ansible_host=<elastic-ip> routable_hostname=controller.example.com receptor_peers='[]'

[automationcontroller]
controller.example.com

[automationhub]
controller.example.com

[automationeda]
controller.example.com

[automationmetrics]
controller.example.com

[database]
controller.example.com

[execution_nodes]
en.example.com ansible_host=<onprem-private-ip> ansible_user=aap routable_hostname=en.example.com receptor_peers='["controller.example.com"]' # optional if using a port other than 27199: receptor_port=27200

[all:vars]
ansible_user=aap
bundle_install=true
gateway_main_url=https://controller.example.com
# … passwords and pg_host values point at controller.example.com …
```

Install from the bundle directory with the ansible-core version the installer requires (2.14 on RHEL 9 targets). Re-running the same playbook after a failure is supported.

```bash
ansible-playbook -i inventory ansible.containerized_installer.install
```

---

## After install: pin jobs on-prem

The containerized installer registers the execution node into the default / execution-plane queues. An inventory group name does **not** by itself create a UI instance group for pinning.

In the UI:

1. Create an instance group for the on-premises node.  
2. Pin the job templates that must stay on the customer network to that group.  

UI: `https://<controller-public-dns>` on port 443.

---

## Customer checklist (one slide)

**Customer opens (egress only)**

- [ ] TCP 443 from site egress to controller public name  
- [ ] TCP 27199 from site egress to controller public name  
- [ ] TCP 443 to `registry.redhat.io` (online)  
- [ ] Proxy exception for 27199 if an HTTP proxy is mandatory  

**Customer does not open**

- [ ] No inbound port-forward from the internet to the execution node  
- [ ] No requirement for AWS to reach on-prem private IPs  

**Shared build items**

- [ ] Matching CPU architecture (controller and execution node)  
- [ ] Same non-root service account and SSH keys on the installer host  
- [ ] Controller security group allows the site public CIDR on 22 (install), 443, 27199, and 8446 (installer API)  
- [ ] Inventory: empty `receptor_peers` on controller; peer list on execution node points at controller public DNS name  

---

## Why this fits a migration POC

Control plane can live in AWS (or move to containerized 2.7 there) while job execution stays next to on-premises systems. The mesh is outbound-only from the site, which matches typical firewall policy and avoids exposing the customer network.
