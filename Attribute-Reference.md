# Attribute Reference

List of C# attributes supported by the ***CGF*** code generator.

Attribute | Applies To | Description
-|-|-
[[Serialize]]         | Classes, Structs, Enums | By default code generation will apply to all discovered types. The Serialize attribute allows for additional serialization behavior.
[[GlobalData]]        | Classes, Structs        | Tags the type as a type that processes global puzzle data.
[[FrameData]]         | Classes, Structs        | Tags the type as a type that processes frame puzzle data, or data that is fed every turn.
[[VariableSizeArray]] | Fields                  | Tags the member as an array whose size depends on another member.
[[FixedSizeArray]]    | Fields                  | Tags the member as an array of a fixed size.
[[ArrayAttribute]]    | Fields                  | Tags the member as an array which has up to 2 dimensions. Parameter type will determine if dimensions are fixed size or whose size depends on another member.
[[GroupWithNext]]     | Fields                  | Changes the serialization processing so that this member is kept on the same line as the next member.