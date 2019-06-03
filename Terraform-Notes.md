# Notes on Terraform with Digital ocean


### Terraform CLI installation 
* Download it from here https://www.terraform.io/downloads.html 

### Observations
* Terraform configuration files are stored in `*.tf` file, we can store the entire infrastructure configuration in a single file or split the configuration into multiple files in the same directory. 
* Terraform reads all the files on the current directory at once, and creates a plan/order of creation. 
* If terraform is stuck, need to delete the `*.tfstate` file manually and also delete the corresponding objects created/stuck in creation from Digital ocean console
* There is another tool called `Tugboat` which works on Digital Ocean API, which is replaced by Digital ocean CLI `doctl`. More info available here https://github.com/petems/tugboat#history 
* `terraform init` can be used to install all the providers/plugins needed to execute the infrastructure configuration.
* Terraform has bunch of provisioners like `connection`, `remote_exec` Which can SSH into an VM and run some commands. (I'm against of Terraform doing this, how about storing this script as user script or init script for the VM and let provider aka digital ocean handle it? the approach of terraform ssh'ing into VM is not a security best practice)
* `terraform plan` will give the plan of execution, like which components are going to be modified and which ones are going to be created. 
* `terraform plan` doesn't validate the cloud provider specific configuration like if a component is not available in a region `terraform plan` doesn't surface it quickly. It does only the static configuration check like all attributes are provided or not. 
* After validation `terraform apply -var ...` will apply the infrastructure configuration. 
* There are two files created after the `terraform apply`, `terraform.tfstate` and `terraform.tfstate.backup` these denotes the current state. Need to try out by removing these files and see what happens. 
* Tried to re-size the existing instance, like increasing the memory from 512MB to 1024MB, `terraform plan` does'nt error out and it says its going to be a in-place update but the `terraform apply` failed with errors 
```
 Error resizing droplet (145889164): POST https://api.digitalocean.com/v2/droplets/145889164/actions: 404 The resource you were accessing could not be found.
``` 
* Tried to change the region from configuration from `nyc1` to `sfo1`, `terraform plan` doesn't error out and it says its going to be replaced, but the `terraform apply` failed with errors. 
```
Error creating droplet: POST https://api.digitalocean.com/v2/droplets: 422 Region is not available
```
So apparently the error occurred when creating the new instances and the region is not supported for that region. But at the same time, the old instances are removed. 
* Resizing the Instance didnt work in other regions either, could be a bug
* `terraform.tfstate` is very crucial, it holds the current state of resources with the corresponding unique identifiers. If we remove the `terraform.tfstate` file, it doesn't keep track of the resources it created before. And running `terraform apply -var` can duplicate the resources (which is pretty bad, why not tag the cloud resources with the resource Ids. nvm its equally bad what if a user manually updates the tags of cloud provider?).
* `terraform.tfstate.backup` is kind of intermediate file, which can show the progress of what happend so far. If any case the terraform operation is stuck, it uses this backup file and pick it up from where it left. 
* `terraform destroy -var ...` will deletes the managed cloud resources. 
* We can import sub directories as modules in terraform, similar to ansible playbooks where we pass the variables to playbooks Read more info here https://medium.com/@Joachim8675309/deploy-kubernetes-apps-with-terraform-5b74e5891958

### Questions
* Is there a command to validate the infrastructure configuration --> `terraform validate` and `terraform plan` does this job
* How do I get the list of allowed values for attributes, like what are the list of allowed values for regions (`nyc1`, `nyc2` etc..) list of allowed values for image types etc.. Is there any API shows the allowed values ?
* How to override the `yes` prompt when running `terraform apply` ? --> `-auto-approve` flag will automatically approves the request
* 

### Reference Docs
* Read more about the Terraform state management here https://www.terraform.io/docs/state/purpose.html (tl;dr - state is maintained through the flat json files or configured external backends)
* How to document https://www.digitalocean.com/community/tutorials/how-to-use-terraform-with-digitalocean
* 
