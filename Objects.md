# Objects

## Patches


## Abstract objects

An object is called *abstract* when one of its members was not assigned a value. Abstract objects cannot be assigned as values to a member (but can be set as types). The values have to be specified by a derived object.

From a non-technical viewpoint, abstract objects are templates for the ingame objects players eventually interact with. An example is the abstract object `Unit()` used in the openage engine. For example, `Unit()` contains the members `hp` and `name`, but does not define values for them. That way we can guarantee that an ingame object derived from `Unit()` always provides the members `hp` and `name` and has also assigned values for them.
 
## Nested Objects

