# DOL Coding Guidelines

These guidelines serve to improve readability, maintainability and standardization.

## Mandatory
* Capitalize classes, methods and properties (`PascalCase`). Members start with lower case (`camelCase`).

* Prefix interfaces with an `I` (i.e. `IInterface`)

* Do **not** prefix members (i.e. with `m_`)

<ul>
<li><details><summary>Make <code>if</code> either a single line or surround the body by braces</summary>

```
if (condition) methodCall();
```
or
```
if (condition)
{
    methodCall();
}
```
</details>

<li><details>
<summary>Use comments only if absolutely necessary. Use descriptive names instead.</summary>

* Do **not** use doc comments for anything else than a public interface and even there it is not mandatory
* Do **not** explain what a method does when a method name change would do
* **Do** use comments to explain non-obvious workarounds, algorithms or optimizations
</details>
</ul>

* Do **not** use abbreviations except for very common ones like <code>DB</code> or <code>ID</code>


## Highly Recommended
<ul>
<li> use 4 spaces for each indentation (only for new code!)
</ul>

## Rule of Thumb

* <details><summary>Names can be longer the narrower the scope.</summary> Examples for almost no restrictions in terms of name length are temporary variables and test method names</details>
