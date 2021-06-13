**This page is out of date. Should be updated in the next few days.**

# Attribute Reference

List of C# attributes supported by the ***CGF*** code generator.

Attribute | Applies To | Description
-|-|-
[[Extend]]            | Classes, Structs        | This attribute is used to allow you to add custom code to a serialized type as well as optionally override the serialization code.
[[GlobalData]]        | Classes, Structs        | Tags the type as a type that processes global puzzle data.
[[FrameData]]         | Classes, Structs        | Tags the type as a type that processes frame puzzle data, or data that is fed every turn.
[[Array]]             | Fields                  | Tags the member as an array which has up to 2 dimensions. Parameter type will determine if dimensions are fixed size or whose size depends on another member.
[[GroupWithNext]]     | Fields                  | Changes the serialization processing so that this member is kept on the same line as the next member.