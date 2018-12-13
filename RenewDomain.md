### Description
Renew a new domain

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|RenewDomain|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|
|regperiod|1|The registration term for the domain (1-10 years)|String|
|paymentmethod|banktransfer||String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/renewDomain.php)

### Success
```
{
   "status": "Command completed successfully."
}
```