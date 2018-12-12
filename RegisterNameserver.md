### Description
Child nameserver registration	

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|RegisterNameserver|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|
|nameserver|eg. `ns1.yourdomain.id`|Custom nameservers|String|
|ipaddress||IP Address|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/registerNameServer.php)

### Success
```
{
   "status":"Command completed successfully.",
}
```