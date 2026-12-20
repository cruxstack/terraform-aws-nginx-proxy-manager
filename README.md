# terraform-aws-nginx-proxy-manager

Terraform module to deploy [Nginx Proxy Manager](https://nginxproxymanager.com)
on a single EC2 instance. It is in development and not ready for production
use.

## Features

- One instance in an Auto Scaling group, which replaces it if it fails
- An Elastic IP that follows the instance, for stable DNS records
- Proxy data and Let's Encrypt certificates kept in an S3 bucket
- Optional Spot instances to cut cost
- No SSH keys; shell access goes through Session Manager
- Instance logs sent to CloudWatch Logs

## Usage

```hcl
module "nginx_proxy_manager" {
  source = "github.com/cruxstack/terraform-aws-nginx-proxy-manager?ref=v0.x.x"

  npm_verison           = "2.10.4"
  vpc_id                = "vpc-0123456789abcdef0"
  vpc_public_subnet_ids = ["subnet-0123456789abcdef0", "subnet-0fedcba9876543210"]
}
```

The first deploy can take about 10 minutes before the server answers. The
security group opens only ports 80 and 443, so the admin console on port 81 is
not exposed; reach it with Session Manager port forwarding. `npm_verison` is
not used yet: the server always runs the `jc21/nginx-proxy-manager:latest`
image.

For test deploys, `experimental_mode` keeps logs 90 days instead of 180 and lets
`terraform destroy` delete a bucket that still holds data.

See [`examples/complete`](examples/complete) for a full setup.

## Inputs

This module also accepts the [`cloudposse/label/null`](https://registry.terraform.io/modules/cloudposse/label/null/latest) context inputs, such as `name`, `tags` and `context`.

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| `npm_verison` | The runtime version of nginx proxy manager (npm). | `string` | n/a | yes |
| `vpc_id` | The ID of the VPC to deploy resources into. | `string` | n/a | yes |
| `vpc_public_subnet_ids` | The IDs of the public subnets in the VPC to deploy resources into. | `list(string)` | n/a | yes |
| `instance_spot_enabled` | Toggle to use spot instances. | `bool` | `false` | no |
| `experimental_mode` | Toggle to enable a preset of settings such as log retention. | `bool` | `false` | no |

See the [registry](https://registry.terraform.io/modules/cruxstack/nginx-proxy-manager/aws/latest?tab=inputs)
for every input.

## Outputs

| Name | Description |
| --- | --- |
| `security_group_id` | The ID of the security group created for the Nginx Proxy Manager server. |
| `security_group_name` | The name of the security group created for the Nginx Proxy Manager server. |

## License

Apache-2.0. See [LICENSE](LICENSE).
