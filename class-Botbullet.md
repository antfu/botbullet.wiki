## [Source code](https://github.com/antfu/botbullet/blob/master/botbullet/botbullet.py)

## Get started
```python
from botbullet import Botbullet

bullect = Botbullet(your_api_token)

def callback(push):
  # You can deal with 'push' here as you want
  print('> {}: {}'.format(push.sender_name, push.body))

# Start listening pushes
bullect.listen_pushes_asynchronously(callback)
```
When pushes come up
```
> Anthony Fu: Hello
> Anthony Fu: World
```