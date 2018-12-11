### Description
Retrieve reseller TLD pricing.

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|GetTLDPricing|Your action|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/getTldPricing.php)

### Success
```
{
   "tld":".id",
   "pricing":
   {
      "register":"190000.00",
      "renewal":"190000.00",
      "transfer":"190000.00"
   }
},
{
   "tld":".co.id",
   "pricing":
   {
      "register":"72500.00",
      "renewal":"72500.00",
      "transfer":"72500.00"
   }
},
{
   "tld":".biz.id",
   "pricing":
   {
      "register":"37500.00",
      "renewal":"37500.00",
      "transfer":"37500.00"
   }
},
{
   "tld":".web.id",
   "pricing":
   {
      "register":"37500.00",
      "renewal":"37500.00",
      "transfer":"37500.00"
   }
},
{
   "tld":".or.id",
   "pricing":
   {
      "register":"37500.00",
      "renewal":"37500.00",
      "transfer":"37500.00"
   }
},
{
   "tld":".ac.id",
   "pricing":
   {
      "register":"37500.00",
      "renewal":"37500.00",
      "transfer":"37500.00"
   }
},
{
   "tld":".sch.id",
   "pricing":
   {
      "register":"37500.00",
      "renewal":"37500.00",
      "transfer":"37500.00"
   }
},
{
   "tld":".my.id",
   "pricing":
   {
      "register":"37500.00",
      "renewal":"37500.00",
      "transfer":"37500.00"
   }
}
```