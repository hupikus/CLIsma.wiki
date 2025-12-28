# Intro
**CLIsma** stores all applications in 2 folders.
First location is where default apps are - you could locate it in apps/default/ folder.
All custom apps and their configs are usually in ~/.local/share/CLIsma/custom/apps/external/.

# Structure
Each app has its own folder:

> **coolapp/**
> 
> > **.app**
> > 
> > **coolapp.py**
> > 
> > **icon.asc**
> >
> > **config**

## icon.asc

Icon of your app. Should be 5 characters in width and 3 in height. If size is different or file is missing or corrupted, icon will be replaced with default one.
  As .asc file format is universal for storing text arts in CLIsma, you should specify art size first: height and width.
Example:

```
3 5
/---\
| > |
\___/
```


## .app
Basically, your node config. (Recommended to read about [Node](https://github.com/hupikus/CLIsma/wiki/Node) first)

.app file has its own parse format: value=key

Examples:
```
name="CoolApp"
prefHeight=4
prefWidth=45
```
Arrays is stored like that:
```
array[]=3
array[]=4
array[]=-8.0
```
Which results in array = [3, 4, -8.0].

## config

`config` file contains a preset for your application data.

# Application code

## Getting started

After all this, project is all set. You may have noticed that python file name matches package name. Class name should also match the name.
  For your app to work, your class should:
* Inherit *apphabit*
* Have `__init__(self, id, node, controller, height, width, params)`
* Respond properly to draw(self, delta); abort(self, delta); onresize(self, height, width).

CLIsma desktop does not use multiprocessing or multicores. App should not have blocking code.

To perform expensive operations, pick one option:
* Split your task into small chunks that could execute in process(self, delta) and not harm the processing thread;
* Instantiate a thread using python's builtin *threading* module.


Let's paste this code into coolapp.py:

```python
from type.colors import Colors
from integration.loghandler import Loghandler
from apps.apphabit import apphabit

class coolapp(apphabit):
	def __init__(self, id, node, controller, height, width, params):
		#base
		self.id = id
		self.node = node
		self.controller = controller
		self.height = height
		self.width = width

		#input
		self.input_subscriptions = [controller.MouseEvents, controller.KeyboardEvents]

		Loghandler.Log("Test app initialized")

	def draw(self, delta):
		self.node.clear()
		self.node.appendStr(self.height // 2, 0, "Hello World!".center(self.width, ' '))

	def abort(self):
		pass
```

place your app folder in apps/default/ for test and open CLIsma.

## Details
* Users can set their process() rate to whatever they want.
* You may look at *default* application's code in apps/default folder - it provides very compressed look at the api.