# Azure VM lab (Terraform)

A small Azure environment defined in Terraform: one Linux VM reachable over SSH only from my own IP address.
I built it to practise the full lifecycle (plan → apply → verify → destroy) on real Azure, not just `terraform validate`.

Last full run: 7 December 2026, Sweden Central, `Standard_D2als_v7`.

## What it creates

| Resource | Name | Notes |
| --- | --- | --- |
| Resource group | `rg-resource-group` | The only place `location` is set; every other resource reads it from here |
| Virtual network | `example-network` | |
| Subnet | `example-subnet` | `10.0.1.0/24` |
| Network security group | `nsg-lab` | One inbound rule: TCP 22 from `var.my_ip` only |
| NSG ↔ subnet association | | |
| Public IP | `example-ip` | Static |
| Network interface | `example-nic` | In the subnet, with the public IP |
| Linux VM | `example-machine` | Ubuntu 24.04 LTS (Gen2), user `azureuser`, SSH key only, NVMe disk controller |

## Prerequisites

- Terraform and the Azure CLI
- An Azure subscription and an SSH key pair
- `terraform.tfvars` (not committed, see `.gitignore`):

```hcl
my_ip = "<your public IP>/32"
```

`ssh_public_key_path` points to the public key that is placed on the VM.

## Usage

```bash
# Log in (interactive browser login worked; device-code login was blocked by security defaults)
az login --tenant <tenant-id>
az account get-access-token --query expiresOn -o tsv   # confirms the token is valid

# Make sure my_ip is still my current address
curl -s https://ifconfig.me; echo
cat terraform.tfvars

terraform init
terraform plan -out tfplan
terraform show tfplan | grep source_address_prefix      # NSG source must be my IP
terraform apply tfplan
```

## Verification

```bash
ssh azureuser@$(terraform output -raw public_ip_address)
```

Checks run inside the VM:

| Command | Result | What it shows |
| --- | --- | --- |
| `hostname` | `example-machine` | Connected to the VM defined in code |
| `ip -4 addr show eth0` | `10.0.1.4/24` | VM sits in the subnet; Azure reserves 5 addresses per subnet (.0–.3 and .255), so .4 is the first usable address |
| `lsblk` | `nvme0n1`, `/boot/efi` | NVMe disk controller in effect; UEFI boot (Gen2) |
| `curl -s https://ifconfig.me` | VM public IP | Outbound traffic leaves through the VM's public IP |

## Cleanup

```bash
terraform destroy
terraform state list                        # should be empty
az group exists --name rg-resource-group    # should be false

# Only if the previous command printed true: see what is left
az resource list -g rg-resource-group -o table
```

If the resource group is already gone, `az resource list` fails with `ResourceGroupNotFound` instead of printing an empty table, so `az group exists` comes first.

I do not rely on `Destroy complete!` alone (see lessons learned).

## CI

GitHub Actions runs on every pull request: `terraform fmt -check`, `terraform init -backend=false`, `terraform validate`, and ShellCheck.
CI does not plan or apply against Azure; changes are applied manually from my machine.

## Lessons learned

**1. Three different reasons a VM size fails.**

| Limit | Error | Meaning | Fix |
| --- | --- | --- | --- |
| Capacity | `SkuNotAvailable … Capacity Restrictions` | No free hardware for that size right now | Another size or region |
| SKU restriction | `NotAvailableForSubscription` in `az vm list-skus` | The subscription may not use that size in that region | A size that is allowed |
| Quota | `exceeding approved … Family Cores quota … Current Limit: 0` | Allowed, but the vCPU quota for that family is 0 | A family with quota, or a quota request |

I picked a size by intersecting two lists: allowed sizes (`az vm list-skus`) and families with quota (`az vm list-usage`).
`Standard_D2als_v7` needs `disk_controller_type = "NVMe"` and a Gen2 image.

**2. A plan that does not match expectations is a reason to stop.**
Moving from North Europe to Sweden Central should have replaced all 7 existing resources (everything inside the replaced resource group, including the subnet inside the replaced VNet), but the plan showed 6.
The subnet has no `location` of its own, so Terraform saw no change, while Azure would delete it together with the VNet.
I destroyed and re-applied cleanly instead of applying a plan I did not understand.
A permanent fix is `lifecycle { replace_triggered_by = [azurerm_virtual_network.example] }` on the subnet.

**3. Destroy can leave orphaned resources.**
`terraform destroy` reported the VM deleted after 2 seconds, but the VM, its NIC, its OS disk and the VNet were still in Azure.
The NIC was no longer in Terraform state (drift).
I found it by comparing `terraform state list` with `az network nic list`, then deleted VM → NIC → disk → VNet with the Azure CLI and let Terraform remove the rest.

**4. The provider's safety check stayed on.**
The azurerm provider refused to delete a resource group that still contained resources not in state (`prevent_deletion_if_contains_resources`).
I removed the orphaned resource instead of disabling the check.

## Not yet done

- Remote state (Azure Storage with locking); state is local
- `plan` in CI and `apply` after approval, with OIDC instead of stored credentials
- `replace_triggered_by` on the subnet
- Access without a public IP (Azure Bastion or just-in-time access)
