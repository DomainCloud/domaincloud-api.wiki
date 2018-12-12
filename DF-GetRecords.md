### Description
Return the Domain Forwarding Records

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|GetRecords|Your action|String|
|domain|eg. `yourdomain.id`|Name of the domain|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/DF/getrecords.php)

### Success
```
{
   "id":"120",
   "domainid":"210",
   "userid":"100",
   "origin_domain":"root",
   "destination_domain":"http://domain.cloud.id/",
   "type":"301",
   "option":"1",
   "last_modified":"2018-12-06 13:58:18"
}
```