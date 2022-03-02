# Image recognition interaction diagram

Here is the interaction diagram for our application.

 ![RIA2_InteractionDiagram](D:\CPNV ES\Trim2\RIA2\RIA2_rekognition_python.wiki\pictures\RIA2_InteractionDiagram.svg)

If you desire to edit it, simply copy paste the code below into [SequenceDiagram.org](https://sequencediagram.org/)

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



