Provider upgrade test may fail with the following error message:

 terraform:state:RemoteStateReference (remote-backend-state):
292
      error: error constructing backend state manager: Remote workspace Terraform version "1.2.9" does not match local Terraform version "1.3.7"
The solution is to log into the terraform console (creds in 1password) and manually update the “Terraform Version” to the new version you are targeting.

Click the “dev” workspace, then “Terraform version” (upper right) to go to the “General Settings” screen. From there, scroll down and change the “Terraform Version” dropdown. Then scroll to the bottom and click “Save settings”.