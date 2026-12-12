```{title} clang-tidy - performance-unnecessary-const-ref-param
```

# performance-unnecessary-const-ref-param

Flags const reference parameters of cheap to copy types that could be passed
by value instead.

A small, trivially copyable type such as `std::string_view` is usually passed
in registers when it is passed by value. Passing it by const reference forces
the caller to store it in memory and the callee to load it back, and the
callee has to assume that the object may change behind the reference.

The check does not decide by itself which types are cheap to copy; it only
looks at the types named by the {option}`ValueTypes` option. A rule based on
the size of the type would depend on the target, and would also match types
that are passed by const reference on purpose, for example because they are
large on another target or may become expensive to copy later. The check is
the counterpart of
{doc}`performance-unnecessary-value-param <unnecessary-value-param>`.

Example:

```c++
size_t count(const std::string_view &Text, char C);
```

Will become:

```c++
size_t count(std::string_view Text, char C);
```

The check reports a parameter at the definition of its function and rewrites
every declaration of the function that is visible in the translation unit.

A parameter is not reported when:

- it belongs to a copy constructor, a copy assignment operator, a defaulted or
  deleted function, an explicit template specialization, or a member function
  marked `override` or `final`;
- it belongs to a function with C linkage: the name of such a function does
  not encode its parameter types, so a caller that still passes a reference
  would not fail to link;
- it belongs to a member function of an explicit or partial specialization of
  a class template, because the code that uses such a trait may depend on the
  exact signature of its members;
- its type is spelled with a type alias that is a member of a class, such as
  `key_type`, unless the alias itself is listed: such an alias is part of the
  interface of a container or a trait and may stand for another type
  elsewhere;
- its type is not defined ahead of the function definition: a reference
  parameter may name a type that is only declared, a value parameter may not.
  A function in a header is only reported if the header defines the type or
  includes its definition, directly or through other headers;
- its address is taken, it is returned by reference, it initializes a
  reference variable or a reference member, or a lambda captures it by
  reference: a pointer or reference that outlives the call would dangle if
  the parameter were a copy;
- its function is referenced other than to call it in the translation unit,
  for example to form a function pointer, because the type of the function
  would change.

A parameter of a virtual function and a parameter declared in a macro are
reported without a fix-it. A parameter whose reference is part of a type alias
is not reported.

## Limitations

The check cannot see that a function called with the parameter keeps a pointer
or reference to it, nor uses of the function in other translation units. Like
the fix-it of
{doc}`performance-unnecessary-value-param <unnecessary-value-param>`, the
fix-it changes the signature of the function, so it may break code that
depends on it, such as an override, a function pointer or a declaration in
another file.

Whether passing a type by value is cheaper depends on the calling convention.
For example, the 64-bit Windows calling convention passes any object larger
than 8 bytes by address, so only list types that are cheap to pass by value on
every target of interest.

## Options

```{option} ValueTypes
A semicolon-separated list of regular expressions matching the names of the
types to pass by value. A regular expression that starts with `::` (or `^::`)
is matched against the fully qualified name (i.e. `::namespace::Type`), one
that contains `::` elsewhere against the qualified name (i.e.
`namespace::Type`), and any other against the unqualified name (i.e. `Type`).
For a class template, the name is the name of the template. Both the name the
parameter is declared with, which may be a type alias, and the name of the
type it stands for are tried. Default is
`^::std::basic_string_view$;^::std::span$`.
```
