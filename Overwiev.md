**###TODO###**: How to we integrate settings like number of cores and memory into this?

**###TODO###**: These are all cmdline options. Do we keep config file(s)? (I'd like to). How?

**GLMTK** (*generalized language model toolkit*) is a toolkit to aggregate counts of skipped n-grams in a corpus ([`glmtk-count`](#glmtk-count)) and to estimate a language model based on those counts ([`glmtk`](#glmtk)).

### glmtk-count

`glmtk-count` parses a given corpus and aggregates *absolute* and *continuation* counts of skipped n-grams.

    glmtk-count [params] "corpus.txt"

Will parse `corpus.txt` and create output in a directory named `corpus`.

Possible parameters:

Param Short | Param Long | Param Describtion
----------- | ---------- | -----------------
`-o`&nbsp;`<outputdir>` | `--output`&nbsp;`<outputdir>` | Set output directory to *outputdir*. (*Default: Same as input file with extension*).
`-n`&nbsp;`<N>` | `--model-length`&nbsp;`<N>` | Compute n-grams up to model length *N*. (*Default: N=5*).
`-t` | `--count-pos` | If set, will include counts of part of speeches.
`-T` | `--tag-pos` | If set, corpus will be part of speech tagged before counting (*automatically sets* `-t`).
`-p`&nbsp;`<Patterns>` | `--patterns`&nbsp;`<Patterns` | Controls what type of skipped n-grams should be counted. Possible Values: <br/>&nbsp;&nbsp;&nbsp;&nbsp;`noskp`: No Skips <br/>&nbsp;&nbsp;&nbsp;&nbsp;`cmbskp`: Skips placed combinatorially at all positions (*Default*). <br/>**###TODO###**: addional options?
`-c` | `--no-contcounts` | If set, will not aggreagte continuation counts.
 | `--keep-temp` | If set, will not delete temp files.

**###TODO###**: Options for `UNK`, `BOS`/`EOS` and Vocab?

### glmtk

`glmtk` takes a counted corpus (from `glmtk-count`) and estimates a language model based on it.

    glmtk [params] "corpus"

**###TODO###**: What does `glmtk` compute? Is tied to the question about output formats.