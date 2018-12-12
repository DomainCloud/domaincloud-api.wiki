### Description
Change a domains nameservers

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|SaveNameservers|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|
|ns1|eg. `ns1.domaincloud.id`|First Nameserver|String|
|ns2|eg. `ns2.domaincloud.id`|Second Nameserver|String|
|ns3|eg. `ns3.domaincloud.id`|Third Nameserver|String|
|ns4|eg. `""`|Fourth Nameserver|String|
|ns5|eg. `""`|Fifth Nameserver|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/saveNameserver.php)

### Success
```
{
   "status":"Command completed successfully.",
}
```