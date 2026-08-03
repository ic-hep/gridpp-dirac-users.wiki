Note: Some of these parameters are the default values and are just listed for completeness.

### Main

| Parameter  | Value |
| ------------- | ------------- |
| Client name | (internal) |
| Client id | Used for DIRAC/site configuration  |
| Client description | (optional/internal) |
| Dynamically registered | false |
| Redirect URIs | https://dirac.gridpp.ac.uk:8443/DIRAC/loginComplete |
| Contacts | Your email address |

### Credentials
**Note: If you accidentally recreate any secrets, you must let the DIRAC administrators know immediately!**
<br><br>


| Parameter | Value |
| --------- | ------ |
| Token endpoint authentication method | Client secret over HTTP basic authentication |
| Regenerate Client Secret | A button *not* to click |
| Registration Access Token (Regenerate) | A button *not* to click |
| Public key set | By URI (leave default) |

### Scopes
This might change as the way DIRAC uses tokens evolves. We assume the IAM_JWT_DEFAULT_PROFILE=wlcg
 is set.
<br><br>

| Section | Value |
|---------| ----- |
| System Scopes | compute.cancel, compute.create, compute.modify, compute.read <br/> email, offline_access, openid, profile |
| Custom Scopes | None |
| Up scoping | Is Allowed |


### Grant Types
The following grant types are used: authorization_code, client_credentials, refresh_token, urn:ietf:params:oauth:grant-type:token-exchange

### Tokens

| Section | Value |
| ------- | ----- |
| Access token timeout (seconds) | 3600 (default) |
| ID token timeout (seconds) | 600 (default) |
| Refresh token settings | Refresh tokens are issued for this client |
| Refresh token timeout (seconds) | 2592000 |

No other settings in this section are set.

### Crypto
Not used. Leave as is.

### Other info
Not used. Leave as is.

### Owners
Not used. Leave as is.