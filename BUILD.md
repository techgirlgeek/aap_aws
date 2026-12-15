# Build the AWS controller and attach a private execution node

This is the procedure for a containerized Ansible Automation Platform 2.7 growth (all-in-one) controller on AWS, with one execution node that stays on the customer network. The same steps apply to any customer. Fill in the region, address range, site public address, and a short name prefix. Do not reuse another customer's names or addresses.

The `aap-aws` playbooks in this directory perform the AWS half. The sections below are what those playbooks do, written so the same design can be built in the console.

The on-premises virtual machine and the AAP installer are separate. This procedure gets the network and the controller host ready, then connects the private node to it.

## What you end up with

- One VPC, DNS resolution and DNS hostnames enabled.
- Two public subnets and two private subnets, in two availability zones.
- An internet gateway, one NAT gateway, and an S3 gateway endpoint.
- One security group for the controller.
- One RHEL 9 controller in the first public subnet, with a stable Elastic IP, an encrypted 100 GB gp3 root disk, and termination protection.
- A private execution node that dials out to that controller. Nothing on the customer site is published to the internet.

## Decisions to make first

| Decision | What to use |
| --- | --- |
| Region | The region the customer asked for. Every step below happens in that one region. |
| Name prefix | A short prefix for this environment. Every Name tag is the prefix plus a role, such as `<prefix>-vpc`. |
| VPC range | A private `/16` that does not overlap the customer site or any network already connected to it. |
| Site public address | The address the customer site uses on the internet, as a CIDR. Use a `/32` for a single site. This is the address both the installer laptop and the execution node appear as. It is the address you allow in the security group. |
| Architecture | The CPU architecture of the on-premises node. Use Graviton (`aarch64`, AMI architecture `arm64`, for example `m7g.xlarge`) when that node is arm64. Use Intel or AMD (`x86_64`, for example `m7i.xlarge`) when that node is x86_64. Execution environments are built per architecture, so the controller and the execution node have to match. |
| Service account | One non-root user on every node. `aap` is the usual name. The same name is used on the controller and on the execution node. |

The all-in-one controller needs at least 4 vCPU, 16 GiB of memory, and 60 GB of disk at 3000 IOPS. The sizes above meet that. The execution node needs the same CPU and memory floor. The installer reads memory from the guest and expects at least 15000 MB reported.

## 1. Put credentials only on the operator machine

Create an IAM user or role that can manage VPC, EC2, Elastic IPs, and IAM roles. Store the keys in a shared credentials file on the machine that will run the playbooks and the installer.

Point the tools at that file for the session:

```bash
export AWS_SHARED_CREDENTIALS_FILE=/path/on/this/machine/credentials
export AWS_PROFILE=default
export AWS_DEFAULT_REGION=<region>
```

Leave the keys out of the project directory, out of `vars/customer.yml`, and out of any inventory that will be copied to a customer.

In the console, set the region selector to the chosen region before you create anything. A VPC created in the wrong region is invisible from the region you meant to use.

## 2. Create the VPC

The same network is created by `playbooks/vpc.yml` and by the `roles/vpc` role. `playbooks/create.yml` runs that role before it launches a host. Use `playbooks/vpc.yml` when you want the VPC without an instance.

In the console: **VPC**, **Your VPCs**, **Create VPC**, **VPC only**.

- IPv4 CIDR: the `/16` you chose.
- IPv6: none.
- Tenancy: default.

Then edit the VPC settings and turn on both **DNS resolution** and **DNS hostnames**. DNS hostnames is what gives the instance a public DNS name. That name is the mesh name used later.

Tag the VPC `Name=<prefix>-vpc`.

## 3. Create four subnets

**VPC**, **Subnets**, **Create subnet**. Create all four in the new VPC.

From a VPC of `10.x.0.0/16`, the four ranges are:

| Name | Range | Zone | Auto-assign public IPv4 |
| --- | --- | --- | --- |
| `<prefix>-public-a` | `10.x.0.0/24` | first zone | on |
| `<prefix>-public-b` | `10.x.1.0/24` | second zone | on |
| `<prefix>-private-a` | `10.x.10.0/24` | first zone | off |
| `<prefix>-private-b` | `10.x.11.0/24` | second zone | off |

Use the first two availability zones the region offers. The third octet is what matters: `0` and `1` are public, `10` and `11` are private. Tag each subnet with its name.

The controller goes in `<prefix>-public-a`. The private subnets are for a later move or for extra nodes. They are created now so the NAT and the private route table exist before anyone needs them.

## 4. Attach an internet gateway

**VPC**, **Internet gateways**, **Create internet gateway**. Name it `<prefix>-igw`. Attach it to the VPC.

## 5. Give the public subnets a route to the internet

**VPC**, **Route tables**, **Create route table**. Name it `<prefix>-public` and select the VPC.

Add a route:

- Destination `0.0.0.0/0`
- Target: the internet gateway

On the **Subnet associations** tab, associate `<prefix>-public-a` and `<prefix>-public-b`.

Leave the VPC's main route table alone. It keeps only the local route, and no subnet uses it.

## 6. Add one NAT gateway

**VPC**, **NAT gateways**, **Create NAT gateway**.

- Name: `<prefix>-nat`
- Subnet: `<prefix>-public-a`
- Connectivity: public
- Elastic IP: allocate a new one

Wait until the state is **Available**. A NAT gateway is billed for every hour it exists, plus the data that passes through it. One NAT is enough for this layout.

## 7. Give the private subnets a route through the NAT

Create a route table named `<prefix>-private`.

Add a route:

- Destination `0.0.0.0/0`
- Target: the NAT gateway

Associate `<prefix>-private-a` and `<prefix>-private-b`.

The controller stays in the public subnet. A private subnet's default route is the NAT, and a NAT only forwards connections that start inside the VPC. The operator and the execution node both sit behind the site's own NAT, so the controller has to be the side with a public address. Those private subnets are ready for anything that only needs outbound access.

## 8. Add an S3 gateway endpoint

**VPC**, **Endpoints**, **Create endpoint**.

- Name: `<prefix>-s3`
- Type: Gateway
- Service: `com.amazonaws.<region>.s3`
- VPC: the new VPC
- Route tables: `<prefix>-public` and `<prefix>-private`

A gateway endpoint has no hourly charge. Private subnets can reach S3 through it instead of through the NAT.

## 9. Create the security group

**EC2**, **Network & Security**, **Security groups**, **Create security group**. You can also open it later from the instance **Security** tab.

- Name: `<prefix>-controller`
- VPC: the new VPC

Inbound:

| Port | Source | What it is for |
| --- | --- | --- |
| TCP 22 | site public CIDR | SSH from the installer and the operator. |
| TCP 443 | site public CIDR | The browser, and the execution node pulling execution environments from the gateway. |
| TCP 443 | the VPC `/16` | Other hosts inside the VPC reaching the gateway. |
| TCP 27199 | site public CIDR | Receptor. The execution node opens this connection. The controller listens. |
| TCP 8446 | site public CIDR | The installer API. Installer tasks that run on the laptop call the gateway on 8446. The browser uses 443. |

Outbound: all traffic to `0.0.0.0/0`, so the host can reach image registries, package mirrors, and job targets.

27199 is open toward the site because the execution node is the client. Do not open 27199 toward the world, and do not forward 27199 from the site modem to the execution node. The node never accepts the mesh connection.

8446 is easy to miss. When it is absent, the installer sits until it times out, while SSH to the same host still works. A timeout on that port means the packet was dropped. After the rule is in place, a connection to the Elastic IP on 8446 succeeds once the gateway is up.

When the site's public address changes, update every inbound rule that uses the site CIDR: 22, 443, 27199, and 8446.

## 10. Create the SSH key on the operator machine

On the installer machine:

```bash
ssh-keygen -t ed25519 -f <prefix>-controller -N "" -C <prefix>-controller
```

**EC2**, **Network & Security**, **Key pairs**, **Import key pair**. Name it `<prefix>-controller` and upload the `.pub` file. Keep the private half only on the installer machine, mode `600`.

The AMI's built-in user is `ec2-user`, and the imported key lets that user in. The platform itself uses the service account from the next step.

## 11. Create the service account

Use the same account name on the controller and on the execution node.

On each host the account needs:

- a local home directory
- membership in the group that can use `sudo`
- `NOPASSWD` sudo for all commands
- an SSH authorized key that the installer machine holds
- the clock synchronized, timezone UTC
- SELinux enforcing

On the controller, the first boot can create this account from cloud-init and install the same public key used for `ec2-user`. That script runs on first boot only. On the execution node, create the account by hand and install that node's own key.

`ec2-user` remains available for administration. The installer inventory uses the service account, not `ec2-user`.

## 12. Add a Session Manager role

This is optional. It gives a console shell when SSH from the site is blocked. The installer still uses SSH.

**IAM**, **Roles**, **Create role**. Trusted entity: AWS service, EC2. Attach the managed policy `AmazonSSMManagedInstanceCore`. Name the role `<prefix>-ssm`.

**IAM**, **Instance profiles** (or the role's instance profile, which the console creates with the role). The profile name is `<prefix>-ssm`.

## 13. Pick the RHEL 9 image

**EC2**, **AMI Catalog**, or the launch wizard's AMI search. Filter to the public images owned by Red Hat, account `309956199498`.

Choose the newest image whose name contains `RHEL-9` and `Hourly2-GP3`, and whose architecture matches the decision from the table above (`arm64` or `x86_64`). Skip High Availability, SAP, and beta images.

The Hourly image carries the RHEL entitlement through RHUI, so this host can install packages without a subscription attached inside the guest. Use an Access image only when the customer is bringing their own subscriptions.

## 14. Launch the controller

**EC2**, **Instances**, **Launch instances**.

- Name: `<prefix>-controller`
- Image and type from the steps above
- Key pair: `<prefix>-controller`
- Network: the new VPC, subnet `<prefix>-public-a`
- Auto-assign public IP: enabled (the Elastic IP replaces it in the next step)
- Security group: `<prefix>-controller`
- Storage: one 100 GB gp3 volume, encrypted, 3000 IOPS, 125 MB/s throughput, delete on termination. The root device name on these images is `/dev/sda1`.
- Advanced: IAM instance profile `<prefix>-ssm`
- Metadata: IMDSv2 required (`http_tokens` required)
- User data: the cloud-init that creates the service account, if you are building this by hand. The playbook writes that for you.

Start the instance and wait until both status checks pass. Then turn on termination protection: instance, **Actions**, **Instance settings**, **Change termination protection**.

## 15. Attach an Elastic IP

**EC2**, **Network & Security**, **Elastic IPs**, **Allocate Elastic IP address**. The pool is Amazon's, and the scope is the VPC. Tag it `Name=<prefix>-controller-eip`.

Associate it with the controller instance.

Use this address as the SSH target. Use the instance's public DNS name as the platform hostname. That public DNS name follows the Elastic IP.

From the installer machine and from the execution node, the public DNS name resolves to the Elastic IP. From inside the instance, the same name resolves to the instance's private address. That split is why the inventory hostname and `routable_hostname` are the public DNS name, while `ansible_host` is the Elastic IP. The private DNS name that looks like the private address is a poor mesh name, because other hosts cannot use it to reach the controller.

## 16. Prepare the on-premises execution node

The node stays on the customer network or on the operator's virtualization host. Give it a hostname that the installer machine can resolve, 4 vCPU, at least 16 GB of RAM, and a local disk. Match the controller's architecture and use RHEL 9.

Check the address it uses on the internet (for example with a "what is my IP" request from the guest). That address has to be inside the site CIDR you allowed in the security group. The guest's private address never goes in the security group.

From the guest, confirm:

- outbound TCP 443 to the controller's public DNS name
- outbound TCP 27199 to that same name, once the controller is listening
- outbound TCP 443 to the Red Hat registry the execution environments will be pulled from

From the installer machine, confirm SSH to the guest as the service account, and SSH to the controller as the same account.

Do not add a port forward on the site router. The execution node places the Receptor call. The controller does not call back to the private address.

## 17. Write the installer inventory

Start from the `inventory-growth` file in the containerized installer bundle. Run the installer on the operator machine, from the bundle directory, so the machine can SSH to both the controller and the execution node.

On the controller host line, in `[automationgateway]`:

- the inventory hostname is the public DNS name
- `ansible_host` is the Elastic IP
- `ansible_user` is the service account
- `ansible_ssh_private_key_file` is the controller private key on the installer machine
- `routable_hostname` is the public DNS name
- `receptor_peers='[]'`

List that same hostname under `[automationcontroller]`, `[automationhub]`, `[automationeda]`, `[automationmetrics]`, and `[database]`. Point every `*_pg_host` value at the public DNS name. Set `gateway_main_url` to `https://` plus that name.

An empty `receptor_peers` on the controller matters. If it is left unset, the installer tells the controller to dial the execution node, and that dial targets the node's private address, which AWS cannot reach.

On the `[execution_nodes]` line:

- the inventory hostname and `routable_hostname` are the node's own name
- `ansible_host` is the address the installer machine uses to SSH to the node
- `ansible_user` is the same service account
- `ansible_ssh_private_key_file` is that node's key
- `receptor_peers` is a one-element list containing the controller inventory hostname

Remove `ansible_connection=local` if the growth example set it. With that set, the installer would try to install on the laptop.

The playbook writes these host lines to `output/inventory-fragment.ini`. Passwords stay in the installer inventory, which you keep with the bundle. `bundle_install=true` and `bundle_dir` stay as the bundle documents them, and the playbook's working directory is the bundle directory.

Use the bundle that matches the architecture. An arm controller and an arm execution node use the aarch64 bundle.

The installer has its own Ansible. For RHEL 9 targets that is ansible-core 2.14, on a Python that can install it (3.11 works). For RHEL 10 targets it is ansible-core 2.16. The provisioning playbooks in this directory need ansible-core 2.17 or newer, so they use a different environment than the installer. If a shell still runs an older `ansible` after you activate the installer environment, clear the shell's command hash (`hash -r` in zsh) so the shell looks the command up again.

Install from the bundle directory:

```bash
ansible-playbook -i <your-inventory> ansible.containerized_installer.install
```

If the install stops, fix the cause and run the same command again. Re-running is how a containerized install continues.

## 18. Pin jobs to the on-premises node

The containerized installer registers the execution node in the built-in default and execution-plane queues. An extra inventory group does not create a group in the UI.

After the UI is up, create an instance group for the on-premises node and pin the job templates that must run on the customer network to that group. The UI is `https://<public-dns-name>` on port 443.

## Doing the AWS half with the playbooks

For the next customer, copy `vars/customer.yml.example` to `vars/customer.yml`, set the region and the site CIDR, and export the credentials. Run `playbooks/vpc.yml` for the network alone, or `playbooks/create.yml` for the network plus one controller. See `README.md` for the commands.

`playbooks/destroy.yml` removes that same prefix. It does not remove a local key file, and it does not touch an environment whose prefix is different. It asks for `-e confirm_destroy=true` before it deletes anything.
