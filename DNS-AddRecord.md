### Description
Add DNS Host Record

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|dnsaction|AddRecord|Your action|String|
|domain|eg. `yourdomain.id`|Name of the domain|String|
|dnsrecordhost|eg. `dns.yourdomain.id`|DNS Record Host you want to add|String|
|dnsrecordtype|eg. `A`|DNS Record Type you want to add|String|
|dnsrecordaddress|eg. `dns.yourdomain.id`|DNS Record Address you want to add|String|
|dnsrecordttl|eg. `3600`|DNS Record TTL you want to add|String|
|dnsrecordpriority||DNS Record Priority you want to add|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/DNS/addrecord.php)

### Success
```
{
   "status":"Command completed successfully.",
}
```