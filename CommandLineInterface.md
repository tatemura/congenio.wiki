
To see command line options

    % congen --help

    usage: congen
     -b,--base <FILE>         base document to extend
     -e,--extend-only         resolve extention only
     -h,--help                show help message
     -i,--index <N>           output Nth document
     -j,--json                output json
     -L <LIB_NAME=PATH>       define a lib path
     -o,--outdir <DIR_NAME>   output directory
     -p,--path <DOC_PATH>     output a path in document

The following command will resolve a document and show the result (to STDOUT).

    % congen example.xml

The "index" option is used to generate only one of unfolded documents:

    % congen --index 0 example.xml

To generate files from a document, specify the output directory with
"outdir" option. In the target directory, the command will generate
(1) a subdirectory "out" which contains resolved results (00000000.xml, 00000001.xml,...),
and (2) snapshot.xml which is the result of extension.

    % congen --outdir result example.xml
    % ls result
    % ls result/out
    % cat result/snapshot.xml

The snapshot file is useful to reproduce a resolved document in "out" subdirectory
even after the original documents (example.xml or documents that are referred to).
The following command generates the second document (for the second experiment run).

   % congen --index 1 result/snapshot.xml

One good practice is to keep snapshot.xml with the experiment results (e.g. commit them
together with a version control system) and discard files in "out".


In order to generate JSON files, specify "json" option:

    % congen --outdir result --json example.xml

The resolved files are in JSON format (00000000.json,...).

