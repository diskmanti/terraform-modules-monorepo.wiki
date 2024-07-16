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
module "kind-cluster" {
  source = "git::https://github.com/diskmanti/terraform-modules-monorepo.git?ref=kind-cluster/v1.0.0"
  # also any inputs for the module (see below)
}
```
# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | 1.9.2 |
| <a name="requirement_docker"></a> [docker](#requirement\_docker) | >= 2.23.1 |
| <a name="requirement_kind"></a> [kind](#requirement\_kind) | >= 0.5.1 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_docker"></a> [docker](#provider\_docker) | >= 2.23.1 |
| <a name="provider_kind"></a> [kind](#provider\_kind) | >= 0.5.1 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [kind_cluster.cluster](https://registry.terraform.io/providers/tehcyx/kind/latest/docs/resources/cluster) | resource |
| [docker_network.kind](https://registry.terraform.io/providers/kreuzwerker/docker/latest/docs/data-sources/network) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_cluster_name"></a> [cluster\_name](#input\_cluster\_name) | The name to give to the cluster. | `string` | `"kind"` | no |
| <a name="input_kubernetes_version"></a> [kubernetes\_version](#input\_kubernetes\_version) | Kubernetes version to use for the KinD cluster (images available https://hub.docker.com/r/kindest/node/tags[here]). | `string` | `"v1.29.1"` | no |
| <a name="input_nodes"></a> [nodes](#input\_nodes) | List of worker nodes to create in the KinD cluster. To increase the number of nodes, simply duplicate the objects on the list. | `list(map(string))` | <pre>[<br>  {<br>    "platform": "worker"<br>  },<br>  {<br>    "platform": "worker"<br>  },<br>  {<br>    "platform": "worker"<br>  }<br>]</pre> | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_kind_subnet"></a> [kind\_subnet](#output\_kind\_subnet) | Kind IPv4 Docker network subnet. |
| <a name="output_parsed_kubeconfig"></a> [parsed\_kubeconfig](#output\_parsed\_kubeconfig) | Kubeconfig blocks to configure Terraform providers. |
| <a name="output_raw_kubeconfig"></a> [raw\_kubeconfig](#output\_raw\_kubeconfig) | Raw `.kube/config` file for `kubectl` access. |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v1.0.0 (2024-07-16)
* PR [#3](https://github.com/diskmanti/terraform-modules-monorepo/pull/3) - feat(kind): create module
```
added new module for kind cluster
```

