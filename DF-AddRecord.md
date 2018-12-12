### Description
Add DF Record

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|AddRecord|Your action|String|
|domain|eg. `yourdomain.id`|Name of the domain|String|
|origin_domain|eg. `root.yourdomain.id`|Source domain|String|
|destination_domain|eg. `http://yourdomainredirect.id`|URL where you want to redirect request, insert with http:// or https://|String|
|type|eg. `dns.yourdomain.id`|Fill with `301` for Permanent(301) and `302` for Temporary(302)|String|
|option|eg. `301`|Redirect option. `1` for Only redirect with www, `2` for Redirect with or without www, and `3` for Do no redirect www|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/DF/addrecord.php)

### Success
```
{
   "status":"Command completed successfully.",
}
```