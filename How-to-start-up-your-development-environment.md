# Clojure Bot Startup Guide

### Table of Contens

* [1. Preparation](#1-preparation)
* [2. Starting your development environment](#2-starting-your-development-environment)
* [3. First Steps](#1-first-steps)
* [1. First Steps](#1-first-steps)


## 1. Preparation
This guide will assume you completed the [Clojure & Atom Setup Guide](https://	lemmings.io/clojure-and-atom-editor-setup-40f8f09237b4)

You should also have downloaded the files from [Clojure Vagrant Setup](https://github.com/lemmings-io/clojure) somewhere onto your computer, e.g.:

> macOS/Linux: 
> 
> /Users/silvio/lemmings/clojure/
> 
> Windows:
> 
> C:\Users\silvio\lemmings\clojure
> 

This path will subsequently be called your **vagrant directory**.

Inside your **vagrant directory** there should be a **projects** directory containing the actual project you want to work on, e.g.:

> macOS / Linux: 
> 
> /Users/silvio/lemmings/clojure/projects/02-facebook-example
> 
> Windows:
> 
> C:\Users\silvio\lemmings\clojure\projects\02-facebook-example

This path will subsequently be called your **project directory**. If you don't have a project directory yet, check out the [Facebook Example Project](https://github.com/lemmings-io/02-facebook-example)

**Note:** These paths might look different for you, depending on your operating system, your username or the project you are working on.


To be able to run the **ngrok** command, you have to run 
> vagrant provision

from within your **vagrant directory** once (if you've previously developed a bot, you can probably skip this step)

### 2. Starting your development environment

To develop a bot we need:

* a running **clojure server** (`lein ring server-headless`)
* a running **ngrok instance** (`ngrok http 3000`)
* a [Facebook app](https://developers.facebook.com/apps) with the webhook set to our **ngrok URL**

The **clojure server** and **ngrok** each require a seperate terminal session within your virtual machine. Repeat **Starting a terminal** twice and then proceed to **Starting up the server**.

#### Starting a terminal
1. Start a terminal and change into your **vagrant directory** via the `cd` command.
	
	> macOS / Linux: 
	> 
	> `cd /Users/silvio/lemmings/clojure/`
	
	> Windows:
	> 
	> `cd C:\Users\silvio\lemmings\clojure\`

2. Connect to your virtual machine via
	
	> `vagrant ssh`
		
	to connect to your virtual machine.
	Your Terminal should now look like this:
	![Vagrant Greeting](http://i.imgur.com/wWSJspj.jpg)
	

3. change into your **project directory** via the `cd` command. As you are already inside the **vagrant directory**, you only need to enter the remaining path:

	> `cd projects/02-facebook-example`

--- 

#### Starting up the server
At this point should have two open terminals at your hands. We can now proceed with starting our **clojure server** and running **ngrok**

Start the **clojure server** with the `lein ring server-headless` command. Your terminal should now look like this:

![](http://i.imgur.com/YByIXJS.jpg)

The **clojure server** is now running and will continue to do so until you interrupt it via the ctrl+c command. 

This terminal will show useful informations and errors. If something doesn't work as expected, take a look here and see if you can find out what's wrong with your code. Your server might also crash - in this case you'll have to restart it via the `lein ring server-headless` command.


#### Starting up ngrok

Change to the other terminal where you are already inside your **project directory**. Now run `ngrok http 3000` to start up your **ngrok instance**. Your terminal window should now look like this:

![Running ngrok instance](http://i.imgur.com/Hjrponu.jpg)

Your **ngrok URL** looks similar to this `https://431e1705.ngrok.io` .

### Setting up your webhook
Follow the official [Facebook Guide](https://developers.facebook.com/docs/messenger-platform/guides/setup) to set up your Facebook page and app. It can be useful to create your own testing page & app which you can then reuse for future development of your own bots - before you publish them with their own proper Facebook Page.