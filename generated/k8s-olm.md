<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->
<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.
```hcl
module "k8s-olm" {
  source = "git::https://github.com/diskmanti/terraform-modules-monorepo.git?ref=k8s-olm/v0.1.0"
  # also any inputs for the module (see below)
}
```
# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.1.0 |
| <a name="requirement_http"></a> [http](#requirement\_http) | 3.4.5 |
| <a name="requirement_kubectl"></a> [kubectl](#requirement\_kubectl) | >= 1.14 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_http"></a> [http](#provider\_http) | 3.4.5 |
| <a name="provider_kubectl"></a> [kubectl](#provider\_kubectl) | >= 1.14 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [kubectl_manifest.crds](https://registry.terraform.io/providers/gavinbunney/kubectl/latest/docs/resources/manifest) | resource |
| [kubectl_manifest.deploy](https://registry.terraform.io/providers/gavinbunney/kubectl/latest/docs/resources/manifest) | resource |
| [http_http.crds](https://registry.terraform.io/providers/hashicorp/http/3.4.5/docs/data-sources/http) | data source |
| [http_http.deploy](https://registry.terraform.io/providers/hashicorp/http/3.4.5/docs/data-sources/http) | data source |
| [kubectl_file_documents.crds](https://registry.terraform.io/providers/gavinbunney/kubectl/latest/docs/data-sources/file_documents) | data source |
| [kubectl_file_documents.deploy](https://registry.terraform.io/providers/gavinbunney/kubectl/latest/docs/data-sources/file_documents) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_olm_version"></a> [olm\_version](#input\_olm\_version) | OLM Version to install | `string` | `"v0.30.0"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_olm_version"></a> [olm\_version](#output\_olm\_version) | OLM Version that is installed |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v0.1.0 (2024-12-20)
* PR [#14](https://github.com/diskmanti/terraform-modules-monorepo/pull/14) - feat(olm): new module
```
Module to install olm on a kubernetes cluster
```

