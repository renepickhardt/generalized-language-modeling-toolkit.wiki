[Download the Stanford POS Tagger](http://nlp.stanford.edu/software/tagger.shtml#Download)

Install the `.jar` into your local Maven Repository.

    mvn install:install-file -Dfile=stanford-postagger.jar -DgroupId=edu.stanford.nlp -DartifactId=stanford-pos-tagger -Dversion=3.3.1 -Dpackaging=jar