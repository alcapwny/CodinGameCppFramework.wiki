# Extend Attribute

## Description
This attribute is used to allow you to add custom code to a serialized type as well as optionally override the serialization code.

It instructs the code generator to create a base class for the type and the skeleton of the extensible type. The name of the base class will be the type's name appended by ***_Generated***. The extensible type will inherit from the base class. By default the base class will contain the members and the serialization code. The serialization code can be customized in the extensible type when the appropriate flags are specified.

The skeleton of the extensible type will be created in the corresponding .user.inl file only if the .user.inl hasn't been modified by hand. If it has the options are either to remove the .user.inl file to have it recreated or to manually add the new type. See the example below for inspiration or create the type in a new file to have the code generated for you.

## Applies To
Class, Struct

## Constructors
### **ExtendAttribute()**
Defaults SerializeFlags to SerializeFlags::None.

### **ExtendAttribute(SerializeFlags flags)**
Pass in a SerializeFlags to determine the serialization behavior.

## Parameters
### **SerializeFlags flags**

SerializeFlags | Description
-|-
None           | Default extended type created. Serialization code will be generated.
Custom         | Used when custom serialization code is needed for the type. Serialization code will not be generated.
CustomFullLine | Used when custom serialization code is needed for the type AND the type is responsible for parsing/outputting a full line. See the provided LineString as an example. Serialization code will not be generated.

## Example
### Declared Type in .cs
```c#
[Extend(SerializeFlags.CustomFullLine)]
public class LineString
{
    public string m_String;
}
```

### Generated Type in .h
```cpp
class LineString_Generated
{
public:
    std::string m_String;
};
```

### Generated Type in .user.inl
```cpp
class LineString : public LineString_Generated
{
public:
    friend std::istream& operator>>(std::istream& inputStream, LineString& lineString);
    friend std::ostream& operator<<(std::ostream& outputStream, const LineString& lineString);

};

/////////////////////////////////////////////////////////////////////////////////////
// LineString
std::istream& operator>>(std::istream& inputStream, LineString& lineString)
{


    return inputStream;
}

std::ostream& operator<<(std::ostream& outputStream, const LineString& lineString)
{


    return outputStream;
}
```