# Component/component.py
```Help on module component:

NAME
    component

FILE
    /Users/gillett/Code/Component/component.py

CLASSES
    __builtin__.object
        Component
        Object
    DotDict
    Event
    
    class Component(__builtin__.object)
     |  Methods defined here:
     |  
     |  __init__(self, obj)
     |  
     |  __repr__(self)
     |  
     |  __str__(self)
     |  
     |  attach_event(self, keyword, callback)
     |  
     |  detach_event(self, _hash)
     |  
     |  dispatch_event(self, event)
     |  
     |  dumpstate(self)
     |  
     |  notify(self, event)
     |  
     |  remove_events(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class DotDict
     |  Methods defined here:
     |  
     |  __getitem__(self, key)
     |  
     |  __init__(self, d={})
     |  
     |  __setitem__(self, key, item)
     |  
     |  items(self)
    
    class Event
     |  Methods defined here:
     |  
     |  __init__(self, keyword, data)
     |  
     |  __repr__(self)
    
    class Object(__builtin__.object)
     |  Methods defined here:
     |  
     |  __delitem__(self, key)
     |  
     |  __getattr__(self, name)
     |  
     |  __getitem__(self, key)
     |  
     |  __init__(self)
     |  
     |  __len__(self)
     |  
     |  __repr__(self)
     |  
     |  __setitem__(self, key, value)
     |  
     |  attach_component(self, name, component, *initargs)
     |  
     |  detach_component(self, name)
     |  
     |  dispatch_event(self, event)
     |  
     |  dumpstate(self)
     |  
     |  get_component(self, name)
     |  
     |  notify(self, event)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

FUNCTIONS
    load_stuff(modulename)
    
    sign(n)
    
    test()
    
    void(*args, **kwargs)
    
    vproj(v1, v2)

DATA
    constants = None
    keyconfig = None
```
# Component/components.py
```Help on module components:

NAME
    components

FILE
    /Users/gillett/Code/Component/components.py

CLASSES
    __builtin__.object
        Reaction
    component.Component(__builtin__.object)
        Delay
        EventHandler
        InputController
        PhysicsComponent
        PositionComponent
        ProximitySensor
        Repeater
        SimpleSprite
        SpriteFromImage
    
    class Delay(component.Component)
     |  Causes an event after a specified delay,
     |  assuming that update gets called every frame.
     |  
     |  Method resolution order:
     |      Delay
     |      component.Component
     |      __builtin__.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, obj, timeout, event, data={})
     |  
     |  update(self, **kwargs)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from component.Component:
     |  
     |  __repr__(self)
     |  
     |  __str__(self)
     |  
     |  attach_event(self, keyword, callback)
     |  
     |  detach_event(self, _hash)
     |  
     |  dispatch_event(self, event)
     |  
     |  dumpstate(self)
     |  
     |  notify(self, event)
     |  
     |  remove_events(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from component.Component:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class EventHandler(component.Component)
     |  Handles events. A collection of reactions
     |  
     |  Method resolution order:
     |      EventHandler
     |      component.Component
     |      __builtin__.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, obj)
     |  
     |  add_hold(self, hear, react, callback)
     |  
     |  add_tap(self, hear, react, callback)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from component.Component:
     |  
     |  __repr__(self)
     |  
     |  __str__(self)
     |  
     |  attach_event(self, keyword, callback)
     |  
     |  detach_event(self, _hash)
     |  
     |  dispatch_event(self, event)
     |  
     |  dumpstate(self)
     |  
     |  notify(self, event)
     |  
     |  remove_events(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from component.Component:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class InputController(component.Component)
     |  Method resolution order:
     |      InputController
     |      component.Component
     |      __builtin__.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, obj)
     |  
     |  keydown(self, **kwargs)
     |  
     |  keyup(self, **kwargs)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from component.Component:
     |  
     |  __repr__(self)
     |  
     |  __str__(self)
     |  
     |  attach_event(self, keyword, callback)
     |  
     |  detach_event(self, _hash)
     |  
     |  dispatch_event(self, event)
     |  
     |  dumpstate(self)
     |  
     |  notify(self, event)
     |  
     |  remove_events(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from component.Component:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class PhysicsComponent(component.Component)
     |  Method resolution order:
     |      PhysicsComponent
     |      component.Component
     |      __builtin__.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, obj, **kwargs)
     |  
     |  accel(self, dv=None, dir=None)
     |  
     |  change_gravity(self, g=None)
     |  
     |  collide(self, **kwargs)
     |  
     |  collidelist(self, **kwargs)
     |  
     |  kick(self, dv=vector with components [0, 0], restrict_velocity=True)
     |  
     |  move(self, dx=None, dy=None, dr=None, **kwargs)
     |  
     |  reset(self, x, y, vx, vy)
     |  
     |  toggle_gravity(self)
     |  
     |  turn(self, d0)
     |  
     |  update(self, **kwargs)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from component.Component:
     |  
     |  __repr__(self)
     |  
     |  __str__(self)
     |  
     |  attach_event(self, keyword, callback)
     |  
     |  detach_event(self, _hash)
     |  
     |  dispatch_event(self, event)
     |  
     |  dumpstate(self)
     |  
     |  notify(self, event)
     |  
     |  remove_events(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from component.Component:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class PositionComponent(component.Component)
     |  Method resolution order:
     |      PositionComponent
     |      component.Component
     |      __builtin__.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, obj, pos=(0, 0))
     |  
     |  reset(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  x
     |  
     |  y
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from component.Component:
     |  
     |  __repr__(self)
     |  
     |  __str__(self)
     |  
     |  attach_event(self, keyword, callback)
     |  
     |  detach_event(self, _hash)
     |  
     |  dispatch_event(self, event)
     |  
     |  dumpstate(self)
     |  
     |  notify(self, event)
     |  
     |  remove_events(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from component.Component:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class ProximitySensor(component.Component)
     |  Method resolution order:
     |      ProximitySensor
     |      component.Component
     |      __builtin__.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, obj, group, r)
     |  
     |  update(self, **kwargs)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from component.Component:
     |  
     |  __repr__(self)
     |  
     |  __str__(self)
     |  
     |  attach_event(self, keyword, callback)
     |  
     |  detach_event(self, _hash)
     |  
     |  dispatch_event(self, event)
     |  
     |  dumpstate(self)
     |  
     |  notify(self, event)
     |  
     |  remove_events(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from component.Component:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class Reaction(__builtin__.object)
     |  Methods defined here:
     |  
     |  __init__(self, f)
     |  
     |  __str__(self)
     |  
     |  defend(self, f)
     |  
     |  defhold(self, f)
     |  
     |  defstart(self, f)
     |  
     |  ----------------------------------------------------------------------
     |  Static methods defined here:
     |  
     |  void(*args, **kwargs)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class Repeater(component.Component)
     |  Repeatedly broadcasts an event every n ticks
     |  
     |  Method resolution order:
     |      Repeater
     |      component.Component
     |      __builtin__.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, obj, keyword, n=1, data={})
     |  
     |  update(self, **kwargs)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from component.Component:
     |  
     |  __repr__(self)
     |  
     |  __str__(self)
     |  
     |  attach_event(self, keyword, callback)
     |  
     |  detach_event(self, _hash)
     |  
     |  dispatch_event(self, event)
     |  
     |  dumpstate(self)
     |  
     |  notify(self, event)
     |  
     |  remove_events(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from component.Component:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class SimpleSprite(component.Component)
     |  Method resolution order:
     |      SimpleSprite
     |      component.Component
     |      __builtin__.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, obj, size, color=(128, 128, 128))
     |  
     |  update(self, **kwargs)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from component.Component:
     |  
     |  __repr__(self)
     |  
     |  __str__(self)
     |  
     |  attach_event(self, keyword, callback)
     |  
     |  detach_event(self, _hash)
     |  
     |  dispatch_event(self, event)
     |  
     |  dumpstate(self)
     |  
     |  notify(self, event)
     |  
     |  remove_events(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from component.Component:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class SpriteFromImage(component.Component)
     |  Simple sprite from an image that supports rotation
     |  
     |  Method resolution order:
     |      SpriteFromImage
     |      component.Component
     |      __builtin__.object
     |  
     |  Methods defined here:
     |  
     |  __init__(self, obj, imagepath)
     |  
     |  update(self, **kwargs)
     |  
     |  ----------------------------------------------------------------------
     |  Methods inherited from component.Component:
     |  
     |  __repr__(self)
     |  
     |  __str__(self)
     |  
     |  attach_event(self, keyword, callback)
     |  
     |  detach_event(self, _hash)
     |  
     |  dispatch_event(self, event)
     |  
     |  dumpstate(self)
     |  
     |  notify(self, event)
     |  
     |  remove_events(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors inherited from component.Component:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

FUNCTIONS
    load_stuff(modulename)

DATA
    constants = None
    keyconfig = None
```