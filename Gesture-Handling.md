 This page describes the functionality of script(s) responsible for gesture recognition and their distribution to game objects. This approach allows us to handle user input on one global place, which saves both code space and computational time. The whole concept of distribution follows the _Observer_ pattern.

### Usage

 First, you should create an empty game object, attach _GestureHanlder_ script to it and configure the recognition constants, if your project doesn't contain one already. 

 The recognition constants are the following:

* _ReactionTimeThreshold_
  * the minimal time user has to hold finger on screen before _Drag_ or _Hold_ is recognized
  * the maximal time user can hold finger on display to be recognized as a _Tap_
  * recommended value: **1,0**
* _TapDifferenceTimeThreshold_
  * the maximal time that can pass in between multiple _Taps_ in a _Tap_ gesture
  * recommended value: **0,1** (unless you need multiple taps)
* _StationaryTimeThreshold_
  * the maximal time that can _Drag_ gesture remain stationary before it ends and new _Hold_ gesture starts
  * recommended value: **0,4**
* _StationaryDistanceThreshold_
  * the maximal distance user can move their finger during _Hold_ gesture before it ends and new _Drag_ gesture starts
  * recommended value: **10**

 Afterward, let the control script of the game object, which should receive notifications about gestures, implement _IGestureListener_ interface. This consist of two methods: _OnGestureStart(Gesture)_ and _OnGestureEnd(Gesture)_, which will execute once a gesture is recognized (resp. it ends).

 You will also need to add public property referencing the global _GestureHandler_ to the control script. When you have the reference available, you should call _GestureHandler.RegisterListener( this )_ as a part of the initialization. This method call will make the control script receive gesture notifications.

 If you ever need for a game object to stop listening to gesture notifications, call _GestureHandler.UnregisterListener( this )_.

 Every gesture has its type, which should be used for safe casting it to associated object. If you need to find more about the methods and properties of all gesture types, please see _Gesture_ script for specific classes and their code documentation.

### References scripts

* _UserInput/_
  * _Gesture.cs_
  * _IGestureListener.cs_
  * _GestureHandler.cs_

### Functionality

 Currently, we can recognize four types of gestures:

* **One finger**
  * _Tap_ (single or multiple touch and fast release)
  * _Hold_ (touch and release after a long while)
  * _Drag_ (touch, move, and release)
* **Two fingers**
  * _Pinch_ (as drag but with two fingers)

 If you need to recognize another gesture, please implement new class extending the abstract _Gesture_ class and link it to the _GestureHandler_ state machine. You can find more documentation and inspiration in code inside _Gesture_ script.

 _GestureHandler_ processes the recognition of gestures using its state machine (SM). The SM starts in the _Idle_ state. If new touch is recognized, it will move to the _Gathering_ state.

 The _Gathering_ state will wait for the amount of time specified by the _ReactionTimeThreshold_ property unless the touch registered in the _Idle_ state ends. If that happens, it will automatically transition to the _Tap_ state. After this amount of time passes, SM will identify the gesture and transition to the associated state by following rules:

* if there are two or more touches on display -> _Pinch_ state
* if there is only one touch on the display
  * if the touch has ended -> _Tap_ state
  * if the touch mas moved more than _StationaryDistanceThreshold_ -> _Drag_ state
  * else -> _Hold_ state

 At this moment SM will register the gesture by calling _OnGestureStart(Gesture)_ on all registered listeners. SM will call the method _OnGestureEnd(Gesture)_ after it finds out, that gesture ended (user lifted their finger off the display).

 In the _Tap_ state, SM will wait for the amount of time specified by the _TapDifferenceTimeThreshold_ property. If the system registers an additional tap, the _TapCount_ property will increase, and SM will repeat this step. Otherwise, the _Tap_ gesture ends.
 
 While in the _Hold_ state, SM will keep track of how far user navigated their finger from the point of the first contact with the screen. If this distance exceeds the _StationaryDistanceThreshold_, SM will end the _Hold_ gesture and start new _Drag_ gesture with the same touch data.

 If the user stops moving their finger while in the _Drag_ state, SM will start a timer. If the value of this timer exceeds the _StationaryTimeThreshold_ property, SM will end the _Drag_ gesture and start new _Hold_ gesture with the same data. If the user moves their finger before the value of timer reaches the _StationaryTimeThreshold_ property, SM will reset the timer.

 After any gesture terminates and is not replaced by another one (_Drag_ and _Hold_ state), SM will check, how many touches remain on the screen. If there is at least on touch, SM will transition to the _Gathering_ state. Otherwise, it will fall back to the _Idle_ state and wait for more touches.