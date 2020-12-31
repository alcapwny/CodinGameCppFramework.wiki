# GroupWithNext Attribute

## Description
Changes the serialization processing so that this member is kept on the same line as the next member. This is contrary to how members are normally serialized - one member per line.

## Applies To
Fields

## Constructors
### **GroupWithNext**
No parameters

## Parameters
None

## Example

```
#!csharp
[FrameData]
public class OnboardingFrameInputData
{
    [GroupWithNext]
    public string m_Enemy1;
    [GroupWithNext]
    public int m_Dist1;
    [GroupWithNext]
    public string m_Enemy2;
    [GroupWithNext]
    public int m_Dist2;
}
```

### Sample Data

```
Nobody 9999 Rock 70
```