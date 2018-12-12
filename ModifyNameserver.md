### Description
Child nameserver modification	

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|ModifyNameserver|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|
|nameserver|eg. `ns1.yourdomain.id`|Custom nameservers|String|
|currentipaddress||Current IP Address|String|
|newipaddress||New IP Address you want to modify|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/modifyNameServer.php)

### Success
```
{
   "status":"Command completed successfully.",
}
```