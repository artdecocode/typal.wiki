A method is a piece of API exported by a package. Whereas what _Typal_ refers to as `functions` are properties of types, a method is an independent piece of code that does not belong to a state.

__<a name="type-method">`Method`</a> extends <a href="Type#type-type" title="A representation of a type.">`Type`</a>__: A representation of a type.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Initial</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td colSpan="2"><em>new () => <a href="#type-method" title="A representation of a type.">Method</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Constructor method.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>return</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>void</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The return type of the method. Returns void if no return was specified.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>isMethod</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Can be used to disambiguate methods from other types.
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
   If the method is async.
  </td>
 </tr>
</table>