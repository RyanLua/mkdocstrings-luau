# Signatures options

[](){ #option-show_signature }
## `show_signature`

- **:octicons-package-24: Type [`bool`][] :material-equal: `True`{ title="default value" }**
<!-- - **:octicons-project-template-24: Template :material-null:** (N/A) -->

Show methods and functions signatures.

Without it, just the function/method name is rendered.

```yaml title="in mkdocs.yml (global configuration)"
plugins:
- mkdocstrings:
    handlers:
      luau:
        options:
          show_signature: true
```

```md title="or in docs/some_page.md (local configuration)"
::: Vector3.dot
    options:
      show_signature: false
```

/// admonition | Preview
    type: preview

//// tab | With signature
<h2><code>Vector3:dot(other: Vector3): number</code></h2>
<p>Description of the method.</p>
////

//// tab | Without signature
<h2><code>dot</code></h2>
<p>Description of the method.</p>
////
///

[](){ #option-separate_signature }
## `separate_signature`

- **:octicons-package-24: Type [`bool`][] :material-equal: `False`{ title="default value" }**
<!-- - **:octicons-project-template-24: Template :material-null:** (N/A) -->

Whether to put the signature below the heading instead of inside it.
When enabled, the heading shows the object name and the signature is rendered in a separate code block.

```yaml title="in mkdocs.yml (global configuration)"
plugins:
- mkdocstrings:
    handlers:
      luau:
        options:
          separate_signature: false
```

```md title="or in docs/some_page.md (local configuration)"
::: Vector3.dot
    options:
      separate_signature: true
```

/// admonition | Preview
    type: preview

//// tab | With separate signature
<h2>dot</h2>

```luau
Vector3:dot(other: Vector3): number
```

<p>Description of the method.</p>
////

//// tab | Without separate signature
<h2><code>Vector3:dot(other: Vector3): number</code></h2>
<p>Description of the method.</p>
////
///

[](){ #option-signature_crossrefs }
## `signature_crossrefs`

- **:octicons-package-24: Type [`bool`][] :material-equal: `True`{ title="default value" }**
<!-- - **:octicons-project-template-24: Template :material-null:** (N/A) -->

Whether to render cross-references for types in parameter, return, error, and field tables,
and on the type line under each property.

A type that names a documented object points at that object.
A type declared with `@external` points at that URL, including builtins such as `boolean` and `string` when you declare them.
Builtins without an `@external` entry stay as plain type text.

```yaml title="in mkdocs.yml (global configuration)"
plugins:
- mkdocstrings:
    handlers:
      luau:
        options:
          signature_crossrefs: true
```

```md title="or in docs/some_page.md (local configuration)"
::: Vector3.dot
    options:
      signature_crossrefs: false
```

/// admonition | Preview
    type: preview

//// tab | With signature cross-references
<p><span class="doc-section-title">Parameters:</span></p>
<table>
  <thead>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>other</code></td>
      <td><code><a href="#Vector3">Vector3</a></code></td>
      <td>The other vector.</td>
    </tr>
  </tbody>
</table>
////

//// tab | Without signature cross-references
<p><span class="doc-section-title">Parameters:</span></p>
<table>
  <thead>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>other</code></td>
      <td><code>Vector3</code></td>
      <td>The other vector.</td>
    </tr>
  </tbody>
</table>
////
///
