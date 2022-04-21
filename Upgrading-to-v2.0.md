### Historical note

Version 2.0 of `terraform-aws-s3-bucket` is the same as v0.49.0 except for the addition of 2 small bug fixes (see [#147](https://github.com/cloudposse/terraform-aws-s3-bucket/pull/147)). It is intended to help people and automated systems upgrade using [production Semantic Versioning](https://semver.org/#spec-item-5) conventions. Specifically, v2.0 introduces breaking changes with respect to v1.0 (or v0.47.1). Fortunately, with the release of AWS provider v4.9.0, the breaking changes are limited to dropping support for the v3 provider and for Terraform prior to version 1.0.0, and a replacement of `website_inputs` (see [#141](https://github.com/cloudposse/terraform-aws-s3-bucket/issues/141)).

This document is an update to [Upgrading to v0.48.0 and AWS provider version 4.x](https://github.com/cloudposse/terraform-aws-s3-bucket/wiki/Upgrading-to-v0.48.0-and-AWS-provider-version-4.x). Notable changes:
- Minimum AWS provider version is now 4.9.0, in part due to [provider issue #23884](https://github.com/hashicorp/terraform-provider-aws/issues/23884), but mostly due to [breaking changes](https://registry.terraform.io/providers/hashicorp/aws/4.9.0/docs/guides/version-4-upgrade#s3-bucket-refactor) introduced in 4.0.0 that were [undone in 4.9.0](https://registry.terraform.io/providers/hashicorp/aws/4.9.0/docs/guides/version-4-upgrade#changes-to-s3-bucket-drift-detection). See [this discussion](https://github.com/hashicorp/terraform-provider-aws/issues/23106) for more context.
- With the release of AWS provider version 4.9.0, it is no longer a requirement to import the new resources, and the upgrade instructions note that. References to upgrade instructions now point to the v4.9.0 version instructions, not the 4.0.0 version.
- This version of the module is referred to as 2.0.0 instead of 0.49.0 or 0.49.1
- The pre-upgrade version of this module includes v1.x as well as v0.47.1 or earlier

#### Breaking change: S3 static website 

The AWS provider v3 configuration of S3 static websites was replaced with a new [`aws_s3_bucket_website_configuration`](https://registry.terraform.io/providers/hashicorp/aws/4.9.0/docs/resources/s3_bucket_website_configuration) resource which has additional features. The `s3-bucket` v1 `website_inputs` is broken (due to an oversight) in v2 and is inadequate to handle the new features. 
- Do not upgrade to 2.0.0 if using `website_inputs`
- When we have a fix/replacement for `website_inputs`, you may want to modify your code to take advantage of the new features.

### Upgrade instructions

With the 2.0.0 release of `terraform-aws-s3-bucket`, we drop support for AWS provider version 3.x and require version 4.x. Although provider v3.75.1 is likely compatible with this version, we expect many of the bug fixes we rely on that were released in versions 4.1 through 4.9 are not present, so we require a minimum of v4.9.0. We also drop support for Terraform versions before 1.0.0.

Full documentation of the changes made and actions needed to upgrade from AWS Provider v3 to v4 are [here](https://registry.terraform.io/providers/hashicorp/aws/4.9.0/docs/guides/version-4-upgrade#changes-to-s3-bucket-drift-detection). We summarize briefly here.

Several settings that used to be part of the `aws_s3_bucket` resource have now been broken out into their own Terraform resources. As such, after upgrading to this module, you will probably see Terraform trying to create several new resources. In general, Terraform and/or AWS [initially recommended](https://registry.terraform.io/providers/hashicorp/aws/4.9.0/docs/guides/version-4-upgrade#s3-bucket-refactor) that rather than allowing Terraform to create these resources, you import them. That seemed to be more out of caution than any real need. With the release of provider version 4.9.0 these resources should be automatically managed for you. You will see them created on the first plan/apply of the new module and they should work normally after that. The only potential issue would be if you try to roll back to a previous version of this module.

If you want to import the resources anyway, see our [Upgrading to v0.48.0 and AWS provider version 4.x](https://github.com/cloudposse/terraform-aws-s3-bucket/wiki/Upgrading-to-v0.48.0-and-AWS-provider-version-4.x) guide.

