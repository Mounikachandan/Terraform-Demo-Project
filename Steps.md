Pre Steps:
-->Install AWS CLI and create a user to access AWS CLI and provide necessary access using below commands.
   curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
   unzip awscliv2.zip
   sudo ./aws/install

   # Verify
   aws --version
   aws configure
   aws sts get-caller-identity #to test the connectivity

-->Install Terraform CLI using below commands.
    wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
    echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
    sudo apt update && sudo apt install terraform -y
    terraform --version #to verify the version
    
Step 1: Create Terraform files
Step 2: Create S3 folder for tfstate file and provide required access to AWS-CLI-usr 
Step 3: Execute Terraform init # to initate the terraform project
Step 4:
 
