---
layout: single
title: "Terraform subscription vending on Azure with the AVM alz-sub-vending module"
seo_title: "Terraform Azure Subscription Vending with AVM Module"
description: "A working example of Terraform subscription vending with the AVM module avm-ptn-alz-sub-vending, what v0.4.0 changed, and why moving off lz-vending is tricky."
excerpt: "A working example of Terraform subscription vending with the Azure Verified Module avm-ptn-alz-sub-vending, what v0.4.0 changed, migrating from lz-vending, and azurerm preflight validation"
permalink:
tags:
- azure
- terraform
- devops
published: true
comments: true
header:
  teaserlogo:
  teaser: ''
  image: images/headers/mountain01_1920x500.jpg
  caption:
toc: true
toc_label: "Table of content"
toc_sticky: true
toc_icon: "terminal"
---

{% capture mynote %}
**Tested with:** Terraform 1.17.3, `Azure/avm-ptn-alz-sub-vending/azure` 0.4.0, AzAPI provider 2.14.0, and azurerm 5.16.0 (preflight snippet only). I ran `terraform init` and `terraform validate` on every sample below. I did not run an apply: creating a subscription needs a real billing scope, so every ID in this post is a placeholder.
{% endcapture %}
{{mynote}}{: .notice--info}

Every platform team ends up answering the same request: "I need a subscription for my app." Doing that by hand in the portal does not scale and drifts quickly. Subscription vending turns it into code. This post walks through the Azure Verified Module for it, `avm-ptn-alz-sub-vending`, with a sample that validates, what changed in its v0.4.0 release (December 8, 2026), why moving off the older `lz-vending` module is harder than it looks, and where the azurerm provider's new preflight validation fits.

## What subscription vending is

Microsoft describes [subscription vending](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/subscription-vending) as "a platform mechanism for programmatically issuing subscriptions to workload teams that need to deploy workloads". In practice a workload team asks for a place to run, and the platform answers with a subscription that is already:

* in the right management group, so policy applies from the first minute
* set up with baseline resource groups
* connected to the network (for example peered to a hub)
* granting the team the access they need

When all of that lives in Terraform, a request becomes a pull request that adds one module block. It can be reviewed, planned and repeated.

## The AVM pattern module

The module is published as [`Azure/avm-ptn-alz-sub-vending/azure`](https://registry.terraform.io/modules/Azure/avm-ptn-alz-sub-vending/azure/0.4.0) on the Terraform Registry. The source lives in [Azure/terraform-azure-avm-ptn-alz-sub-vending](https://github.com/Azure/terraform-azure-avm-ptn-alz-sub-vending). It replaces [Azure/terraform-azurerm-lz-vending](https://github.com/Azure/terraform-azurerm-lz-vending), which is now archived (its last release is v7.0.3). The first AVM release, [v0.1.0](https://github.com/Azure/terraform-azure-avm-ptn-alz-sub-vending/releases/tag/v0.1.0), was the migration of that module.

According to its [README](https://github.com/Azure/terraform-azure-avm-ptn-alz-sub-vending/blob/v0.4.0/README.md) it covers:

* subscription creation and management group placement
* virtual networks: hub and spoke peering, vWAN connections, mesh peering, and IPAM pool allocation
* role assignments
* resource provider (and feature) registration
* resource group creation
* user-assigned managed identities, including federated credentials

It creates the Azure resources with the AzAPI provider (`azapi ~> 2.12` in the module's `terraform.tf`), plus the small `hashicorp/time` and `hashicorp/random` helper providers. It does not use the azurerm provider (after `terraform init`, my lock file held azapi, random and time), and the subscription and everything in it is created in a single apply. The version is still 0.x, so a minor release can carry breaking changes. Pin the exact version.

## A minimal working example

This creates a subscription, places it in a management group, adds two resource groups, peers a spoke network to an existing hub, and gives a group Contributor on the subscription.

```hcl
terraform {
  required_version = "~> 1.11"

  required_providers {
    azapi = {
      source  = "Azure/azapi"
      version = "~> 2.12"
    }
  }
}

provider "azapi" {}

module "sub_vending" {
  source  = "Azure/avm-ptn-alz-sub-vending/azure"
  version = "0.4.0"

  # Default region for everything the module creates
  location = "westeurope"

  # Subscription
  subscription_alias_enabled = true
  subscription_alias_name    = "sub-contoso-app1-prod"
  subscription_display_name  = "contoso-app1-prod"
  subscription_billing_scope = "/providers/Microsoft.Billing/billingAccounts/1234567/enrollmentAccounts/123456"
  subscription_workload      = "Production"
  subscription_tags = {
    owner       = "app1-team"
    cost_center = "1234"
  }

  # Management group placement (use the ID, not the display name)
  subscription_management_group_association_enabled = true
  subscription_management_group_id                  = "corp"

  # Resource groups
  resource_group_creation_enabled = true
  resource_groups = {
    network = {
      name = "rg-network-prod"
    }
    network_watcher = {
      name     = "NetworkWatcherRG"
      location = "westeurope"
    }
  }

  # Spoke virtual network peered to an existing hub
  virtual_network_enabled = true
  virtual_networks = {
    spoke = {
      name                    = "vnet-app1-prod"
      address_space           = ["10.10.0.0/24"]
      resource_group_key      = "network"
      hub_peering_enabled     = true
      hub_network_resource_id = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-hub/providers/Microsoft.Network/virtualNetworks/vnet-hub"
    }
  }

  # Give the app team access
  role_assignment_enabled = true
  role_assignments = {
    app_team_contributor = {
      principal_id   = "00000000-0000-0000-0000-000000000000"
      definition     = "Contributor"
      principal_type = "Group"
    }
  }
}

output "subscription_id" {
  value = module.sub_vending.subscription_id
}

output "virtual_network_resource_ids" {
  value = module.sub_vending.virtual_network_resource_ids
}
```

A few things I checked in the module's `variables.tf` files and code rather than assuming:

* `location` is the only required input. Virtual networks and resource groups use it unless they set their own `location`.
* `subscription_alias_enabled` defaults to `false`. If you leave it off, the module expects an existing `subscription_id` instead of creating a subscription.
* The billing scope placeholder above is the Enterprise Agreement format from the module's docs. The variable description also lists the MCA (`.../billingProfiles/{billingProfileName}/invoiceSections/{invoiceSectionName}`) and partner (`.../customers/{customerName}`) formats.
* The `resource_group_key` on a virtual network points at a key in `resource_groups`. The variable docs recommend adding a `NetworkWatcherRG` entry so Terraform manages it.
* Outputs include `subscription_id`, `subscription_resource_id`, `resource_group_resource_ids` and `virtual_network_resource_ids`, which is what the workload code in the next stage needs.

{% capture mywarn %}
**Destroy is one-way.** When `subscription_alias_enabled = true`, the module's subscription submodule includes an `azapi_resource_action` named `subscription_cancel` with `when = "destroy"`. It posts to `Microsoft.Subscription/cancel`. Removing a vended subscription's module block, or running `terraform destroy`, plans a subscription cancellation. Read every plan that touches a vended subscription.
{% endcapture %}
{{mywarn}}{: .notice--warning}

## What changed in v0.4.0

The [v0.4.0 release notes](https://github.com/Azure/terraform-azure-avm-ptn-alz-sub-vending/releases/tag/v0.4.0) list two breaking changes. The README of that tag has a new "Breaking changes" section with more. Here is the full set, and who each one affects:

| Change | Who it affects |
| --- | --- |
| Terraform 1.11 or later (was `~> 1.10` in v0.3.4) | Everyone |
| Telemetry now runs through AzAPI as a deployment in the subscription of the active AzAPI provider. The identity needs `Microsoft.Resources/deployments/read`, `write` and `delete` there. Set `enable_telemetry = false` to opt out | Everyone |
| Updating a route table or network security group parent now keeps routes and security rules managed as separate resources (PR [#93](https://github.com/Azure/terraform-azure-avm-ptn-alz-sub-vending/pull/93)) | Anyone using `route_tables` or `network_security_groups` |
| Two child module source suffixes moved | Only people who call a submodule directly |
| Six child modules require `location` | Only people who call those submodules directly |

If you only call the root module, as in the example above, the last two rows do not apply. The README says root callers "do not need to change their source". The README also says the upgrade forgets the old ModTM telemetry resources without destroying them, and recommends backing up state and reading the upgrade plan for unexpected replacements.

For direct callers, the moved sources are:

| Before | After |
| --- | --- |
| `//modules/network-security-group/modules/security-rule` | `//modules/network-security-group-security-rule` |
| `//modules/route-table/modules/route` | `//modules/route-table-route` |

Keep the module block name and instance keys when you change the suffix. The README states the move does not change the state addresses. Here is a route before and after. I validated both against the real tags:

```hcl
# v0.3.4
module "default_route" {
  source  = "Azure/avm-ptn-alz-sub-vending/azure//modules/route-table/modules/route"
  version = "0.3.4"

  name           = "default"
  parent_id      = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-network-prod/providers/Microsoft.Network/routeTables/rt-spoke"
  address_prefix = "0.0.0.0/0"
  next_hop_type  = "Internet"
}

# v0.4.0
module "default_route" {
  source  = "Azure/avm-ptn-alz-sub-vending/azure//modules/route-table-route"
  version = "0.4.0"

  location       = "westeurope" # new
  name           = "default"
  parent_id      = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-network-prod/providers/Microsoft.Network/routeTables/rt-spoke"
  address_prefix = "0.0.0.0/0"
  next_hop_type  = "Internet"
}
```

On the `location` requirement, the release notes say it is needed "including when telemetry is disabled". The code at the v0.4.0 tag is more relaxed. In `route-table-route`, `location` defaults to `null` and a validation rule only rejects `null` when `enable_telemetry` is true. That matches the README ("when `enable_telemetry = false`, you can omit `location`"). What I saw when I tested it:

* no `location` and telemetry on: `terraform validate` passes, but `terraform plan` fails with "The location must not be null when telemetry is enabled."
* no `location` and `enable_telemetry = false`: both pass

So do not rely on `validate` alone to catch it.

## Migrating from lz-vending

This is the part people get stuck on. It depends on which version of `Azure/lz-vending/azurerm` you run today.

**You are on the latest lz-vending (7.x).** The AVM v0.1.0 release notes say to be on the latest version of the previous module and then change only `source` and `version`. They say no state migration is needed. I have not tested that path.

**You are on 4.x.** There is no in-place upgrade. In the open issue [Azure-Landing-Zones#4292](https://github.com/Azure/Azure-Landing-Zones/issues/4292), the reporter was on 4.1.5 and found that going to 5.2.0 plans a recreation. The cause is visible in the module source. In [v4.1.5](https://github.com/Azure/terraform-azurerm-lz-vending/blob/v4.1.5/modules/subscription/main.tf), the subscription alias is an `azurerm_subscription` unless you set `subscription_use_azapi`. From [v5.0.0](https://github.com/Azure/terraform-azurerm-lz-vending/blob/v5.0.0/modules/subscription/main.tf) it is an `azapi_resource`. A different resource type means Terraform sees a new resource. On top of that, 4.1.5 requires AzAPI `~> 1.4` while the AVM module needs `~> 2.12`, so you cannot run both modules in one configuration.

The [v5.0.0 release notes](https://github.com/Azure/terraform-azurerm-lz-vending/releases/tag/v5.0.0) (April 2025) already say not to migrate existing subscriptions. Use the new module for new subscriptions, and for existing ones pass in the subscription ID.

That last option is the supported mode for existing subscriptions. This version adopts a subscription by ID. It manages the display name, tags and management group association without creating an alias:

```hcl
module "sub_vending" {
  source  = "Azure/avm-ptn-alz-sub-vending/azure"
  version = "0.4.0"

  location = "westeurope"

  # Adopt a subscription that already exists instead of creating an alias
  subscription_alias_enabled   = false
  subscription_id              = "00000000-0000-0000-0000-000000000000"
  subscription_update_existing = true
  subscription_display_name    = "contoso-app1-prod"
  subscription_tags = {
    owner = "app1-team"
  }

  subscription_management_group_association_enabled = true
  subscription_management_group_id                  = "corp"
}
```

{% capture mywarn2 %}
**Do not copy a state-removal recipe from the internet.** In that issue the maintainers first posted a `terraform state rm` sequence, then corrected it and told the reporter not to run it as written. The follow-up says it missed `azapi_resource_action.subscription_cancel`, which in 4.1.5 is only created when both `subscription_alias_enabled` and `subscription_use_azapi` are true, and can attempt a subscription cancellation if it stays in state while the legacy module is removed. As of December 14, 2026 the issue is still open. The maintainers say they have not validated a complete migration, and the reporter, who also manages resource groups and virtual networks, hit AzAPI v1 to v2 state decoding errors. They also point out that `init -upgrade` does not map legacy resource addresses to the new module layout, and that matching the module name and subscription ID does not transfer the network resources.
{% endcapture %}
{{mywarn2}}{: .notice--warning}

For that reason I am not recommending `terraform state mv` or `moved` blocks between the two modules. Nothing in the sources I read supports them across the legacy and AVM modules. If you have to migrate a 4.x subscription that also owns networks, my plan would be:

1. Take a state backup and list what the legacy module owns with `terraform state list` (read-only).
2. Rehearse in a non-production subscription first.
3. Never apply a plan that deletes or replaces a cancel action, or destroys networking or role assignments you did not expect.
4. Follow the issue for a validated procedure.

## Preflight validation in azurerm 5.0

The vending module is built on AzAPI and does not use the azurerm provider, so this does not apply to it. It matters for the next stage: the azurerm code your workload teams deploy into the vended subscription.

[azurerm 5.0](https://github.com/hashicorp/terraform-provider-azurerm/releases/tag/v5.0.0) (July 27, 2026) added an opt-in plan-time check. With `preflight_enabled`, the provider sends the payload it would use on create and update to the Azure Deployments Validation API during `terraform plan`. The [provider guide](https://github.com/hashicorp/terraform-provider-azurerm/blob/v5.16.0/website/docs/guides/preflight_validation.html.markdown) says this can surface configuration errors, including ones raised by Azure Policy assignments, at plan time instead of apply time.

```hcl
provider "azurerm" {
  # The subscription the vending module created or adopted
  subscription_id = "00000000-0000-0000-0000-000000000000"

  features {
    enhanced_validation {
      preflight_enabled           = true
      preflight_location_fallback = "westeurope"
    }
  }
}

resource "azurerm_resource_group" "app" {
  name     = "rg-app1-prod"
  location = "westeurope"
}

resource "azurerm_service_plan" "app" {
  name                = "asp-app1-prod"
  resource_group_name = azurerm_resource_group.app.name
  location            = azurerm_resource_group.app.location
  os_type             = "Linux"
  sku_name            = "P1v3"
}
```

You can also turn it on with the `ARM_PROVIDER_ENHANCED_VALIDATION_PREFLIGHT_ENABLED` environment variable. The limits are worth knowing before you count on it:

* It is off by default, needs valid credentials at plan time, and calls Azure's API during the plan.
* As of provider 5.16.0 only five resources support it: `azurerm_eventgrid_namespace`, `azurerm_managed_redis`, `azurerm_service_plan`, `azurerm_dashboard_grafana` and `azurerm_nginx_deployment`. Other resources are skipped.
* Values that are only known after apply are sent as empty, so some errors still appear at apply time. The provider docs call it "best effort".
* Quota: the dedicated guide says it does not verify dependent resources, quota, or globally unique names. The 5.0 upgrade guide, in its list of what preflight can surface, mentions quota breaches. The two pages disagree, so I would not count on quota checks.

I validated the snippet above with `terraform validate`. I did not run a plan against Azure, so I can't show you a real preflight error. My reasoning, not a tested result: a vended subscription sits under a management group with inherited policy, which is exactly where an early policy error at plan time would help the workload team.

## Wrap-up

* Subscription vending as code makes a request into a reviewable pull request. `avm-ptn-alz-sub-vending` is the maintained module for it.
* It is 0.x. Pin the exact version and read the release notes and the README's "Breaking changes" section before each bump.
* v0.4.0 needs Terraform 1.11, changes telemetry permissions, and only breaks direct submodule callers on sources and `location`.
* If you are on lz-vending 7.x, the AVM switch is a source and version change. If you are on 4.x, there is no validated migration yet, so adopt by ID for new work and do not improvise state surgery on a subscription you care about.
* Preflight in azurerm 5.x is a useful but narrow addition for the workload stage, not for the vending module.

## Sources

* [Subscription vending - Cloud Adoption Framework](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-area/subscription-vending)
* [avm-ptn-alz-sub-vending on the Terraform Registry (0.4.0)](https://registry.terraform.io/modules/Azure/avm-ptn-alz-sub-vending/azure/0.4.0)
* [Module repository, README, variables and examples at v0.4.0](https://github.com/Azure/terraform-azure-avm-ptn-alz-sub-vending/tree/v0.4.0)
* [v0.4.0 release notes](https://github.com/Azure/terraform-azure-avm-ptn-alz-sub-vending/releases/tag/v0.4.0) and [v0.1.0 release notes](https://github.com/Azure/terraform-azure-avm-ptn-alz-sub-vending/releases/tag/v0.1.0)
* [Azure-Landing-Zones issue #4292](https://github.com/Azure/Azure-Landing-Zones/issues/4292)
* [terraform-azurerm-lz-vending v5.0.0 release notes](https://github.com/Azure/terraform-azurerm-lz-vending/releases/tag/v5.0.0) and [v4.1.5 subscription module](https://github.com/Azure/terraform-azurerm-lz-vending/blob/v4.1.5/modules/subscription/main.tf)
* [azurerm provider: Preflight Validation guide](https://github.com/hashicorp/terraform-provider-azurerm/blob/v5.16.0/website/docs/guides/preflight_validation.html.markdown), [5.0 upgrade guide](https://github.com/hashicorp/terraform-provider-azurerm/blob/v5.16.0/website/docs/guides/5.0-upgrade-guide.html.markdown) and [features block](https://github.com/hashicorp/terraform-provider-azurerm/blob/v5.16.0/website/docs/guides/features-block.html.markdown)
