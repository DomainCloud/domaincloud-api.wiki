### Description
Registration of a new domain

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|GetContactDetails|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|
|domaintype|register||String|
|regperiod|1|The registration term for the domain (1-10 years)|String|
|**Domain Addons**||||
|dnsmanagement|false|True/false for if DNS Management add-on is active|String|
|emailforwarding|false|True/false for if Email Forwarding add-on is active|String|
|idprotection|false|True/false for if ID Protection add-on is active|String|
|**Nameservers**||||
|ns1|eg. `ns1.domaincloud.id`|First Nameserver|String|
|ns2|eg. `ns2.domaincloud.id`|Second Nameserver|String|
|ns3|eg. `ns3.domaincloud.id`|Third Nameserver|String|
|ns4|eg. `""`|Fourth Nameserver|String|
|ns5|eg. `""`|Fifth Nameserver|String|
|**Contact Information**||||
|firstname|||String|
|lastname|||String|
|companyname|||String|
|email|||String|
|address1|||String|
|address2|||String|
|city|||String|
|state||State name|String|
|postcode||Postcode/Zip code|String|
|country||Country code eg. `ID`|String|
|phonenumber||Phone number as the user provided it|String|
|**Admin/Tech/Billing**||||
|adminfirstname|||String|
|adminlastname|||String|
|admincompanyname|||String|
|adminemail|||String|
|adminaddress1|||String|
|adminaddress2|||String|
|admincity|||String|
|adminfullstate||State name|String|
|adminstate||State code|String|
|adminpostcode||Postcode/Zip code|String|
|admincountry||eg. `ID`|String|
|adminphonenumber||Phone number as the user provided it|String|
|paymentmethod|banktransfer||String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/registerDomain.php)

### Success
```
{
   "status": Command completed successfully.
}
```