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

## Cascading References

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

