# Command Line Interface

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

To generate files from a document, specify the output directory with
"outdir" option. In the target directory, the command will generate
(1) a subdirectory "out" which contains resolved results (00000000.xml, 00000001.xml,...),
and (2) snapshot.xml which is the result of extension.

    % congen --outdir result example.xml
    % ls result
    % ls result/out
    % cat result/snapshot.xml

In order to generate JSON files, specify "json" option:

    % congen --outdir result --json example.xml

The resolved files are in JSON format (00000000.json,...).

