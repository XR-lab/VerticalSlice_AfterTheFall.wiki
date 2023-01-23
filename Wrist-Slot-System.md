### Hier volgt de documentation van de Wrist Slot System.

# Functional Design
The Wrist Slot System lets you store items behind your wrists. When you hold an object in your left hand, near your right hand, and release it. It is put into your right hand. You can take it out too. There's a vibration that indicates to you that it's in-range to be put in.

# Technical Design
There've been added 4 additional functions, "TakeWithLeft", "TakeWithRight", "PutWithLeft", "PutWithRight".  
In the standard EVENT GRAPH, in the EVENT "EnhancedInputAction IA_Grab_Left", a node had been added to the "Started" trigger, calling "TakeWithLeft". And after releasing, "PutWithLeft" is called.  
In the standard EVENT GRAPH, in the EVENT "EnhancedInputAction IA_Grab_Right", a node had been added to the "Started" trigger, calling "TakeWithRight". And after releasing, "PutWithRight" is called.  
The function "GetGrabComponentNearMotionController" has been modified, so that items that are currently being stored in either of the hands, are ignored, and excluded out of the foreach loop. Thus they cannot be picked up by the same hand they're stored in.
