# General options

[](){ #option-extra }
## `extra`

- **:octicons-package-24: Type [`dict`][] :material-equal: `{}`{ title="default value" }**
<!-- - **:octicons-project-template-24: Template :material-null:** (contained in [`class.html`][class template]) -->

The `extra` option lets you inject additional variables into the Jinja context used when rendering templates. You can then use this extra context in your [overridden templates][templates].

Local `extra` options will be merged into the global `extra` option:

```yaml title="in mkdocs.yml (global configuration)"
plugins:
- mkdocstrings:
    handlers:
      luau:
        options:
          extra:
            hello: world
```

```md title="in docs/some_page.md (local configuration)"
::: Vector3
    options:
      extra:
        foo: bar
```

...will inject both `hello` and `foo` into the Jinja context when rendering `Vector3`.

[](){ #option-show_source }
## `show_source`

- **:octicons-package-24: Type [`bool`][] :material-equal: `True`{ title="default value" }**
<!-- - **:octicons-project-template-24: Template :material-null:** (contained in [`class.html`][class template] and  [`function.html`][function template]) -->

Show the source code of this object.

```yaml title="in mkdocs.yml (global configuration)"
plugins:
- mkdocstrings:
    handlers:
      luau:
        options:
          show_source: true
```

```md title="or in docs/some_page.md (local configuration)"
::: Vector3
    options:
      show_source: false
```

/// admonition | Preview
    type: preview

//// tab | With source
<h2><code>Vector3.new()</code></h2>
<p>Description of the function.</p>

///// details | Source in `src/Vector3.luau`
    type: quote


```luau linenums="1"
function Vector3.new()
    ...
end
```
/////
////

//// tab | Without source
<h2><code>Vector3.new()</code></h2>
<p>Description of the function.</p>
////
///

[](){ #option-show_labels }
## `show_labels`

- **:octicons-package-24: Type [`bool`][] :material-equal: `True`{ title="default value" }**
<!-- - **:octicons-project-template-24: Template :material-null:** (N/A) -->

Whether to show labels next to the heading:
`deprecated`, `private`, `unreleased`, `ignored`,
realms (`client`, `server`, `plugin`), custom `@tag` values, `static`, `yields`, and `readonly`.

```yaml title="in mkdocs.yml (global configuration)"
plugins:
- mkdocstrings:
    handlers:
      luau:
        options:
          show_labels: true
```

```md title="or in docs/some_page.md (local configuration)"
::: Vector3
    options:
      show_labels: false
```

/// admonition | Preview
    type: preview

//// tab | With labels
<h2><code>lerp</code></h2>
<small><code>deprecated</code></small>
<small><code>unreleased</code></small>
<p>Description of the method.</p>
////

//// tab | Without labels
<h2><code>lerp</code></h2>
<p>Description of the method.</p>
////
///

[](){ #option-doc_comment_section_style }
## `doc_comment_section_style`

- **:octicons-package-24: Type [`str`][] :material-equal: `"table"`{ title="default value" }**
<!-- - **:octicons-project-template-24: Template :material-null:** (N/A) -->

The style used to render doc comment sections such as parameters, returns, errors, and fields.
Accepted values are `table` and `list`.

Doc comment prose and tag text are Markdown, rendered with the same Markdown extensions as the rest of the site.
`[Class.member]` and `[Class:method]` are Moonwave shortcut links and become cross-references.
`Class.member` is also the anchor registered for autorefs.

```yaml title="in mkdocs.yml (global configuration)"
plugins:
- mkdocstrings:
    handlers:
      luau:
        options:
          doc_comment_section_style: table
```

```md title="or in docs/some_page.md (local configuration)"
::: Vector3.dot
    options:
      doc_comment_section_style: list
```

/// admonition | Preview
    type: preview

//// tab | Table
**Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| `other` | `Vector3` | The other vector. |

**Returns:**

| Type | Description |
| --- | --- |
| `number` | The dot product. |
////

//// tab | List
**Parameters:**

- `other` (`Vector3`) — The other vector.

**Returns:**

- `number` — The dot product.
////
///
