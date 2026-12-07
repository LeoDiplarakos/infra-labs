# infra-labs

Hands-on infrastructure labs.

| Lab | What it covers |
| --- | --- |
| [azure-vm](azure-vm/) | Linux VM on Azure with Terraform: NSG restricted to my IP, SSH key auth, full apply/verify/destroy cycle, troubleshooting capacity, quota and orphaned resources |

CI (GitHub Actions) runs `terraform fmt`, `init`, `validate` and ShellCheck on every pull request.
