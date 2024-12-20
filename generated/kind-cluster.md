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
  source = "git::https://github.com/diskmanti/terraform-modules-monorepo.git?ref=kind-cluster/v1.1.0"
  # also any inputs for the module (see below)
}
```
# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | 1.7 |
| <a name="requirement_helm"></a> [helm](#requirement\_helm) | >= 2.16.1 |
| <a name="requirement_kind"></a> [kind](#requirement\_kind) | >= 0.6.0 |
| <a name="requirement_kubectl"></a> [kubectl](#requirement\_kubectl) | ~> 1.18.0 |
| <a name="requirement_kubernetes"></a> [kubernetes](#requirement\_kubernetes) | >= 2.35.0 |
| <a name="requirement_null"></a> [null](#requirement\_null) | >= 3.2.3 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_kind"></a> [kind](#provider\_kind) | >= 0.6.0 |
| <a name="provider_null"></a> [null](#provider\_null) | >= 3.2.3 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [kind_cluster.cluster](https://registry.terraform.io/providers/tehcyx/kind/latest/docs/resources/cluster) | resource |
| [null_resource.approve_csr](https://registry.terraform.io/providers/hashicorp/null/latest/docs/resources/resource) | resource |
| [null_resource.install_gateway_api](https://registry.terraform.io/providers/hashicorp/null/latest/docs/resources/resource) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_cluster_name"></a> [cluster\_name](#input\_cluster\_name) | Name of the cluster | `string` | `"kind"` | no |
| <a name="input_containerd_config_patches"></a> [containerd\_config\_patches](#input\_containerd\_config\_patches) | Containerd config patches | `list(string)` | <pre>[<br>  "[plugins.\"io.containerd.grpc.v1.cri\".registry.mirrors.\"localhost:5000\"]\n    endpoint = [\"http://kind-registry:5000\"]\n"<br>]</pre> | no |
| <a name="input_disable_default_cni"></a> [disable\_default\_cni](#input\_disable\_default\_cni) | Disable default CNI plugin | `bool` | `false` | no |
| <a name="input_kind_api_version"></a> [kind\_api\_version](#input\_kind\_api\_version) | API version of the kind config | `string` | `"kind.x-k8s.io/v1alpha4"` | no |
| <a name="input_kubeadm_config_patches"></a> [kubeadm\_config\_patches](#input\_kubeadm\_config\_patches) | Kubeadm config patches (make sure they are one line strings.) | `list(string)` | <pre>[<br>  "kind: InitConfiguration\nnodeRegistration:\n  kubeletExtraArgs:\n    node-labels: \"ingress-ready=true\"\n",<br>  "kind: KubeletConfiguration\nserverTLSBootstrap: true\n"<br>]</pre> | no |
| <a name="input_kubeconfig_path"></a> [kubeconfig\_path](#input\_kubeconfig\_path) | Path to the kubeconfig file | `string` | `"~/.kube/config"` | no |
| <a name="input_node_image"></a> [node\_image](#input\_node\_image) | Node image to use for booting the cluster | `string` | `"kindest/node:v1.31.1"` | no |
| <a name="input_pod_subnet"></a> [pod\_subnet](#input\_pod\_subnet) | Pod subnet | `string` | `"10.244.0.0/16"` | no |
| <a name="input_service_subnet"></a> [service\_subnet](#input\_service\_subnet) | Service subnet | `string` | `"10.96.0.0/12"` | no |
| <a name="input_wait_for_ready"></a> [wait\_for\_ready](#input\_wait\_for\_ready) | Wait for the cluster to be ready | `bool` | `true` | no |
| <a name="input_worker_node_count"></a> [worker\_node\_count](#input\_worker\_node\_count) | Number of worker nodes(Default: 3) | `number` | `3` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_client_certificate"></a> [client\_certificate](#output\_client\_certificate) | Certificate of the created cluster |
| <a name="output_client_key"></a> [client\_key](#output\_client\_key) | Certificate key of the created cluster |
| <a name="output_cluster_ca_certificate"></a> [cluster\_ca\_certificate](#output\_cluster\_ca\_certificate) | Certificate CA of the created cluster |
| <a name="output_cluster_name"></a> [cluster\_name](#output\_cluster\_name) | Name of the created cluster |
| <a name="output_endpoint"></a> [endpoint](#output\_endpoint) | Endpoint of teh cluster |
| <a name="output_id"></a> [id](#output\_id) | Clsuter ID |
| <a name="output_kubeconfig"></a> [kubeconfig](#output\_kubeconfig) | Kubeconfig manifest |
| <a name="output_kubeconfig_path"></a> [kubeconfig\_path](#output\_kubeconfig\_path) | Path where kubeconfig is saved |
| <a name="output_kubectl_nodes"></a> [kubectl\_nodes](#output\_kubectl\_nodes) | Help message |
| <a name="output_kubectl_pods"></a> [kubectl\_pods](#output\_kubectl\_pods) | Help message |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v1.1.0 (2024-12-20)
* PR [#13](https://github.com/diskmanti/terraform-modules-monorepo/pull/13) - feat(kind): new module
```
This changes how to kind cluster module gets created
```

## v1.0.0 (2024-07-16)
* PR [#3](https://github.com/diskmanti/terraform-modules-monorepo/pull/3) - feat(kind): create module
```
added new module for kind cluster
```