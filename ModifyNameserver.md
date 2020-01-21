### Description
Child nameserver modification	

### URI
/nameserver/modify	

### Method
POST

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|domainname|eg. `yourdomain.id`|Domain name|String|
|nameserver|eg. `ns1.yourdomain.id`|Nameserver|String|
|newipaddress||New IP Address you want to modify|String|
|currentipaddress||Current IP Address|String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/modifyNameServer.php)

### Success
```
{
   "code":200,
   "status":"success",
   "message":"Command completed successfully"
}
```

### Error
```
{
   "code":201,
   "status":"error",
   "message": (reason of error)
}
```