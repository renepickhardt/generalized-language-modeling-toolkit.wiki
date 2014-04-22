[Download the Stanford POS Tagger](http://nlp.stanford.edu/software/tagger.shtml#Download)

Install the `.jar` into your local Maven Repository.

    mvn install:install-file \
      -Dfile=stanford-postagger-3.3.1.jar -Djavadoc=stanford-postagger-3.3.1-javadoc.jar -Dsources=stanford-postagger-3.3.1-src.jar \
      -DgroupId=edu.stanford.nlp -DartifactId=stanford-pos-tagger -Dversion=3.3.1 -Dpackaging=jar

## Tagset

The Stanford POS Tagger uses the [Penn Treebank Tagset](http://www.ling.gu.se/~lager/mogul/brill-tagger/penn.html).