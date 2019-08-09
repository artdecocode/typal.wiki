A type is created with a simple `new Type()` call to the constructor, however to assign properties, the `fromXML` method is used from within _Typal_.

__<a name="type-type">`Type`</a>__: A representation of a type.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Initial</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>name</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The name of the type.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>type</ins></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The type of the type.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>closureType</ins></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   An overriding type for closure to generate externs, e.g., <code>function(string): boolean</code> instead of <code>(s:string) =&gt; boolean</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>description</ins></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The description of the type.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>noToc</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether the type should not be included in the table of contents (for <em>Documentary</em>).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>spread</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   When generating JSDoc, print all properties of the type, but loose individual property description.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>noExpand</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Don't print each property description.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>import</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether the type as an import.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>link</ins></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   If the type is an import, the link to the documentation page.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>properties</ins></td>
  <td><em>!Array&lt;<a href="Property#type-property" title="A property of a type.">!Property</a>&gt;</em></td>
  <td rowSpan="3"><code>[]</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The properties of the type.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>namespace</ins></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The type's namespace, e.g., <code>_typal</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>ns</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The namespace or an empty string.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>fullName</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The type name with the namespace if it has with one.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>isConstructor</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Whether the externs should have the form of
```js
/＊＊ ＠constructor ＊/
_ns.Type
/＊＊ ＠boolean ＊/
_ns.Type.prototype.isConstructor
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>isInterface</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Same as `constructor`, but with `＠interface` annotation.
```js
/＊＊ ＠interface ＊/
_ns.Type
/＊＊ ＠boolean ＊/
_ns.Type.prototype.isInterface
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>isRecord</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Same as `constructor`, but with `＠record` annotation.
```js
/＊＊ ＠record ＊/
_ns.Type
/＊＊ ＠boolean ＊/
_ns.Type.prototype.isRecord
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>extends</ins></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Types <code>＠constructor</code>, <code>＠interface</code> and <code>＠record</code> can inherit properties from other types using <code>@extends</code>. <a href="https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler#extends-type">Closure Wiki</a>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>args</ins></td>
  <td><em>Array&lt;<a href="Arg#type-arg" title="An argument of a constructor or method.">!Arg</a>&gt;</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Constructors and interfaces can have arguments defined in <em>types.xml</em>, which will be parsed and stored in this property.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>toMarkdown</ins></td>
  <td colSpan="2"><em>(allTypes: !Array&lt;<a href="#type-type" title="A representation of a type.">!Type</a>&gt;, opts: <a href="#type-tomarkdownoptions" title="These options are there for _Documentary_ integration as these 2 packages work together.">!ToMarkdownOptions</a>) => { LINE: string, table: (string | { props: !Array&lt;{ prop: <a href="Property#type-property" title="A property of a type.">!Property</a>, typeName: (string | <a href="https://github.com/artdecocode/parser#type-type" title="A parsed Closure Compiler type.">!_typedefsParser.Type</a>), name: string, de: string, d: string }&gt;, anyHaveDefault: boolean, constr: boolean }), displayInDetails: string }</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Converts a type to a markdown string. This function is closely integrated with the <em>Documentary</em> package, however can also be used to get a standard markdown string with properties in a table.<br/>
   <kbd><strong>allTypes*</strong></kbd> <em><code>!Array&lt;<a href="#type-type" title="A representation of a type.">!Type</a>&gt;</code></em>: The array with all types for linking.<br/>
   <kbd><strong>opts*</strong></kbd> <em><code><a href="#type-tomarkdownoptions" title="These options are there for _Documentary_ integration as these 2 packages work together.">!ToMarkdownOptions</a></code></em>: Options passed by <em>Documentary</em>. If <code>narrow</code> is specified, the table returned as an object for manual printing, otherwise a string is returned. WIP.
  </td>
 </tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

_Typal_ is closely integrated with _Documentary_. The development process of upgrading the look and feel of documentation is always in both packages at the same time. However, there is a plan to decouple them and bring all HTML template code into _Documentary_, as well as providing configurable options (e.g., `<boolean>` _underlinePropertyName_, `<boolean>` _joinDefaultWithDescription_, _etc_), skins and the ability to implement custom tables using _JSX_ components.

__<a name="type-tomarkdownoptions">`ToMarkdownOptions`</a>__: These options are there for _Documentary_ integration as these 2 packages work together.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">narrow</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   If specified, this will return an object <code>{ props: ps, anyHaveDefault, constr }</code> for <em>Documentary</em>. Otherwise, returns a string. Semi-private API.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">flatten</td>
  <td><em>(boolean | function(string))</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether to follow links of referenced types. This will exclude them from printing in imports when compiling <em>README</em> documentation. If function is passed, it will be called with the name of flattened type.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">link</td>
  <td colSpan="2"><em>(arg0: string) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   The function to get a link to the type. By default, appends <code>#</code> to the generated link, but in case of Wiki generation, <em>Documentary</em> will make sure that types can be linked across pages.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">details</td>
  <td><em>!Array&lt;string&gt;</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The list of types that should be displayed in a <code>&lt;details&gt;</code> element, with the name and description as summary, and the properties table inside.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">preprocessDesc</td>
  <td colSpan="2"><em>(arg0: string) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   How to process description. <em>Documentary</em> will strip the triple-backtick code blocks and insert them manually at the end to avoid any transforms in them.
  </td>
 </tr>
</table>