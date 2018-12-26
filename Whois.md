### Description
Retrieve WHOIS Information

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|Whois|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/whois.php)

### Success (Domain Available)
```
{
   "domain":"domain.id",
   "status":"unavailable",
   "whois": [whoisinformation]
}
```
### Success (Domain Unavailable)
```
{
   "domain":"domain.id",
   "status":"available"
}
```