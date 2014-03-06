There are at least ??? ways to make a button

1. getting a button from the factory and giving it a method to call (details below)
1. use the core sampler to 'Yank it out' the Send button from the the middle-click menu 

## 1. using the factory
1) Drag a button from the factory window on top of the has tank morph.
2) Middle click the button and click 'set target'. This sets the target to the gas tank.
3) Drag the button off the tank.
4) Open an outliner for the button (right click, open outliner).
5) Click the 'E' to get an evaluator.
6) type `script: 'target addAnAtom'`
7) Click `Do it`
 

***
On Wed, Mar 5, 2014 at 9:50 PM, ardeujho wrote:
The basic steps for making a button are:
 
1) Drag a button from the factory window on top of the has tank morph.
2) Middle click the button and click 'set target'. This sets the target to the gas tank.
3) Drag the button off the tank.
4) Open an outliner for the button (right click, open outliner). Click the 'E' to get an evaluator. Run:
      'script: 'target addAnAtom'
 
Now when you press the button it will call 'addAnAtom' on the target, that being the gas tank.