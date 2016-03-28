# Document Unfolding (foreach)

A foreach element is used to represent a series of configurations in one document.
The resolution of foreach "unfolds" a document into multiple documents with different
value assignments.

For example, the following document uses a foreach element to represent
different value assignments to a property threadNum:

    <param>
      <foreach name="threadNum" sep=",">8,16,32</foreach>
    <param>

This document is unfolded into the following sequence of documents:

    #0: <param><threadNum>8</threadNum></param>
    #1: <param><threadNum>16</threadNum></param>
    #2: <param><threadNum>32</threadNum></param>

If a document has multiple foreach elements, it will generate
a Cartesian product of them:

    <param>
      <foreach name="threadNum" sep=",">8,16,32</foreach>
      <foreach name="bufferSize" sep=",">1000,2000</foreach>
    <param>
    ==>
    #0: <param><threadNum>8</threadNum><bufferSize>1000</bufferSize></param>
    #1: <param><threadNum>8</threadNum><bufferSize>2000</bufferSize></param>
    #2: <param><threadNum>16</threadNum><bufferSize>1000</bufferSize></param>
    #3: <param><threadNum>16</threadNum><bufferSize>2000</bufferSize></param>
    #4: <param><threadNum>32</threadNum><bufferSize>1000</bufferSize></param>
    #5: <param><threadNum>32</threadNum><bufferSize>2000</bufferSize></param>

The order of documents are generated as if there is a nested loop

    foreach threadNum in [8,16,32]
        foreach bufferSize in [1000, 2000]

Notice, however, that an experiment should not depend on its order in the unfolded
sequence. The main reason we introduce the order is to assign an index (ID) to each
document so that we can indicate a specific experiment to reproduce later.

## Values of foreach
By default, a foreach element takes values as its child elements:

    <param><foreach name="a"><e>1</e><e>2</e></foreach></param>

Alternatively, it can take a text value and a separator (specified
with @sep attribute):

    <param><foreach name="a" sep=",">1,2</foreach></param>

The latter approach is easy when the values are primitive literals
(text or number values). On the other hand, the former approach can
take any complex values.

The following is an example that takes a complex value, where
multiple parameter values are grouped as one structured value:

    <param>
      <foreach name="workload">
         <w><users>100000</users><threads>100</threads></w>
         <w><users>200000</users><threads>200</threads></w>
      </foreach>
      <foreach name="server">
         <s><threads>32</threads><buffer>100K</buffer></s>
         <s><threads>64</threads><buffer>200K</buffer></s>
      </foreach>
    </param>

The following example generates experiment configurations,
each of which uses a different database template (for a different
RDBMS):

    <param>
      <foreach name="db">
          <db extends="mysql"/>
          <db extends="postgres"/>
      </foreach>
      <database ref="db">
        <host>localhost</host>
        <name>testdb</name>
      </database>
    </param>

## Location of foreach
A foreach element can be placed only at the top level (as a child
of the root element).

In order to generate configurations with changing values located in
descendants, use foreach and reference together:

    <param>
      <foreach name="serverNum" sep=" ">1 2 3</foreach>
      <foreach name="workloadSize" sep=" ">1M 2M 3M</foreach>
      <config>
        <server extends="myserver">
          <cluster extends="serverpool">
            <size ref="serverNum/> 
          </cluster>
        </server>
        <client>
          <workload extends="myworkload">
            <scale ref="workloadSize"/>
               ...
          </workload>
        </client>
      </config>
    </param>


