Imports can be used to generate `@typedef {import('packageName').Type}` in JavaScript source code to make types available for hints. They are also used in documentation to link to external API docs and add titles to imported names.

__<a name="type-import">`Import`</a> extends <a href="Type#type-type" title="A representation of a type.">`Type`</a>__: A representation of an import.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Initial</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td colSpan="2"><em>new () => <a href="#type-import" title="A representation of an import.">Import</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Constructor method.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>import</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Can be used to disambiguate import from other types.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>from</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Which package (or internal module) to import the type from.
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
   The namespace, which can be set different to "from", e.g., <code>from</code> can be set to <code>@typedefs/parser</code> and <code>ns</code> to <code>_typedefs</code>.
  </td>
 </tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

## Vendoring Typedefs

When a package is compiled, it will be distributed without dependencies. Therefore, imports' typedefs need to be included in the package's typedefs, to make them accessible at runtime if the dependency that they refer to does not exist.