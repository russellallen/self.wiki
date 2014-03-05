Hi, 

This is how I loaded the module; skip this if you have the standard image.

I'd already manually loaded idealGas.self, before I saw the helpful email from ardeujho. You shouldn't need to do this as it should already be in the image.  I leave it in in case you are using an image that doesn't include it.

1. copy idealGas.self from https://github.com/russellallen/self/tree/master/objects/ui2 to my machine
1. `'/Users/spdegabrielle/Development/self/github/gasTank/idealGas.self' runScript` press `Do it`

Normally you can just **start here**:

1. in the shell type `gasTank` then press `Get it` to get the outliner
1. middle-click(ctrl-click on OSX) the outliner and choose `Show Morph`
1. Press the “E” button on the outline to get an evaluator
1. type `start` and press `Do it` to start running the gas tank. (you will get a square to place on the workspace, but any atoms bouncing around yet.)
1. type `addAnAtom` and press `Do it` to add an atom. (Nice big fat been atom bounces around.)
1. resize the morph by right clicking (cmd-Click on OSX) on it and choose 'resize' from the context menu.
1. add more atoms as per step 5
1. click the twisty on the gasTank outliner to see more methods
1. try `removeAnAtom` and press `Do it` to remove an atom.

A good suggestion: 
> An exercise for you would be to create some buttons that do these method calls (start, stop, addAnAtom) when clicked. You can them embed those buttons in a row morph. Then embed that row morph and the gas tank in a column morph to get a single "Gas Tank" widget with controls.
 


***


> On Tue, Mar 4, 2014 at 10:20 AM, ardeujho wrote:
>  

> Yes, it should be in the image. Look for 'gasTank'. You can do this from the 'Shell' in the Desktop UI by typing 'gasTank' and then pressing 'Get It'. This gives you an outliner for it. Middle click that and choose 'Show Morph'.
>  
> You'll see a rectangle outline on the desktop. From the outliner, press the 'E' in the top right of the outliner (it's the "^ E x' part) to get a shell for that object. In that type 'start' and press 'Do It' to start running the gas tank. you won't seen anything until you add an atom.
>  
> To add an atom do 'addAnAtom' in the evaluator and press 'Do It'. Do this multiple times. You can resize the morph by right clicking on it and choose 'resize'.
>  
> An exercise for you would be to create some buttons that do these method calls (start, stop, addAnAtom) when clicked. You can them embed those buttons in a row morph. Then embed that row morph and the gas tank in a column morph to get a single "Gas Tank" widget with controls.
I'm sure one of the videos on self show this  - does anyone know which one and at what time in the video it is shown?