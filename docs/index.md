---
page_title: "Provider: ALZ"
subcategory: ""
description: |-
  Use the Azure Landing Zones (ALZ) provider to generate data to allow you to easily provision your ALZ configuration.
  You must configure the provider with the proper credentials before you can use it.

  This provider has been designed to work with the [ALZ Terraform module](https://registry.terraform.io/modules/Azure/avm-ptn-alz/azurerm/latest).
  We suggest that you consume this provider from within the module, rather than directly in your Terraform configuration.
---

# ALZ

Use the Azure Landing Zones (ALZ) provider to generate data to allow you to simplify provisioning of your ALZ configuration.
Its principal use is to generate data to deploy resources with the [AzApi](https://github.com/Azure/terraform-provider-azapi) provider.

Use the navigation to the left to read about the available resources.

~> **Important** This provider has been designed to work with the [ALZ Terraform module](https://registry.terraform.io/modules/Azure/avm-ptn-alz/azurerm/latest). We suggest that you consume this provider from within the module, rather than directly in your Terraform configuration.

~> **Important** Make sure to add `.alzlib` to your `.gitignore` file to avoid committing the downloaded ALZ library to your repository.

## Example Usage

```terraform
provider "alz" {
  library_references = [
    {
      path = "platform/alz"
      ref  = "2024.07.5"
    },
    {
      custom_url = "${path.root}/lib"
    }
  ]
}
```

## Authentication and Configuration

Configuration for the ALZ provider can be derived from several sources, which are applied in the following order:

1. Parameters in the provider configuration
1. Environment variables

## Versions

For production use, you should constrain the acceptable provider versions via configuration, to ensure that new versions with breaking changes will not be automatically installed by `terraform init` in the future:

```terraform
terraform {
  required_providers {
    alz = {
      source  = "azure/alz"
      version = "<version>" # change this to your desired version, https://www.terraform.io/language/expressions/version-constraints
    }
  }
}
```

As this provider is still at version zero, you should constrain the acceptable provider versions on the minor version.

## Azure Landing Zones Library

The provider will download the Azure Landing Zones Library from the [Azure Landing Zones Library GitHub repository](https://github.com/Azure/Azure-Landing-Zones-Library).
The asserts are in the `platform/alz` directory and are version tagged in order to provide a consistent experience.
Within the library are the following types of asserts:

- **policy definitions** - These are the policy definitions that are used to enforce the policies in the Azure Policy service.
- **policy assignments** - These are the policy assignments that are used to assign the policy definitions to the appropriate scope.
- **policy set definitions** - These are the policy set definitions that are used to group policy definitions together.
- **role definitions** - These are the role definitions that are used to define the roles in the Azure Role-Based Access Control (RBAC) service.
- **archetype definitions** - These group together the policy definitions, policy assignments, policy set definitions, and role definitions that and can be assigned to a management group.
- **archetype overrides** - These create new archetypes based off an existing archetype.
- **architecture definitions** - These files represent a deployed management group hierarchy, with the associated archetypes.

~> **Important** If the provider does not have access to download the library, please download separately and use the `library_references` to specify a local directory.

For more information please visit the [library documentation site](https://azure.github.io/Azure-Landing-Zones-Library/).

## Built-In Policy Definition Cache

The provider can use a local gzipped cache file to avoid fetching built-in Azure policy and policy set definitions from Azure on every run. This is configured via the `cache_file_name` (path to a `.gz` file) and `cache_file_save_enabled` (whether to (re)write the file after each `alz_architecture` data source has been read) options.

With `cache_file_save_enabled = true`, the provider writes the built-in definitions that the `alz_architecture` data sources loaded, from the cache file or from Azure. If the file does not exist yet, the first run fetches the definitions from Azure and creates it. The file then only contains the definitions used by this provider configuration, so give each provider configuration (each `provider "alz"` block) its own cache file.

Next to the cache file, the provider saves `<cache_file_name>.meta.json`, which records the libraries the cache was saved for: the `library_references` (ALZ Library references by path and tag, other libraries by the content of their JSON and YAML files) and `library_overwrite_enabled`. The provider does not load a cache file that it saved for other libraries, for example after you update `library_references` or change your local library. With `cache_file_save_enabled = true`, such a run fetches the definitions from Azure and saves a new cache file. Cache files without a `.meta.json` file, such as those created by `alzlibtool`, are always loaded, so if you keep the cache file between CI/CD runs, keep the `.meta.json` file with it.

~> **Important** Using a cache means the provider will not see hotfixes, new minor versions, or any other updates to built-in policy definitions until the cache file is refreshed. Policy assignments MUST allow patch version updates in their version constraints (e.g. `1.0.*`), and MAY allow minor version updates (e.g. `1.*.*`). Therefore the cache file should be regenerated regularly to ensure no miscalculation for the policy role assignments. Delete the cache file (for example by rotating the key of your CI/CD cache) and run with `cache_file_save_enabled = true`, or recreate the file with `alzlibtool`.

### Creating the Cache File

To create the initial cache, use [`alzlibtool`](https://github.com/Azure/alzlib/releases/latest) v0.32.4 or later, which matches the library processing of this provider.
Use `alzlibtool cache create --help` to see all options, but the most important one is whether to include all built-in policy definitions or only the ones that are referenced by the library.

```bash
# Create cache with ALL built-in policy definitions (takes much longer to run and results in a larger cache file)
alzlibtool cache create --output alzlib-cache.json.gz

# Create cache with only the built-in policy definitions that are referenced by the library (much faster to run and results in a smaller cache file)
alzlibtool cache create --library platform/alz@2026.10.0 --architecture alz --output alzlib-cache.json.gz
```

The `--library` flag accepts either a local path (e.g. `./lib`) or an ALZ Library reference in the form `<path>@<ref>` (e.g. `platform/alz@2026.10.0`), and library dependencies are fetched automatically.
To match a provider configuration with several `library_references`, specify `--library` once for each reference, in the same order.
If you set `library_overwrite_enabled = true`, also add `--library-overwrite-enabled` so that the cache is built from the same library assets as the provider uses:

```bash
alzlibtool cache create \
  --library platform/alz@2026.10.0 \
  --library ./lib \
  --library-overwrite-enabled \
  --architecture alz_custom \
  --output alzlib-cache.json.gz
```

-> **Note** Prefer creating the cache with `--library` and `--architecture`. In some Azure regions, the API that lists the versions of a built-in policy definition can return no versions for Resource Provider mode definitions (e.g. `Microsoft.Kubernetes.Data`). The cache of all built-in policy definitions then only contains the latest version of those definitions. Definitions that are not found in the cache are fetched from Azure.

~> **Important** If you created a cache with `--library` and `--architecture` using alzlibtool v0.32.3 or earlier, recreate it, and do not seed the new cache from it with `--from-cache`. Such a cache only contains the definition version that alzlibtool selected for each policy assignment. For a version range such as `1.*.*-preview`, earlier versions of alzlibtool could select a later version without the `-preview` suffix, which the provider would then use to calculate the policy role assignments.

<!-- schema generated by tfplugindocs -->
## Schema

### Required

- `library_references` (Attributes List) A list of references to the [ALZ library](https://aka.ms/alz/library) to use. Each reference should either contain the `path` (e.g. `platform/alz`) and the `ref` (e.g. `2024.03.5`), or a `custom_url` to be supplied to go-getter. (see [below for nested schema](#nestedatt--library_references))

### Optional

- `auxiliary_tenant_ids` (List of String) List of auxiliary Tenant IDs required for multi-tenancy and cross-tenant scenarios. This can also be sourced from the `ARM_AUXILIARY_TENANT_IDS` Environment Variable.
- `cache_file_name` (String) Path to a gzipped cache file (must end in `.gz`) containing built-in policy and policy set definitions. When set, the provider will load the cache from this file (if it exists) so that built-in definitions do not need to be fetched from Azure. Use `cache_file_save_enabled` to (re)write the cache file with the definitions loaded by the `alz_architecture` data sources. Caches should be regularly updated to ensure no miscalculation for the policy role assignments, as new minor or patch versions of built-in policy definitions may be released.
- `cache_file_save_enabled` (Boolean) Whether to (re)write the cache file specified by `cache_file_name` after each successful read of an `alz_architecture` data source. When `true`, the built-in policy and policy set definitions loaded by the read, from the cache file or from Azure, are exported and saved to the file. A file with the suffix `.meta.json` is saved next to it to record the libraries the cache was saved for; the provider does not load a cache file that it saved for other libraries. A failure to save the file is reported as a warning. Defaults to `false`. Has no effect when `cache_file_name` is not set.
- `client_certificate` (String) A base64-encoded PKCS#12 bundle to be used as the client certificate for authentication. This can also be sourced from the `ARM_CLIENT_CERTIFICATE` environment variable.
- `client_certificate_password` (String) The password associated with the Client Certificate. This can also be sourced from the `ARM_CLIENT_CERTIFICATE_PASSWORD` Environment Variable.
- `client_certificate_path` (String) The path to the Client Certificate associated with the Service Principal which should be used. This can also be sourced from the `ARM_CLIENT_CERTIFICATE_PATH` Environment Variable.
- `client_id` (String) The Client ID which should be used. This can also be sourced from the `ARM_CLIENT_ID`, `AZURE_CLIENT_ID` Environment Variable.
- `client_id_file_path` (String) The path to a file containing the Client ID which should be used. This can also be sourced from the `ARM_CLIENT_ID_FILE_PATH` Environment Variable.
- `client_secret` (String) The Client Secret which should be used. This can also be sourced from the `ARM_CLIENT_SECRET` Environment Variable.
- `client_secret_file_path` (String) The path to a file containing the Client Secret which should be used. For use When authenticating as a Service Principal using a Client Secret. This can also be sourced from the `ARM_CLIENT_SECRET_FILE_PATH` Environment Variable.
- `endpoint` (Attributes List) The Azure API Endpoint Configuration. This block is required when `environment` is set to `custom` and allows configuring the provider for sovereign clouds or custom Azure environments. (see [below for nested schema](#nestedatt--endpoint))
- `environment` (String) The Cloud Environment which should be used. Possible values are `public`, `usgovernment`, `china` and `custom`. Defaults to `public`. When set to `custom`, the `endpoint` configuration block must be provided. This can also be sourced from the `ARM_ENVIRONMENT` or `AZURE_ENVIRONMENT` Environment Variables.
- `library_fetch_dependencies` (Boolean) Whether to automatically fetch dependencies for the library. This option reads the `alz_library_metadata.json` file in any supplied library and will recursively download dependent libraries. Default is `true`.
- `library_overwrite_enabled` (Boolean) Whether a library may redefine assets with the same name that were supplied by a library processed before it. Libraries are processed in the order of `library_references`, with the dependencies of a library processed before the library itself. When `true`, the library processed last wins: policy assignments, role definitions, archetypes, architectures and policy default values are replaced in full, they are not merged field by field; policy definitions and policy set definitions are replaced per version, so a redefined version replaces the earlier one and other versions are kept. Duplicate archetype override names, and changing a policy (set) definition between versioned and versionless, remain errors. When `false`, redefining an existing asset is an error, except that a new version of an existing policy (set) definition is added alongside the existing versions. Default is `false`.
- `non_compliance_message_substitution_settings` (Attributes) Global settings for non-compliance message placeholder substitutions. These control how placeholders in non-compliance messages are resolved based on the enforcement mode of policy assignments. (see [below for nested schema](#nestedatt--non_compliance_message_substitution_settings))
- `oidc_azure_service_connection_id` (String) The Azure Pipelines Service Connection ID to use for authentication. This can also be sourced from the `ARM_ADO_PIPELINE_SERVICE_CONNECTION_ID`, `ARM_OIDC_AZURE_SERVICE_CONNECTION_ID`, or `AZURESUBSCRIPTION_SERVICE_CONNECTION_ID` Environment Variables.
- `oidc_request_token` (String) The bearer token for the request to the OIDC provider. This can also be sourced from the `ARM_OIDC_REQUEST_TOKEN`, `ACTIONS_ID_TOKEN_REQUEST_TOKEN`, or `SYSTEM_ACCESSTOKEN` Environment Variables.
- `oidc_request_url` (String) The URL for the OIDC provider from which to request an ID token. This can also be sourced from the `ARM_OIDC_REQUEST_URL`, `ACTIONS_ID_TOKEN_REQUEST_URL`, or `SYSTEM_OIDCREQUESTURI` Environment Variables.
- `oidc_token` (String) The ID token when authenticating using OpenID Connect (OIDC). This can also be sourced from the `ARM_OIDC_TOKEN` environment Variable.
- `oidc_token_file_path` (String) The path to a file containing an ID token when authenticating using OpenID Connect (OIDC). This can also be sourced from the `ARM_OIDC_TOKEN_FILE_PATH`, `AZURE_FEDERATED_TOKEN_FILE` environment Variable.
- `role_definitions_use_supplied_names_enabled` (Boolean) Whether to allow using the Name and RoleName supplied in the library directly for a predictable ID. Default behaviour is to update them to unique values per management group. Default is `false`.
- `skip_provider_registration` (Boolean) Should the provider skip registering all of the resource providers that it supports, if they're not already registered? Default is `false`. If not specified, value will be attempted to be read from the `ARM_SKIP_PROVIDER_REGISTRATION` environment variable.
- `subscription_id` (String) The Subscription ID which should be used. This can also be sourced from the `ARM_SUBSCRIPTION_ID` Environment Variable.
- `suppress_warning_policy_role_assignments` (Boolean) Should the provider omit the warning if it cannot create the full list of policy role assignments? Default is `false`. If not specified, value will be attempted to be read from the `ALZ_PROVIDER_SUPPRESS_WARNING_POLICY_ROLE_ASSIGNMENTS` environment variable.
- `tenant_id` (String) The Tenant ID should be used. This can also be sourced from the `ARM_TENANT_ID` Environment Variable.
- `use_aks_workload_identity` (Boolean) Should AKS Workload Identity be used for Authentication? This can also be sourced from the `ARM_USE_AKS_WORKLOAD_IDENTITY` Environment Variable. Defaults to `false`. When set, `client_id`, `tenant_id` and `oidc_token_file_path` will be detected from the environment and do not need to be specified.
- `use_cli` (Boolean) Should Azure CLI be used for authentication? This can also be sourced from the `ARM_USE_CLI` environment variable. Defaults to `true`.
- `use_msi` (Boolean) Should Managed Identity be used for Authentication? This can also be sourced from the `ARM_USE_MSI` Environment Variable. Defaults to `false`.
- `use_oidc` (Boolean) Should OIDC be used for Authentication? This can also be sourced from the `ARM_USE_OIDC` Environment Variable. Defaults to `false`.

<a id="nestedatt--library_references"></a>
### Nested Schema for `library_references`

Optional:

- `custom_url` (String, Sensitive) A custom path/URL to the library to use. Conflicts with `path` and `ref`. For supported protocols, see [go-getter](https://pkg.go.dev/github.com/hashicorp/go-getter/v2). Value is marked sensitive as may contain secrets.
- `path` (String) The path in the ALZ Library, e.g. `platform/alz`. Also requires `ref`. Conflicts with `custom_url`.
- `ref` (String) This is the version of the library to use, e.g. `2024.07.5`. Also requires `path`. Conflicts with `custom_url`.


<a id="nestedatt--endpoint"></a>
### Nested Schema for `endpoint`

Optional:

- `active_directory_authority_host` (String) The Azure Active Directory login endpoint to use. This can also be sourced from the `ARM_ACTIVE_DIRECTORY_AUTHORITY_HOST` Environment Variable. Required when `environment` is set to `custom`. Example: `https://login.microsoftonline.com/` for public cloud.
- `resource_manager_audience` (String) The resource ID to obtain AD tokens for. This can also be sourced from the `ARM_RESOURCE_MANAGER_AUDIENCE` Environment Variable. Required when `environment` is set to `custom`. Example: `https://management.core.windows.net/` for public cloud.
- `resource_manager_endpoint` (String) The Azure Resource Manager endpoint to use. This can also be sourced from the `ARM_RESOURCE_MANAGER_ENDPOINT` Environment Variable. Required when `environment` is set to `custom`. Example: `https://management.azure.com/` for public cloud.


<a id="nestedatt--non_compliance_message_substitution_settings"></a>
### Nested Schema for `non_compliance_message_substitution_settings`

Optional:

- `enforced_replacement` (String) The replacement string to use for the enforcement mode placeholder when the policy assignment is enforced. Defaults to `must`.
- `enforcement_mode_placeholder` (String) The placeholder string in the default message that will be replaced based on the enforcement mode. Defaults to `{enforcementMode}`.
- `not_enforced_replacement` (String) The replacement string to use for the enforcement mode placeholder when the policy assignment is not enforced. Defaults to `should`.
