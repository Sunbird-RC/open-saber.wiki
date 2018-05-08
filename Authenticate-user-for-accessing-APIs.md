# Authenticate a user against keycloak server
 Following are the steps to authenticate a user when the user is supposed to access any opensaber APIs.

`Step 1 `:  Open your environment to set environment variables (as specified in step 2):

             Linux environment - set following key-value pairs(as specified in step 2) in /etc/environment or in your bash profile
             Windows7 and above environment - Control Panel->System and Security ->Advance system settings -> Environment Variables-> New (under System Variable section)  

`Step 2`: Set these key-value pairs 

            sunbird_sso_publickey = ******
            sunbird_sso_realm=sunbird
            sunbird_sso_url=https://dev.open-sunbird.org/auth/
            sunbird_sso_username=******
            sunbird_sso_password=******
            sunbird_sso_client_id=admin-cli

`Step 3`: Generate access token using the following command   
 
curl -X POST https://dev.open-sunbird.org/auth/realms/sunbird/protocol/openid-connect/token -H 'cache-control: no-cache' -H 'content-type: application/x-www-form-urlencoded' -d 'client_id=admin-cli&username=******&password=******&grant_type=password'

`Step 4`: Have the value corresponding to "access_token" for accessing any API of opensaber registry.
