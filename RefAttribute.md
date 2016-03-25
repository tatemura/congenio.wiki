# Reference Resolution

A reference (@ref attribute) is provided to refer to a value (subtree) within the same document. It is useful to describe configuration that comprise of multiple components that share the same values.

    <test>
      <a>1</a>
      <b ref="a"/>
    </test>

The result of resolution is as follows:

    <test>
      <a>1</a>
      <b>1</b>
    </test>

The path expression for a reference is simple and limited compared to
XPath (a standard path expression for XML documents). It only supports a path
to follow downwards to a direct child ('/') and it does not support referring to
multiple elements.

    <test>
      <b><a>1</a></b>
      <c><b><a ref="b/a"/></b></c>
    </test>
    ==>
    <test>
      <b><a>1</a></b>
      <c><b><a>1</a></b></c>
    </test>

Instead of providing upward paths (like parent/descendant axis in XPath),
it provides upward search: if the path does not match with its siblings, it
will search for the siblings of its parent (and repeat it until match is found
or it reaches the root):

    <test>
      <a>1</a>
      <b><c ref="a"/></b>
    </test>
    ==>
    <test>
      <a>1</a>
      <b><c>1</c></b>
    </test>


For detailed behaviors including some corner cases, see the
[test cases](https://github.com/tatemura/congenio/tree/master/src/test/resources/refxml)
in the source code repository.

## Cascading References
In some cases, the property that is referred to by @ref
may also have a reference (or its descendants may have references).
In such a case, these (cascading) references must be resolved first.
The following example shows what it means:

    <test>
      <a><c ref="d"/><d>2</d></a>
      <b ref="a/c"/>
      <d>1</d>
    </test>
    ==>
    <test>
      <a><c>2</c><d>2</d></a>
      <b>2</b>
      <d>1</d>
    </test>

In this example b has a reference to c and c has a reference to
d. To resolve the reference at b, the reference c must be resolved
first (which points to c's sibling e whose value is 2) before b is
resolved.

Why not the other way? If the reference
at b is resolved without resolving the reference at c, the property b will
now have a reference to "d" (copied from c as resolution). Then it would point
at b's sibling d whose value is 1. This means that the intention of a reference
changes when it is copied to somewhere... that is very confusing.

## Extending References
When @ref is placed at a non-empty property set,
the inheritance rule is applied:

    <test>
      <a><c>1</c><d>2</d></a>
      <b ref="a"><b>0</b><c>0</c></b>
    </test>
    ==>
    <test>
      <a><c>1</c><d>2</d></a>
      <b><c>0</c><d>2</d><b>0</b></b>
    </test>

