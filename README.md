# AAP controller on AWS

Playbooks for the network and controller hosts described in [BUILD.md](BUILD.md).

| Playbook | What it builds |
| --- | --- |
| `playbooks/vpc.yml` | VPC only: two public subnets, two private subnets, internet gateway, one NAT gateway, S3 gateway endpoint. No instances. |
| `playbooks/hosts.yml` | One or more hosts in an existing VPC, from the `aap_hosts` list in `vars/customer.yml`. Shared security group, SSH key, and Session Manager role. Each host gets an Elastic IP. |
| `playbooks/create.yml` | Convenience path: VPC plus one host named `<prefix>-controller`. |
| `playbooks/destroy.yml` | Removes that same `name_prefix`, including every host tagged with it. |

Do not use an interactive prompt for the host count. Put the names in `aap_hosts` and re-run `hosts.yml`. Re-running updates the same names. It does not create duplicates.

The on-premises execution node and the AAP installer stay outside these playbooks. `create.yml` can write a single-host inventory fragment. `hosts.yml` writes `output/hosts.yml` with the public DNS names and addresses.

Use a current Ansible for this directory. The AAP 2.7 installer on RHEL 9 needs ansible-core 2.14. These playbooks need ansible-core 2.17 or newer because of the `amazon.aws` collection. Keep the two environments separate. Do not run these playbooks from the installer venv (`aap27-ansible` or similar).

## One-time setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install 'ansible-core>=2.17,<2.19' -r collections/requirements.txt
ansible-galaxy collection install -r collections/requirements.yml -p collections
cp vars/customer.yml.example vars/customer.yml
```

Edit `vars/customer.yml`.

`aws_region`, `name_prefix`, and `vpc_cidr` describe the network you are about to create.

`operator_cidr` is separate. It is the public address of the machine that will SSH, open the UI, and run the installer. AWS does not assign it, and it exists before the VPC does. From that machine, run `curl -4 ifconfig.me` and append `/32`. A reply of `203.0.113.10` is written as `operator_cidr: 203.0.113.10/32`. The same address is what an on-premises execution node shows when it connects outbound. `playbooks/vpc.yml` does not read `operator_cidr`. Set it before `playbooks/hosts.yml` or `playbooks/create.yml`, which use it as the source on the security group.

`aap_hosts` is the list for `playbooks/hosts.yml`. Each entry needs a `name`. Optional per-host keys are `architecture` and `instance_type`. AWS Name tags become `<name_prefix>-<name>`.

AWS credentials stay outside this directory. The playbooks never embed keys.

In this engagement layout, if `AWS_SHARED_CREDENTIALS_FILE` is unset, the playbooks automatically use `../credentials` next to `aap-aws`. You can still set the path yourself:

```bash
export AWS_SHARED_CREDENTIALS_FILE=/Users/kcassio/work/engagements/fpl/aws_cn/credentials
export AWS_PROFILE=default
```

The credentials task prints which file it is using. If you see `Unable to locate credentials`, that file is missing, empty, or not on that path.

## VPC only

```bash
deactivate 2>/dev/null || true
source .venv/bin/activate
hash -r
ansible --version    # expect ansible-core 2.17 or newer
ansible-playbook playbooks/vpc.yml
```

Writes `output/vpc.yml`. A NAT gateway starts billing as soon as the playbook finishes.

## Create hosts in that VPC

Set `operator_cidr` and `aap_hosts` in `vars/customer.yml`, then:

```bash
source .venv/bin/activate
hash -r
ansible-playbook playbooks/hosts.yml
```

Example list for an AAP 2.5 RPM growth topology (one VM per component) plus an
AAP 2.7 containerized all-in-one host:

```yaml
aap_hosts:
  - name: aap25-gateway
  - name: aap25-controller
  - name: aap25-hub
  - name: aap25-eda
  - name: aap25-database
  - name: aap27
```

Shared SSH key: `keys/<prefix>-controller`. Host summary: `output/hosts.yml`.

Set `elastic_ip: true` only on hosts that must accept connections from outside
the VPC (typically the 2.5 gateway and the 2.7 all-in-one). Other nodes use a
private subnet and the NAT gateway. That keeps you under the common five
Elastic IP quota (NAT already uses one). Run the 2.5 RPM installer from the
gateway host so it can SSH to the private nodes over the VPC.

## Create VPC plus one controller

```bash
source .venv/bin/activate
hash -r
ansible-playbook playbooks/create.yml
```

## Remove

```bash
source .venv/bin/activate
ansible-playbook playbooks/destroy.yml -e confirm_destroy=true
```

This terminates every instance tagged with the project, releases their addresses, deletes the NAT gateway and its address, and deletes the VPC, security group, key pair, and Session Manager role for this prefix. The local private key is left on disk.

A NAT gateway starts billing as soon as create or vpc finishes. Destroy is how you stop that charge.

## Seed AAP 2.5 for Bridge

After the 2.5 RPM install is up, populate a small org / credential / inventory / project / job template set for AAP Bridge testing. The project points at this repo (`https://github.com/techgirlgeek/aap_aws.git`); the job runs `playbooks/demo_hello.yml`.

Commit and push `playbooks/demo_hello.yml` before seeding so the controller can sync it.

```bash
source .venv/bin/activate
ansible-galaxy collection install -r collections/requirements.yml -p collections
export AAP_ADMIN_PASSWORD='...'   # same value as admin_password in the 2.5 inventory
ansible-playbook playbooks/seed_aap25.yml
```

The playbook targets the **gateway** HTTPS URL. Organizations are created via `/api/gateway/v1/organizations/` (controller org POST is 403 on 2.5). Controller objects use `CONTROLLER_OPTIONAL_API_URLPATTERN_PREFIX=/api/controller/`.

Optional overrides: `cp vars/seed.yml.example vars/seed.yml`. For a private GitHub repo, set `seed_scm_username` / `seed_scm_password` (PAT) there or with `-e`.
