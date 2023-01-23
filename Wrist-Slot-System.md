### Hier volgt de documentation van de Wrist Slot System.

# Functional Design
The Wrist Slot System lets you store items behind your wrists. When you hold an object in your left hand, near your right hand, and release it. It is put into your right hand. You can take it out too. There's a vibration that indicates to you that it's in-range to be put in.

# Technical Design
There've been added 4 additional functions, "TakeWithLeft", "TakeWithRight", "PutWithLeft", "PutWithRight". These functions regulate storing, and un-storing items from both of your hands. There's 2 variables for the item currently stored in your left hand, and your right hand.  
  
In the standard EVENT GRAPH, in the EVENT "EnhancedInputAction IA_Grab_Left", a node had been added to the "Started" trigger, calling "TakeWithLeft". And after releasing, "PutWithLeft" is called. The same is true for the right hand counterparts.  
  
The function "GetGrabComponentNearMotionController" has been modified, so that items that are currently being stored in either of the hands, are ignored, and excluded out of the foreach loop. Thus they cannot be picked up by the same hand they're stored in.
  
For items to be stored this way, they require the AC_Storeable component. In this component, a function "Store" is called, that scales the object when it's stored, different values can be given, for the scale.