### Description
Request EPP Code for a transfer out.

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|sld|yourdomain|The portion of a domain name that comes before the dot|String|
|tld|id|The portion of a domain name that comes after the dot|String|

### Success
```
{
   "status":"Command completed successfully.",
   "eppcode":"your_epp_code"
}
```