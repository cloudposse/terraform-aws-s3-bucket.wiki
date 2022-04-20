## Superseded

This note, while mostly still accurate, is nevertheless outdated. You should [upgrade to v2.0](https://github.com/cloudposse/terraform-aws-s3-bucket/wiki/Upgrading-to-v2.0) instead.

## Original article

With the 0.48.0 release of `terraform-aws-s3-bucket`, we drop support for AWS provider version 3.x and require version 4.x (they are incompatible or we would support both a the same time). We also drop support for Terraform versions before 1.0.0. 

Full documentation of the changes made and actions needed to upgrade from AWS Provider v3 to v4 are [here](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/guides/version-4-upgrade#s3-bucket-refactor). We summarize briefly here.

Several settings that used to be part of the `aws_s3_bucket` resource have now been broken out into their own Terraform resources. As such, after upgrading to this module, you will probably see Terraform trying to create several new resources. In general, Terraform and/or AWS recommends that rather than allowing Terraform to create these resources, you import them. In our _limited_ testing, what we have observed is that if you `terraform apply` your current configuration, then upgrade this `terraform-aws-s3-bucket` version and AWS provider version without changing anything else, and the run `terraform apply` again, the created resources will take over for the old settings without the need for importing them. Of course, this probably means the old settings will be deleted and re-created, and you will need to decide if that is acceptable. 

The [officially recommended way](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/guides/version-4-upgrade#s3-bucket-refactor) to upgrade is to import the new resources. The easiest way we have found to do that is as follows:

- Run `terraform output` to get the `id` of your S3 bucket
```
$ terraform output | grep bucket_id
bucket_id = "eg-my-bucket"
```

- Update your module version to `0.48.0`
- Run `terraform init -upgrade` and verify that the AWS provider is updated to version 4.2.0 or later
- Run `terraform plan`. You will probably get warnings like
```
Note: Objects have changed outside of Terraform
```
You can ignore those warnings. In the "plan" section, you will get notifications of resources to be created, like
```
  # module.s3_bucket.aws_s3_bucket_accelerate_configuration.default[0] will be created
  + resource "aws_s3_bucket_accelerate_configuration" "default" {
      + bucket = "eg-my-bucket"
      + id     = (known after apply)
      + status = "Enabled"
    }

  # module.s3_bucket.aws_s3_bucket_acl.default[0] will be created
...
```

- Note the full "addresses" of all the resources that will be created, and import them. You might be able to use the following command to extract the addresses for convenience:
```
terraform plan | grep 'will be created' | cut -f4 -d' '
```

Then, for each resource, import it. For most resources (the only exception we are aware of at the moment is for canned ACLs), the identifier of the resource to be imported in the ID (a.k.a. name) of the S3 bucket. In our example this is `eg-my-bucket`. So....

```
$ terraform import 'module.s3_bucket.aws_s3_bucket_accelerate_configuration.default[0]' 'eg-my-bucket'
module.s3_bucket.aws_s3_bucket_accelerate_configuration.default[0]: Importing from ID "eg-my-bucket"...
module.s3_bucket.aws_s3_bucket_accelerate_configuration.default[0]: Import prepared!
  Prepared aws_s3_bucket_accelerate_configuration for import
module.s3_bucket.aws_s3_bucket_accelerate_configuration.default[0]: Refreshing state... [id=eg-my-bucket]

Import successful!
```

Repeat for each imported resource. If you set an `acl` by name, then the name of the `acl` is part of the identifier. For example, if you set the "private" ACL (which is very common), then the plan would look something like this:

```
  # module.s3_bucket.aws_s3_bucket_acl.default[0] will be created
  + resource "aws_s3_bucket_acl" "default" {
      + acl    = "private"
      + bucket = "eg-my-bucket"
      + id     = (known after apply)
```



and the import would look like this:

```
$ terraform import 'module.s3_bucket.aws_s3_bucket_acl.default[0]' 'eg-my-bucket,private'
module.s3_bucket.aws_s3_bucket_acl.default[0]: Importing from ID "eg-my-bucket,private"...
module.s3_bucket.aws_s3_bucket_acl.default[0]: Import prepared!
  Prepared aws_s3_bucket_acl for import
module.s3_bucket.aws_s3_bucket_acl.default[0]: Refreshing state... [id=eg-my-bucket,private]

Import successful!
```

Consult the [official migration guide](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/guides/version-4-upgrade#s3-bucket-refactor) for more details.
