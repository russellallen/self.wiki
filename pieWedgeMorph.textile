Make a pieWedgeMorph, taken from the Self 4.1 tutorial.

1. `New shell`
1. `circleMorph copy` `Get it`
1. middle-click/menu-click 
1. pin the menu
1. Add slot `percent <- 33.0`
1. Add slot `startAngle <- 0`
1. Add slot `amount <- 10`
1. `Show Morph` to show pie wedge morph. It is still a circle. Not a pie wedge. Yet.
1. right-click/blue-menu the morph 
1. click `Move to Own Window` (If you have a separate window, messing up the draw method won't crash the window you are developing in)
1.


Add the following slots to the object:

	baseDrawOn: canvas = (| r. |
		"X bug: zero span angle draws full circle!"
		percent = 0 ifTrue: [ ^self ]. 
		"X bug: fillArc sometimes goes one pixel out of bounds"
		r: baseBounds indent: 1. 
		canvas
			fillArcWithin: r 
			From: startAngle 
			Spanning: spanAngle
			Color: color.
		self
	).

	spanAngle = (  3.6 * percent ).