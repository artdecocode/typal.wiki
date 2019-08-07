__<a name="type-type">`Type`</a>__: A representation of a type.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>name*</strong></td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>The name of the type.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>type*</strong></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The type of the type.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>closureType*</strong></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>An overriding type for closure to generate externs, e.g., <code>function(string): boolean</code> instead of <code>(s:string) =&gt; boolean</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>description*</strong></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The description of the type.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>noToc*</strong></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Whether the type should not be included in the table of contents (for <em>Documentary</em>).</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>spread*</strong></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>When generating JSDoc, print all properties of the type, but loose individual property description.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>noExpand*</strong></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Don't print each property description.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>import*</strong></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Whether the type as an import.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>link*</strong></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>If the type is an import, the link to the documentation page.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>properties*</strong></td>
  <td><em>!Array&lt;<a href="Property#type-property" title="A property of a type.">!Property</a>&gt;</em></td>
  <td rowSpan="3"><code>[]</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The properties of the type.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>namespace*</strong></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The type's namespace, e.g., <code>_typal</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>isConstructor*</strong></td>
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
  <td rowSpan="3" align="center"><strong>isInterface*</strong></td>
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
  <td rowSpan="3" align="center"><strong>isRecord*</strong></td>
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
  <td rowSpan="3" align="center"><strong>extends*</strong></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Types <code>＠constructor</code>, <code>＠interface</code> and <code>＠record</code> can inherit properties from other types using <code>@extends</code>. <a href="https://github.com/google/closure-compiler/wiki/Annotating-JavaScript-for-the-Closure-Compiler#extends-type">Closure Wiki</a>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>_args*</strong></td>
  <td><em>Array&lt;!Arg&gt;</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Constructors and interfaces can have arguments defined in <em>types.xml</em>, which will be parsed and stored in this property.</td>
 </tr>
</table>