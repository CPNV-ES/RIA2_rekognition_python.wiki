# Image recognition interaction diagram 

```
title Image recognition interaction diagram

participant User

participant api

participant Bucket

participant Analyser

User->api:request (img + params)

api->Bucket:img

Bucket->Bucket:create bucket

Bucket->Bucket:upload img

api->Analyser:link img + params

Analyser->Analyser:analyse

Analyser->api:return json result

api->User:return json

api->api:generate SQL

api->Bucket:Upload SQL
```



