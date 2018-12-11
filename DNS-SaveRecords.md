### Description
Submitted changes to DNS Host Records information

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|dnsaction|SaveRecord|Your action|String|
|domain|eg. `yourdomain.id`|Name of the domain|String|
|dnsrecid||DNS Record ID you want to modify|Array|
|dnsrecordhost||DNS Record Host you want to modify|Array|
|dnsrecordtype||DNS Record Type you want to modify|Array|
|dnsrecordaddress||DNS Record Address you want to modify|Array|
|dnsrecordttl||DNS Record TTL you want to modify|Array|
|dnsrecordpriority||DNS Record Priority you want to modify|Array|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/DNS/saverecord.php)

### Success
```
{
   "status":"Command completed successfully.",
}
```