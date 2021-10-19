# Introduction
Personal notes related to using the Pulumi Terraform Bridge to adapt a TF provider for use in Pulumi.

# Terraform Bridge Repo 
If you search for Terraform in the Pulumi repos, you'll find a couple of repos that have similar names.

You want to use this repo: 
https://github.com/pulumi/pulumi-tf-provider-boilerplate

Ignore: https://github.com/pulumi/pulumi-terraform-bridge

# NEW STEPS
* just use the button from the boilerplate
* clone the new repo
* run make prepare - this should do the substitution work
  * All the replacement  is in the provider/cmd folder and go.mod and resources.go file
* go mod tidy
* Module mappings to find modules that are not in the "normal" place
* make tfgen
* Github org setting



# Check If TF Provider is Bridgeable
For a TF provider to be bridgeable, it needs to use the TF SDK.  
To check if it does:
* Go to the TF provider github repo.
  * E.g. https://github.com/hashicorp/terraform-provider-random
* Open the `go.mod` file and confirm that it has a line referencing the TF SDK
  * E.g. Go here: https://github.com/hashicorp/terraform-provider-random/blob/main/go.mod
  * See: `github.com/hashicorp/terraform-plugin-sdk/v2 v2.8.0`

# Bridging Steps
These are taken from the README here: https://github.com/pulumi/pulumi-tf-provider-boilerplate and augmented with notes.
* git clone https://github.com/pulumi/pulumi-tf-provider-boilerplate pulumi-**xyz**
  * Replace **xyz** with the name of the provider you are bridging.
  * E.g. if bridging the TF random provider, you would replace `xyz` with `random`.
* Edit all the files in the cloned repo and replace `xyz` with the name for the provider.
  * A global find/replace should find 37 replacements.
* Run: `make prepare NAME=foo REPOSITORY=github.com/pulumi/pulumi-foo`
  * Where `foo` is replaced with the name of the provider.
  * e.g. If bridging the TF random provider, `foo` would be replaced with `random`.
* Do: `cd provider && go get`
* Now you can repeatedly run `make build_sdks` to identify modules that have to be installed and things that have to be added to the `provider/resources.go` file.
  * If you see an error about a missing module:
    * `cd provider && go get xxxxxx`
    * If the module is not found go to the TF provider and figure out what the correct path is.
