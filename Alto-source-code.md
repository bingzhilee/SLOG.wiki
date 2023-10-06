## Key Alto Classes for SLOG Implementation

[Alto source code](https://github.com/coli-saar/alto)
- `src/main/java/de/saar/coli/algebra/OrderedFeatureTreeAlgebra` defines the operations that you can use on the "semantics" interpretation

- `src/main/java/de/de/up/ling/irtg/script/CogsCorpusGenerator` samples sentences and trees and prints them in variable-free format of COGS meaning representation. SLOG adapted the original [`CogsCorpusGenerator`](https://github.com/coli-saar/alto/commit/97cc23c5cf2273fd090adbbab25be6c30e79d15a#diff-8b7a5f7def6886ee57fed4c751a43822ff0635900246bc133007736c6a6cae21) class to further filter sentences with duplicated lemma occurrences and to add 'center-embedding depth' option. 

You can find javadoc [here](https://javadoc.jitpack.io/com/github/coli-saar/alto/master-SNAPSHOT/javadoc/).

## Customizing alto-cogs

- Clone the repository. 
```
git clone https://github.com/coli-saar/alto
```

This creates a folder `alto` under your current working directory. 

- And then modify `src/main/java/de/de/up/ling/irtg/script/CogsCorpusGenerator` class according to your needs. 

- Change to the folder `alto` and build a customized version of Alto:
```
./gradlew build
```
You will find the results in `build/libs/alto-<version>.jar` (for just the Alto classes themselves) and `alto-<version>-all.jar` (for a "fat jar" that contains the Alto classes together with all libraries on which Alto depends). The generation of SLOG used `alto-<version>-all.jar` file. For instance:
```
java -cp alto-2.3.8-SNAPSHOT-all.jar de.up.ling.irtg.script.CogsCorpusGenerator \
         --count 1000 \
         --suppress-duplicates \
         --pp-depth 0-2 \
         --cp-depth 0-2 \
         --cemb-depth 0-2 preprocessed_PP_modif_iobj_gen.irtg > varfree_PP_modif_iobj_gen.tsv
```
