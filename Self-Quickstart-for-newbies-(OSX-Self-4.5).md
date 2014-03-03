# Install & start
1. Download the DMG installer
1. Copy 'Self Control' to 'Applications' as indicated
1. Copy 'Clean.snap' to your working directory (I have a folder in my home directory called 'Self')
1. launch 'Self Control'
1. open/run 'Clean.snap' using 'Self Control'

# Getting started
1. type 'globals' (without the quotes) in the shell
1. click 'Get it'
1. click the twisty (right pointing triangle) on the globals thing to expand.
1. 

# Loading a self file/application
1. In the shell type 
   'path/to/webserver.self' runScript 
1. Click Do it'

This will probably load something interesting into the Applications category of the 'globals' object. 



----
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
