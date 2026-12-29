---
description: "This article demonstrates how to use Terraform to upload a local PowerShell module to an Azure Storage Account and importing it to an Automation Account…"
layout: single
title: "Terraform - Uploading a local PowerShell module to an Azure Automation account"
seo_title: "Terraform: Upload a PowerShell Module to Azure Automation"
excerpt: "This article demonstrates how to use Terraform to upload a local PowerShell module to an Azure Storage Account and importing it to an Automation Account using a temporary secret link"
permalink:
tags:
- azure
- terraform
- powershell
- devops
- automation
published: true
comments: true
header:
  teaserlogo:
  teaser: ''
  image: images/headers/mountain01_1920x500.webp
  caption:
gallery:
  - image_path: ''
    url: ''
    title: ''
toc: true
toc_label: "Table of content"
toc_sticky: true
toc_icon: "terminal"
last_modified_at: 2026-11-06
---

{% capture mynote%}
**Test environment** Ubuntu 20.04, Terraform v0.12.28, provider.azurerm v2.18.0
{% endcapture %}
{{mynote}}{: .notice--info}

{% capture myupdate %}
**Update 2026/11:** This walkthrough targets Terraform v0.12.28 and azurerm v2.18.0 (see the test environment note above). The sample below is the original 2020 code. I have not re-tested it on current Terraform or azurerm. Pin provider versions with a [`required_providers`](https://developer.hashicorp.com/terraform/language/providers/requirements) block. Current docs for the URI import pattern: [`azurerm_automation_module`](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/automation_module). For PowerShell 7.2 modules use [`azurerm_automation_powershell72_module`](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/automation_powershell72_module). For Python 3 packages use [`azurerm_automation_python3_package`](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/automation_python3_package). On 2026-11-06 the Terraform Registry listed azurerm **5.13.0** as latest ([release](https://github.com/hashicorp/terraform-provider-azurerm/releases/tag/v5.13.0)).
{% endcapture %}
{{myupdate}}{: .notice--info}


Azure Automation runbooks are a convenient way to run code in the cloud or on-premises (using Hybrid workers). You create a runbook, create a webhook and your code can be pretty much triggered by any event or system.

I had a scenario where some of my runbooks were using a custom PowerShell module that was not publicly available.

This short article documents my approach.

While developing some terraform configuration I noticed the `azurerm` provider did not offer a way to upload a PowerShell module into the Automation account. You can only provide a `Uri` of a module location,... meaning they expect you make it available somewhere to be picked up. This applies to other tool offerings (ARM, API, ...).

However, if you use the Azure Portal, you have the option to upload your module as a zip file. Looks like Microsoft provide a Storage Account in the back end, generate a link and pass it over to Azure Automation to import the file.

This is what you would see in the portal after submitting your file:

![azure automation account upload module in portal](../../images/2020/2020-08-02/azure_automation_account-upload_module_in_portal.png){: loading="lazy" decoding="async" width="655" height="160"}

## Uploading a PSModule to a Storage Account with Terraform

I used Terraform to replicate the Azure Portal functionality in the following scenario:

1. Create a Storage Account
2. Create a Blob container
3. Upload the file
4. Create a SAS key (valid for 180 seconds in my case)
5. Provide the link to Azure Automation Account to import the module.

Here is the whole workflow, including the dependencies.

![azure automation account upload module flow](../../images/2020/2020-08-02/azure_automation_account-upload_module-flow.png){: loading="lazy" decoding="async" width="584" height="744"}


## azurerm_automation_module Terraform resource

As you can see [in the hashicorp documentation](https://www.terraform.io/docs/providers/azurerm/r/automation_module.html), the terraform resource `azurerm_automation_module` only provides a `uri` parameter for module to import.

```hcl
resource "azurerm_automation_module" "mymodule" {
  name                    = "mymodule"
  resource_group_name     = azurerm_resource_group.example.name
  automation_account_name = azurerm_automation_account.example.name

  module_link {
    uri = "https://somewhere/mymodule.1.0.0.zip"
  }
}
```

## Code

*Show me the code already! Jump to [the Download section](#download)*

In the following I'm using Terraform and the azurerm provider to create the resources needed. Nothing very complicated but a few requirements to be aware of.

### Requirements
#### Authentication

For the authentication to Azure I'm using a Service Principal Name (SPN) which has the appropriate permissions to go and do things on my Subscription.

As an example, you can create an SPN and grant it "Contributor" permissions using the following Az Cli commands:

```bash
az ad sp create-for-rbac --role="Contributor" --scopes="/subscriptions/<subID>"
```

The output will look like this

```text
{
  "appId": "<Secret Stuff>",         # client_id
  "displayName": "azure-cli-2019-05-26-21-21-54",
  "name": "http://azure-cli-2019-05-26-21-21-54",
  "password": "<Secret Stuff>",      # client_secret
  "tenant": "<Secret Stuff>"         # tenant_id
}
```

#### Create the secrets.tfvars.json file

From the previous output, I'm creating a file called `secrets.tfvars.json`.
This file will be passed to Terraform at runtime.

```json
{
  "appId": "<spn app id>",
  "password": "<spn password>",
  "tenant": "<tenant id>",
  "subscription_id": "<sub id>"
}
```

If you intend to run terraform in a CI/CD system, you might choose to store these values in a Vault, pull them at runtime and [set environment variables recognized by Terraform](https://www.terraform.io/docs/providers/azurerm/index.html#authenticating-to-azure).

### Usage

Once the requirements described above are in place, we can proceed with the following commands:

```bash
# Navigate to directory containing the configurations

# Initial configuration/get dependencies
terraform init

# Plan and Apply our changes
terraform plan -var-file "secrets.tfvars.json" -out automation.tfplan
terraform apply "automation.tfplan"

# Destroying the resources
terraform plan -var-file "secrets.tfvars.json" -out automation.tfplan -destroy
terraform apply "automation.tfplan"
```

#### terraform plan

![azure automation account upload module terraform plan2](../../images/2020/2020-08-02/azure_automation_account-upload_module-terraform_plan2.png){: loading="lazy" decoding="async" width="590" height="1262"}

#### terraform apply

![azure automation account upload module terraform apply](../../images/2020/2020-08-02/azure_automation_account-upload_module-terraform_apply.png){: loading="lazy" decoding="async" width="596" height="831"}



## Download

The code is available [on Github](https://github.com/lazywinadmin/terraform/tree/master/azure/automationaccount/upload_psmodule) on my `terraform` repository.

## Resources

- [Terraform -  Authenticating to Azure](https://www.terraform.io/docs/providers/azurerm/index.html#authenticating-to-azure)
- [Terraform -  azurerm_automation_module resource](https://www.terraform.io/docs/providers/azurerm/r/automation_module.html)
- [Microsoft - Management API - Automation/Module](https://docs.microsoft.com/en-us/rest/api/automation/module/createorupdate#contentlink)

## Related posts

- [PowerShell/Azure - Update App Service Access Restriction IP Rules]({% post_url 2020/2020-07-05-azure_appservice_restrictions_iprules %})
- [Host a remote MCP server on Azure Container Apps for Microsoft Foundry agents]({% post_url 2026/2026-09-15-azure-mcp-remote-aca-foundry %})
