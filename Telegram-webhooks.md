Generate a self-signed SSL certificate (make sure 'Common Name' matches your FQDN):
`openssl req -new -x509 -nodes -newkey rsa:1024 -keyout server.key -out server.crt -days 3650`

Then supply the `server.key` and `server.crt` as follows:
```
services:
  .... 
  telegram:
    enabled: true  
    server_key: 'server.key'
    servert_crt: 'server.crt'
    token: 'bot_token'
```

Make sure you read [this](https://github.com/python-telegram-bot/python-telegram-bot/wiki/Webhooks#requirements)
