Stylet Coding Standards
-----------------------

 - Namespaces, classes, methods, and public/protected properties should be in PamelCase.
 - Private fields should be in camelCase, *unless* they are the backing field for a property, in which case they should be in \_camelCaseWithLeadingUnderscore.
 - Public/protected fields are not allowed, and private properties are discouraged unless there's a good reason. for them.
 - `var` is preferred for non-primitive types.
 - C# type aliases are preferred for primitive type declarations, whereas CLR types are preferred when calling static methods. E.g. `string foo = String.Format(...)`.
 - Multiple classes per file is fine so long as they are closely related (e.g. an interface and the extension methods on it, or a small interface and its single implementation).
 - Inner classes and inner enums should always be private.
 - All public and protected members should be fully documented. Documentation for private and internal members is optional.