Note: Some of these parameters are the default values and are just listed for completeness.

<h3>Main</h3>

| Parameter  | Value |
| ------------- | ------------- |
| Client name | (internal) |
| Client id | Used for DIRAC/site configuration  |
| Client description | (optional/internal) |
| Dynamically registered | false |
| Redirect URIs | https://dirac.gridpp.ac.uk:8443/DIRAC/loginComplete |
| Contacts | Your email address |

<h3>Credentials</h3>
**Note: If you accidentally recreate any secrets, you must let the DIRAC administrators know immediately!**
<br><br>


| Parameter | Value |
| --------- | ------ |
| Token endpoint authentication method | Client secret over HTTP basic authentication |
| Regenerate Client Secret | A button *not* to click |
| Registration Access Token (Regenerate) | A button *not* to click |
| Public key set | By URI (leave default) |

<h3>Scopes</h3>
This might change as the way DIRAC uses tokens evolves. We assume the IAM_JWT_DEFAULT_PROFILE=wlcg
 is set.
<br><br>

| Section | Value |
|---------| ----- |
| System Scopes | compute.cancel, compute.create, compute.modify, compute.read <br/> email, offline_access, openid, profile |
| Custom Scopes | None |
| Up scoping | Is Allowed |


<h3>Grant Types</h3>
The following grant types are used: authorization_code, client_credentials, refresh_token, urn:ietf:params:oauth:grant-type:token-exchange

<h3>Tokens</h3> 

| Section | Value |
| ------- | ----- |
| Access token timeout (seconds) | 3600 (default) |
| ID token timeout (seconds) | 600 (default) |
| Refresh token settings | Refresh tokens are issued for this client |
| Refresh token timeout (seconds) | 2592000 |

No other settings in this section are set.

<h3>Crypto</h3>
Not used. Leave as is.

<h3>Other info</h3>
Not used. Leave as is.

<h3>Owners</h3>
Not used. Leave as is.