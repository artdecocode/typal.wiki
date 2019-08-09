An argument can be specified in a number of ways. The examples below show the source code and how it is rendered by _Documentary_:

1. In the body of the `constructor` or `interface` elements in XML, and its methods:
    ```xml
    <types>
      <interface name="Example"
        desc="Specifying arguments to a constructor of an interface.">
    
        <!-- arguments to constructors/interfaces will be
             converted into the `constructor` property. -->
        <arg boolean name="wiki">Whether compiling a Wiki page.</arg>
    
        <!-- Functions that the type has can be written as
             fn/function/static -->
        <static async name="upload">
          <arg opt type="string" name="dest">Where to upload.</arg>
          Uploads data to the server.
        </static>
    
      </interface>
    </types>
    ```
    <details>
     <summary><strong><a name="type-example"><code>Example</code></a></strong>: Specifying arguments to a constructor of an interface.</summary>
    <table>
     <thead><tr>
      <th>Name</th>
      <th>Type &amp; Description</th>
     </tr></thead>
     <tr>
      <td rowSpan="3" align="center"><ins>constructor</ins></td>
      <td><em>new (wiki: boolean) => <a href="#type-example" title="Specifying arguments to a constructor of an interface.">Example</a></em></td>
      
     </tr>
     <tr></tr>
     <tr>
      <td>
       Constructor method.<br/>
       <kbd><strong>wiki*</strong></kbd> <em><code>boolean</code></em>: Whether compiling a Wiki page.
      </td>
     </tr>
     <tr>
      <td rowSpan="3" align="center"><kbd>static</kbd> <ins>upload</ins></td>
      <td><em>function(string=): !Promise<?></em></td>
      
     </tr>
     <tr></tr>
     <tr>
      <td>
       Uploads data to the server.<br/>
       <kbd>dest</kbd> <em><code>string</code></em> (optional): Where to upload.
      </td>
     </tr>
    </table>
    </details>
    <hr>
1. In the body of a function of a type, or in its arguments:
    ```xml
    <types>
      <type name="FnExample" desc="A non-instantiable record type.">
    
        <!-- The arguments must come before the description of
             the function. -->
        <fn async name="getData" return="{ data: string }">
          <arg string name="source">
            The source from which to extract.
          </arg>
          Requests the data from the server.
        </fn>
        <!-- If arguments were simply given as args, their names
             will be generated, and no description available. -->
        <function args="Array<string>, number="
          name="transform" return="string">
          Transforms given string.
        </function>
      </type>
    </types>
    ```
    <details>
     <summary><strong><a name="type-fnexample"><code>FnExample</code></a></strong>: A non-instantiable record type.</summary>
    <table>
     <thead><tr>
      <th>Name</th>
      <th>Type &amp; Description</th>
     </tr></thead>
     <tr>
      <td rowSpan="3" align="center"><strong>getData*</strong></td>
      <td><em>(source: string) => !Promise&lt;{ data: string }&gt;</em></td>
      
     </tr>
     <tr></tr>
     <tr>
      <td>
       Requests the data from the server.<br/>
       <kbd><strong>source*</strong></kbd> <em><code>string</code></em>: The source from which to extract.
      </td>
     </tr>
     <tr>
      <td rowSpan="3" align="center"><strong>transform*</strong></td>
      <td><em>(arg0: Array&lt;string&gt;, arg1?: number) => string</em></td>
      
     </tr>
     <tr></tr>
     <tr>
      <td>
       Transforms given string.
      </td>
     </tr>
    </table>
    </details>
    <hr>
1. In the body of a method:
    ```xml
    <types namespace="wiki">
    
      <method async name="workHard" desc="Spawns a worker process.">
        <arg number name="hours">How long to work for.</arg>
        <arg type="wiki.Location" name="location">Where to work.</arg>
      </method>
    
      <type name="Location">
        <prop number name="lat" />
        <prop number name="long" />
      </type>
    </types>
    ```
    #### <code>async <ins>workHard</ins>(</code><sub><br/>&nbsp;&nbsp;`hours: number,`<br/>&nbsp;&nbsp;`location: wiki.Location,`<br/></sub><code>): <i>void</i></code>
    Spawns a worker process.
    
     - <kbd><strong>hours*</strong></kbd> <em>`number`</em>: How long to work for.
     - <kbd><strong>location*</strong></kbd> <em><code>[wiki.Location](#type-wikilocation)</code></em>: Where to work.
    
    
    <details>
     <summary><strong><a name="type-wikilocation"><code>wiki.Location</code></a></strong></summary>
    <table>
     <thead><tr>
      <th>Name</th>
      <th>Type &amp; Description</th>
     </tr></thead>
     <tr>
      <td rowSpan="3" align="center"><strong>lat*</strong></td>
      <td><em>number</em></td>
      
     </tr>
     <tr></tr>
     <tr>
      <td>
       
      </td>
     </tr>
     <tr>
      <td rowSpan="3" align="center"><strong>long*</strong></td>
      <td><em>number</em></td>
      
     </tr>
     <tr></tr>
     <tr>
      <td>
       
      </td>
     </tr>
    </table>
    </details>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

The actual _Arg_ interface is the following:

__<a name="type-arg">`Arg`</a>__: An argument of a constructor or method.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Initial</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>name</ins></td>
  <td><em>?string</em></td>
  <td rowSpan="3"><code>null</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The name of the argument.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>type</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3"><code></code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The type of the argument.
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
   Whether the argument is optional.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>description</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3"><code></code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Description of the argument.
  </td>
 </tr>
</table>





