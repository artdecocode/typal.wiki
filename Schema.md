The types can be defined according to the following schema. The root element is always `<types>` which generally includes N `<type>` and `<method>` elements. A type can be:

- `<interface>` for interfaces, most suitable to define interfaces of classes.
- `<constructor>` which is not used much.
- `<record>` for objects without a class, like configs.

The type will then have N `<prop>` or `<property>` elements each describing a prop. A member of a type which is a function can also be written as `<function>` or `<fn>`.

Additionally, a `<method>` is used to describe exported functions from a packages. Therefore, the meaning of method is that an independent API member, whereas a function is a property of a class (i.e. the reverse traditional meaning).

```js
export const method = (arg, arg2) => {
  // this is a method as it's exported by package
}
/**
 * @implements {namespace.Example}
 */
class Example {
  // this is a function as a member of class
  function() {

  }
}
```

We define methods in XML files also, so that [templates](Templates) can be generated.

Finally, an `<embed>` element can be used to automatically include types from the specified locations in the generated typedefs. This is useful for vendoring, when types from 3rd party packages need to be included in package's own types because during compilation, the source code is merged and no dependencies will be installed when consuming the package. Therefore, to preserve types, they need to be embedded. This could be done manually with markers like `/* typal node_modules/@3rdparty/package/types/index.xml` however the `embed` element simplifies the process.

<a name="table-of-contents"></a>

- [Type](#type)
  * [Prototype Notation](#prototype-notation)
  * [Extends Notation](#extends-notation)
  * [Closure Override](#closure-override)
- [Property](#property)
- [Import](#import)
- [Embed](#embed)

# Types

```xml
<types
  namespace="_namespace">
  <import .../>
  <type ...>...</type>
</types>

```

The single root element for the XML file.

- `namespace` [_optional_]: how all types will be prefixed in the source code and externs. The use of namespaces is generally only needed for when using _GCC_ to prevent clashes of types, e.g., it is common to name the config objects _"Config"_. The namespace will typically start with `_` to also prevent variable name clashes with extern namespaces.
    ```js
    // SOURCE.js
    // The first line is to enable exporting via VSCode's typedef import.
    /**
     * @typedef {_restream.Rule} Rule The replacement rule.
     */
    // The second line is to use within the source file, so that the externs
    // match the annotated type.
    /**
     * @typedef {Object} _namespace.Rule The replacement rule.
     */

    /**
     * @param {_namespace.Rule} rule
     */
    function hello(rule) {}

    // EXTERNS.js
    /** @const */
    var _namespace = {}
    /** @typedef { myType: boolean } */
    _namespace.Type
    ```

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg|width=25]]
</a></p>


## Type

The type represents a _JSDoc_ type.

```xml
<type
  name="Type"
  desc="The description of the type."
  type="(name: string) => number"
  constructor interface record
  extends="_namespace.ParentType"
  closure="function(string): number">
    <prop name="...">...</prop>
</type>
```

- `name`: [_required_]: the name of the type.
- `desc` [_optional_]: the optional description.
- `type` [_optional_]: what is the type, default `Object`.
- `constructor` [_optional_]: for externs, adds the `@constructor` annotation and declares the properties via the _prototype_.
    <details>
    <summary><strong>Show <a name="prototype-notation">Prototype Notation</a></strong></summary>

    ```js
    /* typal example/schema/constructor.xml */
    /** @const */
    var _test = {}
    /**
     * The example type.
     * @extends {_ns.ParentType}
     * @constructor
     */
    _test.Test
    /**
     * A prop.
     * @type {boolean|undefined}
     */
    _test.Test.prototype.bool
    ```
    </details>
- `interface` [_optional_]: for externs, same as `@constructor`, but adds the `@interface` annotation.
- `record` [_optional_]: for externs, same as `@constructor`, but adds the `@record` annotation. This type is called [Structural Interfaces](https://github.com/google/closure-compiler/wiki/Structural-Interfaces-in-Closure-Compiler) and is the best choice for configs _etc_. Types without `@constructor`/`@interface`/`@record` in externs will be presented as `{{ a: string, b: number }}` but when denoted with `@record`, externs will have the same meaning, but will be easier to read. However, `@record` types can be nullable, whereas simple `{{ record }}` types are explicitly non-nullable.
- `extends` [_optional_]: for `constructors`, `interfaces` and `records` this allows to inherit properties from the parent types (see above).
    <details>
    <summary><strong>Show <a name="extends-notation">Extends Notation</a></strong></summary>
    <table>
    <tr><th align="center">Extends Type (<a href="example/schema/extends.xml">view extends.xml</a>)</th></tr>
    <tr><td>

    ```js
    /* typal example/schema/extends.xml */
    /**
     * @suppress {nonStandardJsDocs}
     * @typedef {_test.Test} Test `＠record` The example type.
     */
    /**
     * @suppress {nonStandardJsDocs}
     * @typedef {_test.$Test & _ns.ParentType} _test.Test `＠record` The example type.
     */
    /**
     * @suppress {nonStandardJsDocs}
     * @typedef {Object} _test.$Test `＠record` The example type.
     * @prop {boolean} [bool] A prop.
     */
    ```
    </td></tr>
    <tr><td><em>JSDoc</em> typedefs will contain an extra class denoted with <code>$</code> to be able to extend the parent class, because there's no other way to do it: if the typedef had the parent in its type notation (instead of <code>{Object}</code>), then the properties wouldn't be applied. The internal <code>$</code> class is then merged with the parent class using the <code>&</code> symbol which is <em>TypeScript</em>-specific, but understood by <em>VSCode</em> (not part of the <em>JSDoc</em> spec, but should be).</tr></td>
    <tr><td>

    ```js
    /* typal example/schema/extends.xml */
    /** @const */
    var _test = {}
    /**
     * The example type.
     * @extends {_ns.ParentType}
     * @record
     */
    _test.Test
    /**
     * A prop.
     * @type {boolean|undefined}
     */
    _test.Test.prototype.bool
    ```
    </td></tr>
    <tr><td><em>Externs</em> just add the <code>@extends</code> marker when the type is either <code>@constructor</code>, <code>@interface</code> or <code>@record</code>.</tr></td>
    </table>
    </details>
- `closure` [_optional_]: an override of the type when generating doc in closure mode.
    <details>
    <summary><strong>Show <a name="closure-override">Closure Override</a></strong></summary>

    <table>
    <tr><th align="center">Closure Override (<a href="example/schema/closure.xml">view closure.xml</a>)</th></tr>
    <tr><td>

    ```js
    /* typal example/schema/closure.xml */
    /**
     * @suppress {nonStandardJsDocs}
     * @typedef {_test.Example} Example
     */
    /**
     * @suppress {nonStandardJsDocs}
     * @typedef {function(string): number} _test.Example
     */
    ```
    </td></tr>
    <tr><td>In <em>Closure</em> mode, <em>Typal</em> will print the value of the <code>closure</code> property. This is helpful for displaying user-readable documentation in README files, but using the types for compilation. There's no way to use both in source code (i.e., the standard type for <em>VSCode</em> and the closure type for <em>GCC</em>).</tr></td>
    <tr><td>

    ```js
    /* typal example/schema/closure.xml */
    /**
     * @typedef {(s: string) => number} Example
     */
    ```
    </td></tr>
    <tr><td>In standard mode, only the <code>type</code> attribute is displayed. This is not compatible with <em>GCC</em>, therefore should only be used for <a href="../../wiki/3-use-cases#jsdoc-approach"><em>JSDoc</em> approach</a> programming.</tr></td>
    </table>
    </details>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg|width=25]]
</a></p>


## Property

The properties are found inside of the `Type` elements. At the moment, the *must* have a description, otherwise the parsing won't work.

```xml
<prop
  name="property"
  string boolean number type="Type"
  opt default="The default value"
  closure="_ns.Type">
Property Description.
</prop>
```

- `name`: the name of the property.
- `string` [_optional_]: sets the type to be `string`.
- `boolean` [_optional_]: sets the type to be `boolean`.
- `number` [_optional_]: sets the type to be `number`.
- `type` [_optional_]: sets the type of the property. Default `*`.
- `opt` [_optional_]: whether the property is optional. In externs this will result in `{ prop: (string|undefined) }`.
- `default` [_optional_]: the default value of the property. Used to add the `Default: value.` to the property description, and `@param {type} [prop=default]` when annotating JS functions.
- `closure` [_optional_]: an override of the type when generating doc in closure mode.
- `example` [_optional_]: the comma-separated paths to examples (e.g., `example/jsdoc/hello.js,example/jsdoc/world.js`). When starts with `.`, the paths are resolved relative to the type file. The content of examples can be wrapped like so:
    ```js
    import test from 'test'
    function run() {
      /* start example */
      test('hello')
      /// A triple slash lines will break the example code block
      /// and appear as normal text.
      test('world')
      /* end example */
    }
    ```
- `example-override` [_optional_]: the comma-separated overrides for imports in examples, e.g., `../../src => @scope/package`. This allows to print user-friendly examples to documentation, and execute examples as the same time.
- `template-no-return` [_optional_]: when generating templates for constructors, this will prevent their return type (_deprecated_).

<table>
<tr><th>
  Properties (<a href="example/schema/property.xml">view property.xml</a>)
</th></tr>
<tr><td>

```xml
<types>
  <type name="Example">
    <prop boolean name="boolean">The boolean property.</prop>
    <prop number name="number">The number property.</prop>
    <prop string name="string">The string property.</prop>
    <prop type="Example" name="example">The custom type property.</prop>
    <prop opt type="Example" name="optional">The optional property.</prop>
    <prop string name="default" default="hello">
      The default property.
    </prop>
    <prop type="Example" closure="_ns.Example" name="closure">
      The Closure override property.
    </prop>
    <prop string name="example"
      example="example/schema/jsdoc.js"
      example-override="../src => typal">
      A property with an example.
    </prop>
  </type>
</types>
```
</td></tr>
<tr><td>The properties are listed inside of types and must have descriptions which are trimmed.</tr></td>
<tr><td>

````js
/* typal example/schema/property.xml */
/**
 * @typedef {Object} Example
 * @prop {boolean} boolean The boolean property.
 * @prop {number} number The number property.
 * @prop {string} string The string property.
 * @prop {Example} example The custom type property.
 * @prop {Example} [optional] The optional property.
 * @prop {string} [default="hello"] The default property. Default `hello`.
 * @prop {Example} closure The Closure override property.
 * @prop {string} example A property with an example.
 * ```js
 * import typal from 'typal'
 *
 * ```
 * standard logging
 * ```js
 * typal('hello world')
 *
 * ```
 * verbose logging
 * ```js
 * typal('', { verbose: true })
 * ```
 */
````
</td></tr>
<tr><td><em>Typal</em> will extract properties from xml file and insert them into <em>JSDoc</em>.</tr></td>
<tr><td>

```js
import outsideExample from 'rqt'
/* start example */
```
```js
import typal from '../src'

/// standard logging
typal('hello world')

/// verbose logging
typal('', { verbose: true })
```
```js
/* end example */
```
</td></tr>
<tr><td>The examples can take advantage of <code>/* start/end example */</code> markers and imports renaming.</tr></td>
</table>


<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>

## Import

```xml
<import
  name="Type"
  from="package-name/src"
  ns="_packageName"
  link="https://docs.page/package-name"
  desc="The imported type from another package.">
</import>
```

- `name`: the name of the imported type.
- `from`: the package (`restream`) or path (`restream/src/Rule`) to import from.
- `ns` [_optional_]: if different from the path, the namespace with which the type will be imported.
- `link` [_optional_]: the link to display in documentation with _Documentary_.
- `desc` [_optional_]: the description to print in documentation.

<table>
<tr><th>
  Imports (<a href="example/schema/import.xml">view import.xml</a>)
</th></tr>
<tr><td>

```js
/* typal example/schema/import.xml */
/**
 * @typedef {import('restream').Rule} Rule
 * @typedef {import('restream/src/markers').Marker} Marker
 * @typedef {import('stream').Readable} Readable
 */
```
</td></tr>
<tr><td>In standard mode, <em>Typal</em> does not use namespaces.</td></tr>
<tr><td>

```js
/* typal example/schema/import.xml */
/**
 * @suppress {nonStandardJsDocs}
 * @typedef {import('restream').Rule} _restream.Rule
 */
/**
 * @suppress {nonStandardJsDocs}
 * @typedef {import('restream/src/markers').Marker} _restream.Marker
 */
/**
 * @suppress {nonStandardJsDocs}
 * @typedef {import('stream').Readable} stream.Readable
 */
```
</td></tr>
<tr><td>In <em>Closure</em> mode, <em>Typal</em> adds namespaces so that they will match externs.</td></tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/3.svg]]
</a></p>

## Embed

Any additional types that need to be put in the source code can be added with the `<embed>` method. This will generate automatic `/* typal-embed location.xml ...args */` marker in the source code but without a line break, so that it is managed by _Typal_.

```xml
<embed
  src="location.xml"
  path="location.xml"
  ignore="_ns.Ignored,_ns2.Ignored"
  closure namespace externs no-supprss>
</import>
```

The only required attribute is either `src` or `path` that point to the XML file to read for embedding. A new marker will inherit all attributes from its parent, e.g., if the parent used `extern`, the new one will also have `externs`. This is because they are used in the same file. If, for some reason, they need to be explicitly overridden, new values can also be passed.

- `src`: the path to the XML file.
- `path`: alternative attribute name to `src`.
- `ignore` [_optional_]: comma-separated list of types to ignore.
- `closure` [_optional_]: generate Closure types.
- `namespace` [_optional_]: use namespace (VSCode typedefs).
- `externs` [_optional_]: generate externs.

<table>
<tr><td>

```xml
<types>
  <embed src="example/schema/extends.xml" namespace />
  <type name="MyType" extends="_test.Test" desc="A custom type.">
    <prop string name="example">
      Hello World.
    </prop>
  </type>
</types>
```
</td></tr>
<tr><td>

```js
/* typal example/schema/embed.xml namespace */
/**
 * @typedef {$MyType & _test.Test} MyType A custom type.
 * @typedef {Object} $MyType A custom type.
 * @prop {string} example Hello World.
 */
/* typal-embed example/schema/extends.xml namespace */
/**
 * @typedef {_test.Test} Test `＠record` The example type.
 * @typedef {_test.$Test & _ns.ParentType} _test.Test `＠record` The example type.
 * @typedef {Object} _test.$Test `＠record` The example type.
 * @prop {boolean} [bool] A prop.
 */
```
</td></tr>
</table>

Embeds are mostly used in typedefs, but should be skipped in externs as the compiler will discover the externs during compilation. To prevent embeds, the `no-embed` (or `noEmbed`) attribute should be set on the parent market.

```js
/* typal types/index.xml externs no-embed */

// no embedding will take place
```