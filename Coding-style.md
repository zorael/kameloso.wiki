Due to the number of developers the coding style is generally consistent, changing slightly over time. These are the recommended guidelines.

TODO: add more.

### Variable names

* Should be enough to understand what is going on and why.
* Names may be long; avoid `p` or `upr` except for indexes.
* No need for `g_` and `m_` prefixes.
* `immutable` whenever possible, `const` when not. Only use mutable types if it's a range that requires `auto`, or it's a variable that we want to reuse (like string verbs).
* `static immutable` and `enum` whenever possible, except in such cases where the manifest constant-ness of them would cause unecessary allocations.

### Functions

* Templates are great, but don't be afraid to write normal functions.
* Don't go overboard with annotations unless it's a library-type function.

### Plugins

* Use UFCS liberally, but only where it makes sense.
* Preferably keep all state inside the plugin class. Top-level `@Settings` are still supported, however discouraged.
* Initialise resources in `initResources` but generally populate non-JSON arrays after MOTD.

### Signatures and documentation

```d
// functionName
/++
 +  Brief introduction to what the plugin does.
 +
 +  Brief explanation how it does it.
 +
 +  Example:
 +  ---
 +  // three dashes
 +  ---
 +
 +  Params:
 +      templateParam = Description as if runtime param.
 +      variableName = Description, wrap at ~80 columns.
 +      secondVariable = Description, same.
 +
 +  Returns:
 +      A humanly-readable explanation of what the resulting value
 +      represents, potentially with concrete examples.
 +
 +  See_Also:
 +      rarelySeeThis
 +/
void functionName(templateParam, T)(T variableName, T secondVariable)
if (someConstraint!T && ownUnindentedLine!T)
{
    // Imports generally early
    // Code goes here
}
```

### Other

* Regex is convenient but super bad for compile times.
* Avoid using `.to!string` or `.text` on large `enum`s (read: `IRCEvent.Type`) like the plague. Use `kameloso.conv.Enum`.
* `with` statements in great moderation, but semi-freely when it's for `enum`s.