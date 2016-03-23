# Deep Inheritance

In some case we may want to extend nested properties of a prototype.
Suppose, for example, we want to extend the following document (db-a)
to change the value of db/properties/a from 1 to 3:

    db-a.xml: <db>
                 <host>localhost</host>
                 <properties>
                   <a>1</a>
                   <b>2</b>
                 </properties>
               </db>

That is, we want to generate the following document:

    <mydb>
      <host>localhost</host>
      <properties>
        <a>3</a>
        <b>2</b>
      </properties>
    </mydb>

However, the following document that extends db-a
will not work as we want:

    test.xml: <mydb extends="db-a">
                <properties>
                  <a>3</a>
                </properties>
              </mydb>

It will result in:

    <mydb>
      <host>localhost</host>
      <properties>
        <a>3</a>
      </properties>
    </mydb>

Notice that a property set "properties" is replaced all together and the result
misses the other property value (properties/b) in the original document.

The following document will generate what we expected. Notice that
we have another @extend attribute, placed at mydb/properties.

    mydb.xml: <mydb extends="db-a">
                <properties extends=".">
                  <a>3</a>
                </properties>
              </mydb>

The path "." in this additional extend attribute enables "deep inheritance,"
that applies the inheritance rules to a property set in a nested structure.
The symbol "." means that "we want to extend 'here'" indicating where the
inheritance rule is (recursively) applied.

We can specify any descendant of the extension root (where @extends
is placed with a reference to another document). For example,

    a.xml:    <a>
                <a>
                  <a>
                    <a>3</a>
                    <b>4</b>
                  </a>
                  <b>2</b>
                </a>
              </a>
    test.xml: <test extends="a">
                <a>
                  <a extends=".">
                    <a>5</a>
                  </a>
                </a>
                <c>6</c>
              </test>

The document "test" will be resolved as:

    <test>
      <a>
        <a>
          <a>5</a>
          <b>4</b>
        </a>
        <b>2</b>
      </a>
      <c>6</c>
    </test>

