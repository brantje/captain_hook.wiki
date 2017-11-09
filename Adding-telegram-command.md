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
Each command file needs to have 2 functions: **run** and **get_description**.   
`run`, will be ran when the command is called, `get_description` is called when `/start` is called.   
 
In the command class you have access to the following variables / functions
-  `messageObj` - Telegram message object, see below
- `self.send_message()`, `self.send_document()`, `self.send_photo()`  are aliases to the functions in `self.telegram_bot`
- `self.telegram_bot`- is an instance of (python-telegram-bot)[https://github.com/python-telegram-bot/python-telegram-bot].   
   
   
messageObj is a telegram message object, which looks like the following:   
```json
{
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
      "text":"/testing 1 2 3",
      "command": "testing",
      "args": ["1", "2", "3"]
```
