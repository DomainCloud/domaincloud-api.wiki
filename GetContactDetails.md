### Description
Return WHOIS information.

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|GetContactDetails|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/getContactDetails.php)

### Success
```
{
   "Registrant": 
   {
      "Contact Name":"John Doe",
      "Organisation":"JohnDoe",
      "Address line 1":"Jl. Palgenep",
      "Address line 2":"-",
      "TownCity":"Kabupaten Bandung",
      "State":"Jawa Barat",
      "Zip code":"40266",
      "Country Code":"ID",
      "Phone":"+62.8962896289",
      "Email":"johndoe@gmail.com"
   }
}
```