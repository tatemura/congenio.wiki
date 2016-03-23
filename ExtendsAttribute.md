# Inheritance (@enxtends)

Congenio uses prototype-based inheritance to enable reuse of configuration
values among documents. The prototype-based inheritance (or prototypical
inheritance) is a style of object-oriented programming/modeling that lets
an object reuses properties of another object (served as a "prototype") without introducing the concept
of classes and instances. For example, JavaScript employs prototypical inheritance.
In the case of Congenio, a document is an "object" that is inherited and reused.

A document (which represents nested properties) can refer to another document with
an "extend" attribute to generate a modified version of the original document. 
In the following example, a document doc-x extends another document doc-a:

    doc-a.xml: <a><a>1</a><b>2</b></a>
    doc-x.xml: <x extends="doc-a"><a>3</a><c>4</c></x>

The document doc-x is resolved into the following document:

    <x><a>3</a><b>2</b><c>4</c></x>

The document doc-a has properties "a" and "b" and doc-x has "a" and "c".
The property "a" is overridden with the new value "3" as defined in
the document doc-x. The property "b" is reused without modification.
The property "c" is a new one introduced by doc-x and appended at
the end of the existing properties.

The @extend attribute can be placed not only at the root of a document
but at any element that represents a nested property set. In the following
example, doc-x extends two documents doc-a and doc-b

    doc-a.xml: <a><a>1</a><b>2</b></a>
    doc-b.xml: <b><a>3</a><b>4</b></b>
    doc-x.xml: <x>
                 <a extends="doc-a"><c>3</c></a>
                 <b extends="doc-b"><b>5</b></b>
               </x>

It is resolved as the following document:

    <x>
      <a><a>1</a><b>2</b><c>3</c></a>
      <b><a>3</a><b>5</b></b>
    </x>

The following document doc-y extends the same two documents
in a different way:

    doc-y.xml: <y extends="doc-a">
                 <a>5</a>
                 <c extends="doc-b"><a>6</a></c>
               </y>

It is resolved as:

    <y>
      <a>5</a>
      <b>2</b>
      <c><a>6</a><b>4</b></c>
    </y>

For detailed behaviors including some corner cases, see the
[test cases](https://github.com/tatemura/congenio/tree/master/src/test/resources/extendxml)
in the source code repository.

## More Features
The inheritance mechanism has more features, which will be described
in more details in dedicated pages.

### Deep Inheritance
The inheritance path "." is a special notation used
to override a property that is deeply nested in a prototype
document. In the following example, document mydb extends another
document db-a (@extends="db-a" placed at the root) and override a child
of a nested property set "properties," where @extends="." is placed.

    db-a.xml: <db>
                 <host>localhost</host>
                 <properties>
                   <a>1</a>
                   <b>2</b>
                 </properties>
              </db>
    mydb.xml: <mydb extends="db-a">
                 <properties extends=".">
                   <a>3</a>
                 </properties>
              </mydb>

Its result would be:

    <mydb>
      <host>localhost</host>
      <properties>
        <a>3</a>
        <b>2</b>
      </properties>
    </mydb>

See [Deep Inheritance](DeepInheritance) for more details.

### Inheritance Path
A path expression used as a value of @extends attribute takes
one of the following forms:

* (default) a relative file path
* URI (= SCHEME ':' PATH)

Examples of relative file paths are following:

    @extends="subdir/filename"
    @extends="../dir/name"

Currently, the following schemes are supported:
* (lib) a library path
* (sys) a path to a system (virtual) document

#### [Library Paths](LibPath)
For small examples, using only (relative) file paths is good
enough to refer to external documents. But it will quickly become
unmanageable when it becomes larger and the reusing relationship
among documents becomes more complex.

Congenio provides a way to (dynamically) associate a name with
a particular directory so that a document can refer to files
in that directory by specifying the name:

    @extends="lib:name:path"

#### [System Paths](SysPath)
The result of inheritance resolution is used as a "snapshot" from which
we can reproduce experiment parameters in a deterministic manner.
Thus, in a later stage of resolution, a value expression cannot generate
a dynamic (non deterministic) value, such as: 

* the current system status (environment variables, the current time)
* (a seed of pseudo) random values

To provide such values in a reproducible manner, Congenio defines them
as a "system document." A system document is a virtual configuration
document whose content is fixed when it is inherited.

Examples of system paths are following:

    extends="sys:env:getenv/JAVA_HOME"
    extends="sys:time:dateTime/MMdd"

### Multiple inheritance (Mixin)

Congenio also supports a special type of multiple inheritance which
works as a [mixin](https://en.wikipedia.org/wiki/Mixin) used in other (usually class-based)
object-oriented programming language.

The feature is useful to create a "plug-in" configuration document that
injects optional features into an experiment configuration (e.g., additional
monitoring instrumentations).

## Snapshot

The resolution of inheritance results in a "snapshot" of a document: all the properties
in prototype documents (including a virtual one) are copied into the resolved document
and modification of these documents will not affect the resolved document. The following
stages of resolution (document unfolding, reference resolution, value expression evaluation)
are done within this resolved document in a deterministic manner. 

This is why the resolved document is encouraged to be preserved for reproducibility
of experiments.
