### Description
Return up to 5 nameservers that are set for the domain.

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|GetNameservers|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/getNameServer.php)

### Success
```
{
   "status":"Command completed successfully.",
   "ns1":"ns1.domaincloud.id",
   "ns2":"ns2.domaincloud.id",
   "ns3":"ns3.domaincloud.id",
   "ns4":"ns4.domaincloud.id",
   "ns5":"ns5.domaincloud.id"
}
```