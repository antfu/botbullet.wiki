# Write a Module

## Get Started
Simple example `modules/hellp.py`:
```python
from botbullet import Module

# Create a custom module
class HelloModule(Module):
    def __init__(self):
        # Set the command of this module to 'hello'
        super().__init__('hello')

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

## Chain of Responsibility (CoR) Handling
*To be implement...*