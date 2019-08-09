An argument can be specified in a number of ways:

1. In the body of the `constructor` or `interface` elements in XML, and its methods:
    ```xml
    <types>
      <interface name="Example"
        desc="Specifying arguments to a constructor of an interface.">
    
        <arg boolean name="wiki">Whether compiling a Wiki page.</arg>
    
        <static name="upload">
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
      <td>Constructor method.</td>
     </tr>
     <tr>
      <td rowSpan="3" align="center"><kbd>static</kbd> <ins>upload</ins></td>
      <td><em>(dest?: string) => void</em></td>
     </tr>
     <tr></tr>
     <tr>
      <td>Uploads data to the server.</td>
     </tr>
    </table>
    </details>
1. In the body of a function of a type:
    ```xml
    <types>
      <type name="FnExample" desc="A non-instantiable record type.">
        <fn name="getData">
          <arg string name="source">
            The source from which to extract.
          </arg>
          Requests the data from the server.
        </fn>
    
        <function name="transform">
          <arg type="?string" name="input">The input.</arg>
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
      <td rowSpan="3" align="center"><strong>transform*</strong></td>
      <td><em>(input: ?string) => void</em></td>
     </tr>
     <tr></tr>
     <tr>
      <td>Transforms given string.</td>
     </tr>
     <tr>
      <td rowSpan="3" align="center"><strong>getData*</strong></td>
      <td><em>(source: string) => void</em></td>
     </tr>
     <tr></tr>
     <tr>
      <td>Requests the data from the server.</td>
     </tr>
    </table>
    </details>
1. In the body of a method:
    ```xml
    <types namespace="wiki">
      <method async desc="workHard" desc="Spawns a worker process.">
        <arg number name="hours">How long to work for.</arg>
        <arg type="wiki.Location" name="location">Where to work.</arg>
      </method>
      <type name="Location">
        <prop number name="lat" />
        <prop number name="long" />
      </type>
    </types>
    ```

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
  <td>The name of the type.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>type</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3"><code></code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The type of the argument.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>optional</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Whether the argument is optional.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>description</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3"><code></code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Description of the argument.</td>
 </tr>
</table>





