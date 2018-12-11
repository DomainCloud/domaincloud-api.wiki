### Description
Delete DNS Host Record

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|dnsaction|DeleteRecord|Your action|String|
|domain|eg. `yourdomain.id`|Name of the domain|String|
|delid||DNS Record ID you want to delete|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/DNS/deleterecord.php)

### Success
```
{
   "status":"Command completed successfully.",
}
```