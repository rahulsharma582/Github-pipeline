# Terraform GitHub Actions Pipeline

[![Terraform](https://img.shields.io/badge/Terraform-IaC-623CE4?logo=terraform&logoColor=white)](https://developer.hashicorp.com/terraform)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Azure](https://img.shields.io/badge/Microsoft%20Azure-Cloud-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)

A small Terraform example that uses `for_each` to define multiple Azure Resource Groups from a map variable, with GitHub Actions used for continuous validation.

## Terraform configuration

- `provider.tf`: AzureRM provider and Resource Group resource definition.
- `terraform.tfvars`: example map values for two Resource Groups.
- `github/workflow/CI.yml`: original workflow experiment (GitHub Actions requires workflows under `.github/workflows/`).

## Example input model

```hcl
rgs = {
  dev = {
    name     = "example-rg-dev"
    location = "centralindia"
  }
  test = {
    name     = "example-rg-test"
    location = "centralindia"
  }
}
```

## Run locally

```bash
az login
az account show
terraform init
terraform fmt -check
terraform validate
terraform plan
```

Apply only after checking the target subscription and reviewing the plan.

## GitHub Actions setup

The active workflow should be stored under `.github/workflows/`. Validation can run without Azure credentials by using `terraform init -backend=false`. Any Azure plan or apply job should use OpenID Connect federation, least-privilege RBAC and protected GitHub Environments.

## Security

- Never commit client secrets, access keys, private keys or state files.
- Keep local `.tfvars` out of source control when they contain environment-specific or sensitive values.
- Use a remote backend for collaborative Terraform runs.
- Require a human approval before applying changes to shared environments.

## Current scope

This repository is a Resource Group `for_each` example. It is not a complete Azure platform deployment.

## License

See [LICENSE](LICENSE).
