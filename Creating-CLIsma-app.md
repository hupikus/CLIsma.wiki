# Intro
In **CLIsma**, custom apps are the same as built-in ones.
Developer only need to call prepared public methods to define behavior of the app.

# Structure
Each app have its own folder:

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

`config` file contains a preset for your application data. Unused yet.

# Application code

## Getting started

Once project is set up, it's time to write code. Main python file is the file that has class with the same name inside.
  To work, your class should:
* Inherit *apphabit*
* Have minimal *__init__()*
* Not have locking code. Otherwise you'll freeze the whole desktop. 
CLIsma desktop is trusting to it's applications to work faster on old PC'S.

## Bare bones

Your app logic is placed into 2 functions: *draw()* and *process()*
In *draw()*, you draw interface, in *process()*, you place loop logic.
  Do not rely on a constant tick rate. User chooses they own rate. It is common to have TPS lower than FPS.