_Typal_ is closely integrated with _Documentary_. The development process of upgrading the look and feel of documentation is always in both packages at the same time. However, there is a plan to decouple them and bring all HTML template code into _Documentary_, as well as providing configurable options (e.g., `<boolean>` _underlinePropertyName_, `<boolean>` _joinDefaultWithDescription_, _etc_), skins and the ability to implement custom tables using _JSX_ components.

__<a name="type-tomarkdownoptions">`ToMarkdownOptions`</a> extends <a href="#type-linkingoptions" title="Options for linking.">`LinkingOptions`</a>__: These options are there for _Documentary_ integration as these 2 packages work together.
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


__<a name="type-linkingoptions">`LinkingOptions`</a>__: Options for linking.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">escapePipe</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Escapes the <code>|</code> in unions so it becomes <code>\|</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">flatten</td>
  <td><em>(boolean | function(string): void)</em></td>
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
  <td colSpan="2"><em>(arg0: { link: string, type: <a href="Type#type-type" title="A representation of a type.">!Type</a> }) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   The function to get a link to the type. By default, appends <code>#</code> to the generated link, but in case of Wiki generation, <em>Documentary</em> will make sure that types can be linked across pages.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">nameProcess</td>
  <td colSpan="2"><em>(arg0: string) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Preprocessor for the name of the type.
  </td>
 </tr>
</table>