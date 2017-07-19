# Building ObEngine

## Reasons to build it

Let's begin with that : Why should I compile the engine myself rather than downloading the existing executables ?

Here are some reasons : 
- You want to contribute to the engine
- You want to see how is it made
- You want to tweak the engine or add your own C++ code in it
- You like to build everything yourself
- You want some extended debug possibilities

## Getting the Engine


### Direct Download Method

To get the engine source on Windows there's multiple possibilities, the simplest one is to download the source directly from Github with the "Download Zip" button
![Download Zip](https://raw.githubusercontent.com/Sygmei/ObWiki/master/Building/dzip.PNG)

Dezip it somewhere and that's it !

### Git Clone Method

This method is maybe a bit more difficult but it will be way better to get the engine updates later ! (As you will only need to do a `git pull` command to get the latest updates !

First of all you need a Git Client (If you don't already have one of course).

___

#### On Windows

Here are some cool git clients for Windows : 
- [Cmder](http://cmder.net/) (Choose the (With git-for-windows) version)
- [Git-SCM](https://git-scm.com/download/win)

Once downloaded / installed, open the git client.

#### On Linux

You can install git through your favorite package manager.

For example on Debian / Ubuntu you can do a `sudo apt-get install git`

___

Once you have your Git Client, navigate to the folder you want the engine to be downloaded to (Using cd commands).

Then, type the following command in the console : `git clone https://github.com/Sygmei/ObEngine`

It will take some time to download everything so be patient :) 

To get the latest updates, go to the folder where you cloned the engine (With your Git Client) and issue a `git pull` command.

