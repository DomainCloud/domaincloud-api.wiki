### Description
Activate/Non-activate lock status setting

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|SaveRegistrarLock|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|
|lockenabled|locked|Lock enable status, fill with `unlocked` or `locked`|String|9

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/saveRegistrarLock.php)

### Success
```
{
   "status":"Command completed successfully."
}
```