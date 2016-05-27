= Creating a widget

The easiest way to start is to download the entire repository and look into the demo folder where you can see and fiddle with working examples.

= Widget options

Here's an example how you would use all of the provided options for your widget (you can specify them in any order):

	var options = { 
		canvas: document.getElementById('canvasId'), 
		spritesheetUrl: '../src/img/decapitator_pot_med.png',
		bgImgUrl: '../src/img/decapitator_background_md.png',
		bounds: {
			left: 8,
			right: 92
		}
	};	


____
*canvas (required)* - Specifies the <canvas> element that you want to instantiate the widget on. The <canvas> can be brought in by using _document.getElementById('canvasId')_.
____

____
*spritesheetUrl (required)* - URL pointing to the sprite sheet from which to draw the knobs.
____

____
*bgImgUrl* - URL pointing to the background image file. In our case the background image contains dial plate (you can see it in demo2.html).
____

____
*verticalDrag* - This is set to _true_ if you want the user to control the knobs by clicking and dragging the mouse up or down. The default value is _false_, which means the knobs are controlled by rotation. If you're using smaller knobs it's probably better to set _verticalDrag_ to _true_.
____

____
*sensitivity* - If you're using _verticalDrag_ you can specify this option. It determines how easy or hard it is to move the knobs by dragging the mouse. The default _sensitivity_ value is 3. If you want the knobs to rotate more easily set it to a lower number and vice-versa.
____

____
.*bounds* - Sets the limits on how far to the left or to the right the knob can be turned. This is only a visual thing, the value of the knob still ranges from 0 to 100.
	left     - left bound  (min. and default values are 0)
	right    - right bound (max. and default values are 100)
____

= Widget methods
____
.*.getValue()*
Returns the potentiometer value. (Potentiometer's value ranges from 0 to 100).
____

____
.*.setValue(value)*
Sets the potentiometer's value and positions it properly.

_value_ - Integer value from 0 to 100.
____


= Widget events
____
.*potValueChanged*
Whenever the pot's value is changed it will emit this event.
____

____
.*potDoubleClick*
This event is emitted if the user double-clicks a pot widget (the double-click must be performed precisely on the knob, not outside of it or near it).
____

You can listen to these events like this:

	document.addEventListener('potDoubleClick', function(event) {
		var sourceValue    = event.srcValue;
		var eventEmitterId = event.srcId;
	}, false);

The event object itself comes with 2 (relevant) properties - _srcValue_ and _srcId_.

_event.srcValue_ - gives us the numeric value (0-100) of the knob that's emitting the event.

_event.srcId_ - gives us the _id_ of the <canvas> element whose knob is emitting the event.