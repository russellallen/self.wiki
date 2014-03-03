## Install & start
1. Download the DMG installer
1. Copy 'Self Control' to 'Applications' as indicated
1. Copy 'Clean.snap' to your working directory (I have a folder in my home directory called 'Self')
1. Launch 'Self Control'
1. Open/run 'Clean.snap' using 'Self Control'

![Self 'shell' outliner.](http://handbook.selflanguage.org/4.5/_images/Pgm_Env_Image1.png)
![shell with evaluator present](http://handbook.selflanguage.org/4.5/_images/Pgm_Env_Image2.png)
## Getting started
1. Type '`globals`' (without the quotes) in the shell.
1. Click the '**Get it**' button to make the 'globals' outliner to appear.
1. Click the twisty (right pointing triangle) on the globals outliner to expand.
1. Click the '_applications_' twisty to see what is loaded.  



## Loading a self file/application
1. download the self repository from https://github.com/russellallen/self (download the zip file, or clone it to a convenient folder )
1. In the shell type: `'_path/to_/webServer.self' runScript ` (with the quotes). probably ending something like `self/objects/applications/webBrowser/webBrowser.self`
1. Click the '**Do it**' button
This will load the webBrowser.self application.  If you open the 'globals' object, then open the applications twisty you should be able to see it at the end of the list of applications

## Using an application
1. In the 'glabals' outliner click the [=]  widget  (little square with two horizontal lines) to the right of 'webServer' (remember to open '_applications_') to open the 'webServer' outliner.
1. Click the twisty in the 'webServer' outliner.
1. click the _tests_ twisty
1. take a look at some examples
1. click the [E] widget at the top-right of the webBrowser outliner to open a 'evaluator'
1. Type `'http://www.google.com/' asURL getPageForUser`
1. Click the '**Do it**' button
At this point everything goes bad because this is not a modern web browser, and it apparently predates javascript :) and CSS.  Do not be sad. you have successfully loaded a _**Self**_ application and run it.

Big thanks to Russell Allen for his assistance today. His email below has some important pointers moving forward.


***

On Monday, 3 March 2014, Russell Allen [via Self] <ml-node+s2190606n7572631h93@n2.nabble.com> wrote:
Hi Stephen, 

Self stores its source code in .self files using what it calls the Transporter. You can read a technical description of how the Transporter works at 

http://handbook.selflanguage.org/4.5/howtoprg.html#the-transporter

but in short it writes out sets of slots as text files, which can then be read back in. 

The standard Self world is build from the GitHub sources at github.com/russellallen/self 

You can read how to build your own world at 

http://handbook.selflanguage.org/4.5/buildworld.html

The GitHub repo has other code/libraries in it which aren't part of the standard world. If you have cloned the repo, you can load these from the Shell with 'Do It' with the message runScript sent to the path, eg 

'path/to/webserver.self' runScript 

This will probably load something interesting into the Applications category of the 'globals' object. 

At this point almost all of the interesting Self code is in the main GitHub repository rather than third party repositories. 

Russell 