### Description
Child nameserver deletion	

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|DeleteNameserver|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|
|nameserver|eg. `ns1.yourdomain.id`|Nameserver you want to delete|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/deleteNameServer.php)

### Success
```
{
   "status":"Command completed successfully.",
}
```