## Get Started
Simple example `modules/hellp.py`:
```python
from botbullet import Module

# Create a custom module
class HelloModule(Module):
    # Set the command of this module to 'hello'
    name = 'hello'

    # Handle incoming pushes which start with 'hello' command
    def handler(self, body, push):
        # Reply to sender
        push.reply('Hello, ' + push.sender_name + '!')

# Export this module
export = HelloModule
```

See [more examples...](https://github.com/antfu/botbullet/tree/master/modules)

## Immerse Mode
Immerse mode allows module to take control of incoming pushes.

Simply use `self.immerse(your_immerse_handler_func)` and it will call `your_immerse_handler_func` for next user push.

**Example:**
```python
def immerse_handler(self, body, push):
    # Write you code here...

    if not exit:
        # Keep immerse mode
        self.immerse(self.immerse_handler)

def handler(self, body, push):
    if not body:
        # Enter immerse mode (use "self.immerse_handler" as immerse handler, can be any function else)
        self.immerse(self.immerse_handler)
        push.reply('Entering immerse mode')
    else:
        push.reply(body)
```

## Module Configures
Module configures allows you to get/set configures for current module. You can access it in `self.configures`. 

The configures object is warped by [antfu/biconfigs](/antfu/biconfigs). Which well sync object value to configures file automatically. So you don't have to worry about how it saves.

The configures will save in [[configures]].

**Example:**
```python
def handler(self, body, push):
    last_handler_time = self.configures.get('last_handle_time', 0)
    # Handling the push...
    self.configures['last_handle_time'] = time.time()
```

## Helps 
Simply add class-wide properties *`help`* and/or *`helps`* to your module.

**Example:**
```python
class HelloModule(Module):
    name = 'hello'
    help = 'A simple module example.'

    # Other funcs...
```

## Alias 
Simply add class-wide property *`alias`* patamter to your module.

**Example:**
```python
class HelloModule(Module):
    name = 'hello'
    # Set alias
    alias = ['hey', 'hi']

    # Other funcs...
```
Now the `HelloModule` will handle pushes start with *`hello`*, *`hey`* or *`hi`*.

## Chain of Responsibility (CoR) Handling
*To be implement...*