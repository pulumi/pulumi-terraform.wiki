> **OUT OF DATE - DO NOT USE**
>
> This content is almost all out of date - and should not be relied upon.  @stack72 and/or @jen20 will update with up-to-date instructions.

## Background

Several Pulumi providers make use of the Terraform Bridge to expose the
resources defined by a Terraform provider via the programming model of Pulumi.
These need to be kept up to date with the upstream Terraform providers to
incorporate the latest resources, data sources and bug fixes.

In some cases, it is desirable to include fixes to the upstream provider that
have either not yet been upstreamed, or where the pull requests to upstream
changes has not yet been reviewed. In such cases, the Pulumi provider is based
on a fork of the Terraform provider rather than the upstream repository itself.
This tends to be the case for more complex providers (for example, `AWS`),
while simpler providers (for example, `random`) depend directly on the upstream
repository) depend directly on the upstream repository.

Because the provider calls Terraform code, it is important that dependencies of
the Terraform provider itself are pinned to the version used during their
testing and release upstream. This is occasionally not possible, where a common
dependency between Pulumi and Terraform is present.

Like other Pulumi repositories, provider repositories use [`dep`][2] to manage
dependencies. Upstream Terraform providers use a variety of different
dependency management tools:

- [Govendor][3] (currently prevalent) - this has the unfortunate property of
  allowing individual packages in a given dependency to be at multiple
  different versions. This cannot be represented using `dep`. In order to
  convert `govendor` metadata for use with `dep`, the Pulumi tool
  `govendor-override` is used.

- [dep][2] (uncommon) - this should be the easy case, though right now we have
  not converted any providers using dep.

- [Go Modules][4] - the semantics of Go modules are similar to those of `dep`,
  but we currently have no tool for producing a file of `dep` constraints -
  this is on the roadmap however.

Most providers we currently ship use `govendor` for dependency management, and
where multiple package versions appear from the same dependency repository, the
latest version may be used safely. This covers:

- AWS
- Azure Resource Manager
- OpenStack
- vSphere
- Random

The GCP provider does _not_ build correctly by using the latest revision of
dependencies with multiple specified versions - this guide does not cover
updating the GCP repository.

## Process

The process for updating a provider is conceptually straightforward:

1. Update the fork of the provider with the latest changes, if the provider is
   based on a fork.
1. Update the dependencies of the provider.
1. Run `tfgen` to pick up changes to generated code, and commit those changes.
1. Work through the warnings produced by `tfgen` in order to map new resources
   and data sources.
1. Release a new version of the provider and the accompanying SDKs.

The following section walks through each step of this process in detail. The
example uses `terraform-provider-aws`, though other providers follow the same
process.

### Update the provider fork

_Note: this step only applies if the provider is based on a fork of the upstream
Terraform provider._

1. Find the tag corresponding to the version you wish to update to in the
   upstream repository. These are generally named `vX.Y.Z`.
1. Clone the fork of the repository into `GOPATH`, and add an upstream remote:
   ```shell
   $ cd $GOPATH/src/github.com/terraform-providers
   $ git clone git@github.com:pulumi/terraform-provider-aws
   $ cd terraform-provider-aws
   $ git remote add upstream git@github.com:terraform-providers/terraform-provider-aws
   ```
1. Fetch the new remote
   ```shell
   $ git fetch upstream
   ```
1. Ensure you are operating on a feature branch based on the the `pulumi-master`
   branch, and merge in the changes:
   ```shell
   $ git checkout pulumi-master
   $ git checkout -b username/update-to-vX.Y.Z
   $ git merge v.X.Y.Z
   ```
1. Resolve any merge conflicts. Pay particular attention to code which has
   diverged from upstream which may no longer be needed.
1. Commit the result, push to the `origin` remote (if you have access, or a
   personal fork if not), and open a pull request to `pulumi-master` with the
   changes.

### Update dependencies of the provider

_Note: if the previous step of updating a fork was carried out, that will need
to be reviewed and merged before this step is carried out._

1. Clone the repository into `GOPATH`:
   ```shell
   $ cd $GOPATH/src/github.com/pulumi
   $ git clone git@github.com:pulumi/pulumi-aws
   $ cd pulumi-aws
   ```
1. Ensure you are operating on a feature branch based on the `master` branch:
   ```shell
   $ git checkout master
   $ git checkout -b username/update-to-vX.Y.Z
   ```
1. Remove the existing `Gopkg.{toml,lock}` files:
   ```shell
   $ rm Gopkg.{lock,toml}
   ```
1. Run `govendor-override` to generate a new `Gopkg.toml` file:
   ```shell
   $ govendor-override < Gopkg.template.toml > Gopkg.toml
   ```
1. Run `dep ensure -v` to lock dependencies:
   ```shell
   $ dep ensure -v
   ```
1. Commit the changes to `Gopkg.{lock,toml}`.
1. Build the generator and resource provider:
   ```shell
   $ make
   ```
   If there are build errors during this step, it may be necessary to add new
   overrides to the `Gopkg.template.toml` file - this is usually not necessary
   though. It is best to solicit help from the Pulumi Community Slack before
   proceeding if the build fails here.
1. Commit the generated code resulting from the build.

### Map new resources and data sources

During the output of the build in the previous step, various warnings are
emitted about resources and data sources which are present in the Terraform
provider, but are not mapped into the Pulumi provider. For example:

```
warning: resource aws_securityhub_account not found in provider map; skipping
warning: resource aws_transfer_server not found in provider map; skipping
warning: data source aws_api_gateway_vpc_link not found in provider map; skipping
warning: Could not find docs for resource aws_ecr_credentials; consider overriding doc source location
```

1. For each resource and data source mentioned in the warnings, edit
   `resources.go` to include a type definition. At minimum, it is necessary to
   decide which Pulumi module to project the type into. For example, for the
   resource `aws_appmesh_mesh`, the following minimal definition suffices:

   ```
   // Other resources
   "aws_appmesh_mesh": {Tok: awsResource(appmeshMod, "Mesh")},
   // Other resources
   ```
   More complex resources can define a richer mapping of associated types, and
   override fields. A full discussion of all of the mapping options is out of
   scope for this document, but is covered in GoDoc for the relevant structures.
1. Build the generator and resource provider:
   ```shell
   $ make
   ```
1. Commit the generated code resulting from the build.
1. Look through any generated code for breaking changes - either those noted in
   the release notes of the Terraform provider, previously optional fields now
   marked as required, and so forth, and note them in the CHANGELOG file.
1. Push to the `origin` remote (if you have access, or personal fork if not),
   and open a pull request with your changes.

### Release a new version of the provider and SDKs

_Note: In order to push tags to the `pulumi` repositories, one must have commit
access to those repositories. If you are not a member of the Pulumi Organization
on GitHub, it is best to ask in the #contributing channel on the community Slack
for a team member to make a release for you._

Once the update is complete, a new version of the provider and accompanying SDKs
should be released.

1. Ensure that `CHANGELOG.md` contains a description of which version of the
   Terraform provider the new version is based on. Add a date to the version to
   be released, and add a new header for the next - unreleased - version.
1. Create a tag at pointing at the commit to release, with a version number
   matching the one in the CHANGELOG:
   ```shell
   # After updating the CHANGELOG, and merging the change
   $ git checkout master
   $ git tag v0.16.5
   $ git push origin v0.16.5
   ```
   If the aim is to create a release candidate, postfix the release number with
   `-rcX`, where `X` is the release candidate number.
1. The build and release will proceed as a consequence of pushing the new tag.
   Although tests will have been run prior to each update being merged, it
   is a good idea to test that the resulting packages are usable once the release
   is complete.

[1]: https://github.com/pulumi/pulumi-terraform
[2]: https://github.com/golang/dep
[3]: https://github.com/kardianos/govendor