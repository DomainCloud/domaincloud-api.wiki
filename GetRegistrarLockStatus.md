### Description
Return the current lock status of a domain.

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|GetRegistrarLockStatus|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/getRegistrarLock.php)

### Success
```
{
   "status":"Command completed successfully.",
   "registarlock":"unlocked"
}
```