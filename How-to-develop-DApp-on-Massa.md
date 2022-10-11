With Thyra web on chain, you can deploy decentralized application: 
- deploy website through Thyra web on chain (https://github.com/massalabs/thyra#-web-on-chain)
- deploy smart contracts

Your frontend application can interact with your smart contract by signing transaction. To secure the transaction, the user will be asked to enter its wallet password. For this, the application must call a Thyra API endpoint: `/cmd/executeFunction`.

Exemple:

```
curl --location --request POST 'localhost/cmd/executeFunction' \
--header 'Authorization: test' \
--header 'Content-Type: application/json' \
--data-raw '{
    "nickname": "myName",
    "name": "setResolver",
    "at": "A11jkDPTcdhkqGg9VoKsTwAkBwZeSHQw7wJqQYKrNesKnjnFejuR",
    "args": "{ \"name\": \"\", \"address\":  \"\" }"
}'
```

To debug your application, you can call the node (set params.start.period accordingly):

```
curl --location --request POST 'https://inno.massa.net/test13' \
--header 'Content-Type: application/json' \
--data-raw '{
  "jsonrpc": "2.0",
  "method": "get_filtered_sc_output_event",
  "params": [
    {
      "start": {
          "period":177740,
          "thread":0
      },
      "end": null,
      "emitter_address": null,
      "original_caller_address": null,
      "original_operation_id": null
    }
  ],
  "id": 0
}'
```