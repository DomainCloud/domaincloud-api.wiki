### Description
Submitted changes to DF Records information

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|SaveRecords|Your action|String|
|domain|eg. `yourdomain.id`|Name of the domain|String|
|recid|eg. `root.yourdomain.id`|DF Record ID you want to modify|Array|
|destination_domain|eg. `http://yourdomainredirect.id`|URL where you want to redirect request, insert with http:// or https://|Array|
|type|eg. `301`|Fill with `301` for Permanent(301) and `302` for Temporary(302)|Array|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/DNS/saveRecords.php)

### Success
```
{
   "status":"Command completed successfully.",
}
```