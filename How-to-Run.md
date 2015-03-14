##Basics##
Usage: cabal run -- [OPTION]

If exe is named loki: ./loki [OPTION]

Example: cabal run -- -c -t py -i asdf.loki -o asdf.out.js

Example: loki -c -t py -i asdf.loki -o asdf.out.js

###Options:###
*  -c,      --compile
* &emsp;&emsp;If present, should only compile (no execution)
*  -i IN,   --input-file IN
* &emsp;&emsp;IN is the file to use as input
*  -o OUT,  --output-file OUT
* &emsp;&emsp;OUT is the file to write the output to
*  -t TYPE, --type TYPE
* &emsp;&emsp;TYPE=[py|js] is what language to compile to
*  -l EXPR, --lisp-expr EXPR
* &emsp;&emsp;If present, only execute EXPR