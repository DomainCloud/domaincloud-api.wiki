### Description
Upload domain documents	

### Parameters
|Parameter|Value|Description|Data Type|
|--- |--- |--- |--- |
|auth_email||Your registered email address|String|
|token||Api key provided by us after you complete the registration|String|
|action|UploadFile|Your action|String|
|sld|eg. `yourdomain`|The portion of a domain name that comes before the dot|String|
|tld|eg. `id`|The portion of a domain name that comes after the dot|String|
|file|||File|
|user_action|upload_1|`upload_1`: Identity Document, `upload_2`: Legality Document, or `upload_3`: Additional Document|String|
|doc_type|KTP|If upload_1 then `KTP` or `PASSPORT`, if upload_2 then `SIUP` or `TDA` or `AKTA`, if upload_3 then `Surat Kuasa` or `Lainnya` |String|

### Sample Code
[Link](https://github.com/DomainCloud/domaincloud-api/blob/master/Domain/uploadFile.php)

### Success
```
{
   "values": 
   {
      "userid":"1",
      "domain":"yourdomain.id",
      "id_doc_storage_name":"af7bb811b99759asdads5fce66a6f354981b.png",
      "id_doc_type":"KTP"
   },
   "status":"Domain and document has been recorded successfully."
}
```