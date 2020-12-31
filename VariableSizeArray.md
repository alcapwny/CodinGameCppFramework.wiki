# VariableSizeArray Attribute

## Description
Tags the member as an array whose size depends on another member. This member will be converted into an array and should not be declared as such. The member on which the size depends should be serialized before the array.

## Applies To
Fields

## Constructors
### **VariableSizeArray(string arraySizeFieldName)**
Pass in the name of the member to be used as the array size.

## Parameters
### **string arraySizeFieldName**
arraySizeFieldName should be the name of an integer field that is serialized before the tagged member.

## Example

```
#!csharp
[GlobalData]
public class HorseRacingDualsGlobalInputData
{
    public int m_HorseCount;

    [VariableSizeArray("m_HorseCount")]
    public int m_Horses;
}
```

### Sample Data

```
3
5
8
9
```