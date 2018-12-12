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
|ns1|eg. `ns1.domaincloud.id`|Nameserver 1 |String|
|ns2|eg. `ns2.domaincloud.id`|Nameserver 2 |String|
|ns3|eg. `ns3.domaincloud.id`|Nameserver 3 |String|
|ns4|eg. `""`|Nameserver 4 |String|
|ns5|eg. `""`|Nameserver 5 |String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/saveNameserver.php)

### Success
```
{
   "status":"Command completed successfully.",
}
```