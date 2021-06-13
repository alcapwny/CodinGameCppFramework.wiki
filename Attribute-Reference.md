**This page is out of date. Should be updated in the next few days.**

# Attribute Reference

List of C# attributes supported by the ***CGF*** code generator.

Attribute | Applies To | Description
-|-|-
[[Extend]]            | Classes, Structs        | Instructs the code generator to create a base class for the type and the skeleton of the extensible type. By default the base class will contain the members and the serialization code. This allows for user code to be added to the type as desired. [[Extend]] also allows for custom serialization code.
[[GlobalData]]        | Classes, Structs        | Tags the type as a type that processes global puzzle data.
[[FrameData]]         | Classes, Structs        | Tags the type as a type that processes frame puzzle data, or data that is fed every turn.
[[Array]]             | Fields                  | Tags the member as an array which has up to 2 dimensions. Parameter type will determine if dimensions are fixed size or whose size depends on another member.
[[GroupWithNext]]     | Fields                  | Changes the serialization processing so that this member is kept on the same line as the next member.