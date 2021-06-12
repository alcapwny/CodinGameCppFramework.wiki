**This page is deprecated and will be replaced by [[Extend]]. Should be updated in the next few days.**

# Serialize Attribute

## Description
By default code generation will be applied to all discovered types. The Serialize attribute can added to types to allow for custom serialization behavior.

## Applies To
Class, Struct, Enum

## Constructors
### **Serialize(SerializeFlags flags)**
Pass in a SerializeFlags to determine the serialization behavior.

## Parameters
### **SerializeFlags flags**

SerializeFlags | Description
-|-
Callback         | Used when custom serialization code is needed for the type.
CallbackFullLine | Used when custom serialization code is needed for the type AND the type is responsible for parsing/outputting a full line. See the provided LineString as an example.

## Example

```c#
[Serialize(SerializeFlags.CallbackFullLine)]
public class LineString
{
    public string m_String;
}
```