<!-- BEGIN_TF_DOCS -->
# wanted-cloud/terraform-azure-container-app

Terraform building block managing Azure Container App and its related resources.

## Table of contents

- [Requirements](#requirements)
- [Providers](#providers)
- [Variables](#inputs)
- [Outputs](#outputs)
- [Resources](#resources)
- [Usage](#usage)
- [Contributing](#contributing)

## Requirements

The following requirements are needed by this module:

- <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) (>= 1.11)

- <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) (5.7.0)

## Providers

The following providers are used by this module:

- <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) (5.7.0)

## Required Inputs

The following input variables are required:

### <a name="input_container"></a> [container](#input\_container)

Description: One or more container blocks.

Type:

```hcl
list(object({
    name              = string
    image             = string
    cpu               = number
    memory            = string
    args              = optional(list(string), [])
    command           = optional(list(string), [])
    ephemeral_storage = optional(string, "")

    env = optional(list(object({
      name        = string
      secret_name = optional(string, "")
      value       = optional(string, "")
    })), [])

    liveness_probe = optional(object({
      failure_count_threshold = optional(number, 3)
      initial_delay           = optional(number, 1)
      interval_seconds        = optional(number, 10)
      path                    = optional(string, "/")
      port                    = number
      timeout                 = optional(number, 1)
      transport               = string
      host                    = optional(string, "")

      header = optional(list(object({
        name  = string
        value = string
      })), [])
    }), null)

    readiness_probe = optional(object({
      failure_count_threshold = optional(number, 3)
      initial_delay           = optional(number, 0)
      interval_seconds        = optional(number, 10)
      path                    = optional(string, "/")
      port                    = number
      success_count_threshold = optional(number, 3)
      timeout                 = optional(number, 1)
      transport               = string
      host                    = optional(string, "")

      header = optional(list(object({
        name  = string
        value = string
      })), [])
    }), null)

    startup_probe = optional(object({
      failure_count_threshold = optional(number, 3)
      initial_delay           = optional(number, 0)
      interval_seconds        = optional(number, 10)
      path                    = optional(string, "/")
      port                    = number
      timeout                 = optional(number, 1)
      transport               = string
      host                    = optional(string, "")

      header = optional(list(object({
        name  = string
        value = string
      })), [])
    }), null)

    volume_mounts = optional(list(object({
      name     = string
      path     = string
      sub_path = optional(string, "")
    })), [])
  }))
```

### <a name="input_container_app_environment_id"></a> [container\_app\_environment\_id](#input\_container\_app\_environment\_id)

Description: The ID of the Container App Environment within which this Container App should exist.

Type: `string`

### <a name="input_environment_name"></a> [environment\_name](#input\_environment\_name)

Description: Name of the Container App Environment.

Type: `string`

### <a name="input_name"></a> [name](#input\_name)

Description: Name of the Azure Container App.

Type: `string`

### <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name)

Description: Name of the resource group in which the Azure Container App will be created.

Type: `string`

## Optional Inputs

The following input variables are optional (have default values):

### <a name="input_azure_queue_scale_rule"></a> [azure\_queue\_scale\_rule](#input\_azure\_queue\_scale\_rule)

Description: One or more azure\_queue\_scale\_rule blocks.

Type:

```hcl
list(object({
    name         = string
    queue_name   = string
    queue_length = number

    authentication = list(object({
      secret_name       = string
      trigger_parameter = string
    }))
  }))
```

Default: `[]`

### <a name="input_custom_scale_rule"></a> [custom\_scale\_rule](#input\_custom\_scale\_rule)

Description: One or more custom\_scale\_rule blocks.

Type:

```hcl
list(object({
    name             = string
    custom_rule_type = string
    metadata         = map(string)

    authentication = optional(list(object({
      secret_name       = string
      trigger_parameter = string
    })), [])
  }))
```

Default: `[]`

### <a name="input_dapr"></a> [dapr](#input\_dapr)

Description: A dapr block for Dapr configuration.

Type:

```hcl
object({
    app_id       = string
    app_port     = optional(number, null)
    app_protocol = optional(string, "http")
  })
```

Default: `null`

### <a name="input_environment_resource_group_name"></a> [environment\_resource\_group\_name](#input\_environment\_resource\_group\_name)

Description: Name of the resource group containing the Container App Environment. If not specified, uses the same resource group as the Container App.

Type: `string`

Default: `""`

### <a name="input_http_scale_rule"></a> [http\_scale\_rule](#input\_http\_scale\_rule)

Description: One or more http\_scale\_rule blocks.

Type:

```hcl
list(object({
    name                = string
    concurrent_requests = number

    authentication = optional(list(object({
      secret_name       = string
      trigger_parameter = string
    })), [])
  }))
```

Default: `[]`

### <a name="input_identity"></a> [identity](#input\_identity)

Description: An identity block for managed identity configuration.

Type:

```hcl
object({
    type         = string
    identity_ids = optional(list(string), [])
  })
```

Default: `null`

### <a name="input_ingress"></a> [ingress](#input\_ingress)

Description: An ingress block for traffic routing.

Type:

```hcl
object({
    allow_insecure_connections = optional(bool, false)
    external_enabled           = optional(bool, false)
    target_port                = number
    exposed_port               = optional(number, null)
    transport                  = optional(string, "auto")
    client_certificate_mode    = optional(string, "")

    cors = optional(object({
      allowed_origins           = list(string)
      allow_credentials_enabled = optional(bool, false)
      allowed_headers           = optional(list(string), [])
      allowed_methods           = optional(list(string), [])
      exposed_headers           = optional(list(string), [])
      max_age_in_seconds        = optional(number, 0)
    }), null)

    ip_security_restriction = optional(list(object({
      action           = string
      description      = optional(string, "")
      ip_address_range = string
      name             = string
    })), [])

    traffic_weight = list(object({
      label           = optional(string, "")
      latest_revision = optional(bool, false)
      revision_suffix = optional(string, "")
      percentage      = number
    }))
  })
```

Default: `null`

### <a name="input_init_container"></a> [init\_container](#input\_init\_container)

Description: The definition of an init container that is part of the group.

Type:

```hcl
list(object({
    name              = string
    image             = string
    cpu               = optional(number, 0.25)
    memory            = optional(string, "0.5Gi")
    args              = optional(list(string), [])
    command           = optional(list(string), [])
    ephemeral_storage = optional(string, "")

    env = optional(list(object({
      name        = string
      secret_name = optional(string, "")
      value       = optional(string, "")
    })), [])

    volume_mounts = optional(list(object({
      name     = string
      path     = string
      sub_path = optional(string, "")
    })), [])
  }))
```

Default: `[]`

### <a name="input_location"></a> [location](#input\_location)

Description: Location of the Azure Container App.

Type: `string`

Default: `""`

### <a name="input_max_inactive_revisions"></a> [max\_inactive\_revisions](#input\_max\_inactive\_revisions)

Description: The maximum of inactive revisions allowed for this Container App.

Type: `number`

Default: `10`

### <a name="input_max_replicas"></a> [max\_replicas](#input\_max\_replicas)

Description: The maximum number of replicas for this container.

Type: `number`

Default: `1`

### <a name="input_metadata"></a> [metadata](#input\_metadata)

Description: Metadata definitions for the module, this is optional construct allowing override of the module defaults defintions of validation expressions, error messages, resource timeouts and default tags.

Type:

```hcl
object({
    resource_timeouts = optional(
      map(
        object({
          create = optional(string, "30m")
          read   = optional(string, "5m")
          update = optional(string, "30m")
          delete = optional(string, "30m")
        })
      ), {}
    )
    tags                     = optional(map(string), {})
    validator_error_messages = optional(map(string), {})
    validator_expressions    = optional(map(string), {})
  })
```

Default: `{}`

### <a name="input_min_replicas"></a> [min\_replicas](#input\_min\_replicas)

Description: The minimum number of replicas for this container.

Type: `number`

Default: `1`

### <a name="input_registry"></a> [registry](#input\_registry)

Description: Registry blocks for container registries.

Type:

```hcl
list(object({
    server               = string
    identity             = optional(string, "")
    password_secret_name = optional(string, "")
    username             = optional(string, "")
  }))
```

Default: `[]`

### <a name="input_revision_mode"></a> [revision\_mode](#input\_revision\_mode)

Description: The revisions operational mode for the Container App. Possible values are Single and Multiple.

Type: `string`

Default: `"Single"`

### <a name="input_revision_suffix"></a> [revision\_suffix](#input\_revision\_suffix)

Description: The suffix for the revision.

Type: `string`

Default: `""`

### <a name="input_secret"></a> [secret](#input\_secret)

Description: One or more secret blocks.

Type:

```hcl
list(object({
    name                = string
    identity            = optional(string, "")
    key_vault_secret_id = optional(string, "")
    value               = optional(string, "")
  }))
```

Default: `[]`

### <a name="input_tags"></a> [tags](#input\_tags)

Description: A map of tags to assign to the resource.

Type: `map(string)`

Default: `{}`

### <a name="input_tcp_scale_rule"></a> [tcp\_scale\_rule](#input\_tcp\_scale\_rule)

Description: One or more tcp\_scale\_rule blocks.

Type:

```hcl
list(object({
    name                = string
    concurrent_requests = number

    authentication = optional(list(object({
      secret_name       = string
      trigger_parameter = string
    })), [])
  }))
```

Default: `[]`

### <a name="input_termination_grace_period_seconds"></a> [termination\_grace\_period\_seconds](#input\_termination\_grace\_period\_seconds)

Description: The time in seconds after the container is sent the termination signal before the process if forcibly killed.

Type: `number`

Default: `30`

### <a name="input_volume"></a> [volume](#input\_volume)

Description: A volume block.

Type:

```hcl
list(object({
    name          = string
    storage_name  = optional(string, "")
    storage_type  = optional(string, "EmptyDir")
    mount_options = optional(string, "")
  }))
```

Default: `[]`

### <a name="input_workload_profile_name"></a> [workload\_profile\_name](#input\_workload\_profile\_name)

Description: The name of the Workload Profile in the Container App Environment to place this Container App.

Type: `string`

Default: `""`

## Outputs

The following outputs are exported:

### <a name="output_container_app_id"></a> [container\_app\_id](#output\_container\_app\_id)

Description: n/a

## Resources

The following resources are used by this module:

- [azurerm_container_app.this](https://registry.terraform.io/providers/hashicorp/azurerm/5.7.0/docs/resources/container_app) (resource)
- [azurerm_container_app_environment.this](https://registry.terraform.io/providers/hashicorp/azurerm/5.7.0/docs/data-sources/container_app_environment) (data source)
- [azurerm_resource_group.this](https://registry.terraform.io/providers/hashicorp/azurerm/5.7.0/docs/data-sources/resource_group) (data source)

## Usage

> For more detailed examples navigate to `examples` folder of this repository.

Module was also published via Terraform Registry and can be used as a module from the registry.

```hcl
module "example" {
  source  = "wanted-cloud/..."
  version = "x.y.z"
}
```

### Basic usage example

The minimal usage for the module is as follows:

```hcl
resource "azurerm_resource_group" "this" {
  name     = "rg-container-app-example"
  location = "West Europe"
}

resource "azurerm_log_analytics_workspace" "this" {
  name                = "law-example"
  location            = azurerm_resource_group.this.location
  resource_group_name = azurerm_resource_group.this.name
  sku                 = "PerGB2018"
  retention_in_days   = 30

  depends_on = [azurerm_resource_group.this]
}

resource "azurerm_container_app_environment" "this" {
  name                       = "cae-example"
  location                   = azurerm_resource_group.this.location
  resource_group_name        = azurerm_resource_group.this.name
  log_analytics_workspace_id = azurerm_log_analytics_workspace.this.id

  depends_on = [azurerm_resource_group.this, azurerm_log_analytics_workspace.this]
}

module "container_app" {
  depends_on = [azurerm_container_app_environment.this]
  source = "../.."

  name                         = "ca-example"
  resource_group_name          = azurerm_resource_group.this.name
  container_app_environment_id = azurerm_container_app_environment.this.id
  environment_name             = azurerm_container_app_environment.this.name 

  container = [
    {
      name   = "hello-world"
      image  = "mcr.microsoft.com/azuredocs/containerapps-helloworld:latest"
      cpu    = 0.25
      memory = "0.5Gi"
    }
  ]

  tags = {
    Environment = "Basic"
    ManagedBy   = "Terraform"
  }
}
```
## Contributing

_Contributions are welcomed and must follow [Code of Conduct](https://github.com/wanted-cloud/.github?tab=coc-ov-file) and common [Contributions guidelines](https://github.com/wanted-cloud/.github/blob/main/docs/CONTRIBUTING.md)._

> If you'd like to report security issue please follow [security guidelines](https://github.com/wanted-cloud/.github?tab=security-ov-file).
---
<sup><sub>_2025 &copy; All rights reserved - WANTED.solutions s.r.o._</sub></sup>
<!-- END_TF_DOCS -->