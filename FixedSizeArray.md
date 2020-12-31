# FixedSizeArray Attribute

## Description
Tags the member as an array of a fixed size. This member will be converted into an array and should not be declared as such.

## Applies To
Fields

## Constructors
### **FixedSizeArrayAttribute(uint arraySize)**
Pass in the size of the array.

## Parameters
### **uint arraySize**
arraySize is an unsigned integer that represents the size of the array.

## Example

```
#!csharp
[FrameData]
public class DescentFrameInputData
{
    [FixedSizeArray(8)]
    public int m_MountainHeight;
}
```

### Sample Data

```
9
8
7
3
6
5
2
4
```