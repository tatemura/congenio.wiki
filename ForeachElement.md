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


