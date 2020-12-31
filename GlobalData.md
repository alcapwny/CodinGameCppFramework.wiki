# GlobalData Attribute

## Description
Tags the type as a type that processes global puzzle data. This inserts a Global Data log before outputting the Global Data members.

## Applies To
Class, Struct

## Constructors
### **GlobalData**
No parameters

## Parameters
None

## Example

```
#!csharp
[GlobalData]
public class ChuckNorrisGlobalInputData
{
    public LineString m_Message;
}
```

### Sample Data
```
Chuck Norris' keyboard has 2 keys: 0 and white space.
```