# Value Expression
A value expression (@exp attribute) is used with a reference to
convert a value that is copied by reference resolution.
The following is an example use case:

    <host>localhost</host>
    <property name="javax.persistence.jdbc.url"
          exp="concat('')">
      <e>jdbc:mysql://</e>
      <e ref="host"/>
      <e>:3306</e>
    </property>

After a reference (@ref="host") is resolved with a value
"localhost", an expression (@exp="concat('')") is resolved
as:

    <host>localhost</host>
    <property name="javax.persistence.jdbc.url">
       jdbc:mysql://localhost:3306
    </property>


## Expressions
### concat
A concat expression transforms a list of values
into a concatenated string (with a given separator).

    <test>
      <msg exp="concat(' ')">
        <a>This</a><b>is</b><c>a</c><d>test</d>
      </msg>
      <host exp="concat('.')">
        <a>www</a><a>test</a><a>com</a>
      </host>
    </test>
    ==>
    <test>
      <msg>This is a test</msg>
      <host>www.test.com</host>
    </test>

### arithmetic aggregation (+/*)
An expression "+" transforms a list of numbers
to their sum:

    <test exp="+"><v>3</v><v>1</v><v>2</v></test>
    ==>
    <test>6</test>

### find
A find expression extracts a value using a
regular expression.

### jsondump
A jsondump expression converts a structured
input into its text form in JSON.

    <test exp="jsondump">
      <a type="number">1</a><b>2</b>
    </test>
    ==>
    <test>{"a":1,"b":"2"}</test>

    <test exp="jsondump">
      <a>1</a><b type="number" exp="concat('.')"><c>2</c><d>3</d></b>
    </test>
    ==>
    <test>{"a":"1","b":2.3}</test>

    <test exp="jsondump">
      <a>1</a><b type="array"><c exp="+"><v>3</v><v>4</v></c><d>5</d></b>
    </test>
    ==>
    <test>{"a":"1","b":[7,"5"]}</test>

## List Functions
Under the value expression, elements
are evaluated as a function.


### slice(from,to,of)

    <test exp="concat(' ')">
       <slice>
         <from>2</from>
         <to>4</to>
         <of>
          <v>0</v><v>1</v><v>2</v><v>3</v><v>4</v>
          <v>5</v><v>6</v><v>7</v><v>8</v><v>9</v>
         </of>
       </slice>
    </test>
    <test>2 3</test>

### split(with)

    <test exp="concat(':')">
      <split with=",">a,b,c,d</split>
    </test>
    ==>
    <test>a:b:c:d</test>

    <test exp="concat(',')">
      <slice from="2" to="6">
        <split with=",">0,1,2,3,4,5,6,7,8,9</split>
      </slice>
    </test>
    ==>
    <test>2,3,4,5</test>

### map(path)


### findAll(pattern,group)



