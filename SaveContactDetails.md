### Description
Revised WHOIS information

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|SaveContactDetails|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|
|ContactName||First name and last name combined|String|
|ContactOrg||Origanization|String|
|ContactAddress1||First Address|String|
|ContactAddress2||Second Address|String|
|ContactCity||City name|String|
|ContactState||State name|String|
|ContactZIP||Postcode/Zip code|String|
|ContactCountry|ID|Country code eg. `ID`|String|
|ContactPhoneNum||Format: +CC.xxxxxxxxxxxx|String|
|ContactEmail||Email|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/saveContactDetails.php)

### Success
```
{
   "status":"Command completed successfully."
}
```