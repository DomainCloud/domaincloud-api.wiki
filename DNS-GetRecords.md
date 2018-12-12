### Description
Return the DNS Records

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|dnsaction|GetRecords|Your action|String|
|domain|eg. `yourdomain.id`|Name of the domain|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/DNS/getRecords.php)

### Success
```
{
   "recid":"45585",
   "hostname":"yourdomain.id",
   "type":"NS",
   "ttl":"21600",
   "address":"ns1.domaincloud.id",
   "priority":"0"
},
{
   "recid":"45587",
   "hostname":"yourdomain.id",
   "type":"NS",
   "ttl":"21600",
   "address":"ns2.domaincloud.id",
   "priority":"0"
}
```