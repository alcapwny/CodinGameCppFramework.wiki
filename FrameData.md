# FrameData Attribute

## Description
Tags the type as a type that processes frame puzzle data, or data that is fed every turn. This inserts a Frame Data log before outputting the Frame Data members.

## Applies To
Class, Struct

## Constructors
### **FrameData**
No parameters

## Parameters
None

## Example

```
#!csharp
[FrameData]
public class PowerOfThorFrameInputData
{
    public int m_RemainingTurns;
}
```

### Sample Data

```
14
```