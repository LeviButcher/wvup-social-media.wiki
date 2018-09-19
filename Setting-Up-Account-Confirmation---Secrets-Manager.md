# Why you need to set up a Secret

When a user registers for the site, our software will send a Account Confirmation email for the user to confirm that they do own that email. This email is sent using SendGrid's nugetpackages and needs a SendGrid ID in order to work properly. This Id should not be public information and needs to be stored as a Secret in your dev enviroment.

Here is the steps to store a Secret within Secret Manager:
* Open up your terminal of choice
* Navigate within the MVC project directory (Not the root of the MVC solution, within the project)
* Run `dotnet user-secrets set SendGridUser <Value>`
* Run `dotnet user-secrets set SendGridId <Id>`
* Run `dotnet user-secrets list` to make sure the secrets are present
* Test out Registration to ensure it works

## This method will not be used for production enviroment
It is a security risk keeping the secret local on the server, Azure can store secrets and needs to be looked into for production enviroment

If you need the SendGrid ID talk to a main contributor. 