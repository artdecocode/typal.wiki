__<a name="type-property">`Property`</a>__: A property of a type.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Initial</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td colSpan="2"><em>new () => <a href="#type-property" title="A property of a type.">Property</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Constructor method.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>name</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The name of the property.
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
   The description of the property.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>type</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>*</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The type of the property.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>hasDefault</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether the property has the default value.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>default</ins></td>
  <td><em>?(string | boolean | number)</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The default value of the property.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>optional</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   If the property is optional.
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
   Function properties can have arguments specified inside of their tags.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>isParsedFunction</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether the property is a function which was parsed.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>aliases</ins></td>
  <td><em>!Array&lt;string&gt;</em></td>
  <td rowSpan="3"><code>[]</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   What aliases the property has.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>static</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   When writing externs, this will prevent adding <code>.prototype</code>, e.g., <code>Type.static</code> instead of <code>Type.prototype.static</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>examples</ins></td>
  <td><em>!Array&lt;string&gt;</em></td>
  <td rowSpan="3"><code>[]</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Examples that have been read.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>parsed</ins></td>
  <td><em><a href="https://github.com/artdecocode/parser#type-type" title="A parsed Closure Compiler type.">_typedefsParser.Type</a></em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether the property is a function which was parsed.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>toTypeScriptFunction</ins></td>
  <td colSpan="2"><em>(getLinks: function(<a href="https://github.com/artdecocode/parser#type-type" title="A parsed Closure Compiler type.">!_typedefsParser.Type</a>): string) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   If the function was a parsed function, returns <em>TypeScript</em> type.<br/>
   <kbd><strong>getLinks*</strong></kbd> <em><code>function(<a href="https://github.com/artdecocode/parser#type-type" title="A parsed Closure Compiler type.">!_typedefsParser.Type</a>): string</code></em>: Returns the string with links to other types.
  </td>
 </tr>
</table>

There's a special type of property called an _Fn_. This one is created when properties are expressed with `<fn>` or `<function>` tags. However, when a property is declared using `<prop>` but with a function as its type, like `<prop type="function()">`, it's not an _Fn_. This will probably change in the future.

__<a name="type-fn">`Fn`</a> extends <a href="#type-property" title="A property of a type.">`Property`</a>__: This is a property of a constructor/interface which is a function.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Initial</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td colSpan="2"><em>new () => <a href="#type-fn" title="This is a property of a constructor/interface which is a function.">Fn</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Constructor method.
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
   If this property of a type is its constructor.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>async</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether this is an async function.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>return</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>''</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The return of the function.
  </td>
 </tr>
</table>