You can use const string in a switch, but not a static readonly string

***

A const field can only be initialized at the declaration of the field.

A readonly field can be initialized either at the declaration or in a constructor.
Therefore, readonly fields can have different values depending on the constructor used.

***

A const field is a compile-time constant,
the readonly field can be used for runtime constants as in the following [example](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/readonly)

`public static readonly uint timeStamp = (uint)DateTime.Now.Ticks;`

***

[Immutable](https://blogs.msdn.microsoft.com/ericlippert/2007/11/13/immutability-in-c-part-one-kinds-of-immutability/)

C# allows you to declare truly immutable named fields with the const keyword. The compiler ensures that the only things that are allowed to go into const fields are truly immutable things – numbers, strings, null.