Let's say, for example, you want to add a command called `Foobar`.   
   
Inside the `services/telegram` folder, there is a folder called `commands` (create if not exist). 
Create a new folder here, called `foobar`. 
Inside it create a script with the name of the command.     
So you create `foobar.py` with these contents:   

```python
# -*- coding: utf-8 -*-
from __future__ import absolute_import
from captain_hook.services.telegram.commands.base import BaseCommand
from time import sleep


class FoobarCommand(BaseCommand):
    def get_description(self):
        return "Foo.....bar!"

    def run(self, messageObj, config):
        self.send_message(chat_id=messageObj.get('chat').get('id'),
						  text='Foobar')

```

Modify the `process` method as desired. In the command class you have access
to the variables / functions `messageObj`, `self.send_message()`, `self.send_document()`, `self.send_photo()`  and `self.telegram_bot`.   
`self.send_message()`, `self.send_document()`, `self.send_photo()` are aliases to the functions in `self.telegram_bot`.   
messageObj is a telegram message object, which looks like the following:   
```json
{
   "update_id":10000,
   "message":{
      "date":1441645532,
      "chat":{
         "last_name":"Test Lastname",
         "id":1111111,
         "type":"private",
         "first_name":"Test Firstname",
         "username":"Testusername"
      },
      "message_id":1365,
      "from":{
         "last_name":"Test Lastname",
         "id":1111111,
         "first_name":"Test Firstname",
         "username":"Testusername"
      },
      "text":"/start"
   }
```

`self.telegram_bot` is an instance of (python-telegram-bot)[https://github.com/python-telegram-bot/python-telegram-bot].
