# Array Attribute

## Description
Tags the member as an array which has up to 2 dimensions. The ArrayAttribute parameter types will determine if the dimensions are fixed size or whose size depends on another member. Each dimension can have a different type. This member will be converted into an array and should not be declared as such. The members on which the dimension size depends should be serialized before the array.

## Applies To
Fields

## Constructors
### **ArrayAttribute(string arraySizeFieldName)**
Creates a 1d array. Pass in the name of the member to be used as the array size.

### **ArrayAttribute(uint arraySize)**
Creates a 1d array. Pass in the size of the array.

### **ArrayAttribute(string arrayXSizeFieldName, string arrayYSizeFieldName)**
Creates a 2d array. Pass in the name of the members to be used as the dimension sizes.

### **ArrayAttribute(uint arrayXSize, uint arrayYSize)**
Creates a 2d array. Pass in the size for both dimensions.

### **ArrayAttribute(uint arrayXSize, string arrayYSizeFieldName)**
Creates a 2d array. Pass in the size of the x dimension and the name of the member to used as the y dimension.

### **ArrayAttribute(string arrayXSizeFieldName, uint arrayYSize)**
Creates a 2d array. Pass in the the name of the member to used as the x dimension and the size of the y dimension.

## Parameters
### **string arraySizeFieldName**
arraySizeFieldName should be the name of an integer field that is serialized before the tagged member.

### **uint arraySize**
arraySize is an unsigned integer that represents the size of the array.

## Example

```c#
[GlobalData]
public class HorseRacingDualsGlobalInputData
{
    public int m_HorseCount;

    [Array("m_HorseCount")]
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


## Example

```c#
[FrameData]
public class DescentFrameInputData
{
    [Array(8)]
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