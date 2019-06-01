# Notes on Terraform with Digital ocean


### Terraform CLI installation 
* Download it from here https://www.terraform.io/downloads.html 

### Observations
* Terraform configuration files are stored in `*.tf` file, we can store the entire infrastructure configuration in a single file or split the configuration into multiple files in the same directory. 
* Terraform reads all the files on the current directory at once, and creates a plan/order of creation. 
* If terraform is stuck, need to delete the `*.tfstate` file manually and also delete the corresponding objects created/stuck in creation from Digital ocean console
* There is another tool called `Tugboat` which works on Digital Ocean API, which is replaced by Digital ocean CLI `doctl`. More info available here https://github.com/petems/tugboat#history 
* `terraform init` can be used to install all the providers/plugins needed to execute the infrastructure configuration.
* Terraform has bunch of provisioners like `connection`, `remote_exec` Which can SSH into an VM and run some commands. (I'm against of Terraform doing this, how about storing this script as user script or init script for the VM and let provider handle it? the approach of terraform ssh'ing into VM is data leaky)

### Questions
* Is there a command to validate the infrastructure configuration --> `terraform plan` does this job
* 