# Syntax is the Key to Semantics: Universal Dependencies and Abstract Meaning Representation

This dataset is an AMR annotation of the 1000 sentences of the [English-Parallel-UD](https://github.com/UniversalDependencies/UD_English-PUD) treebank provided by the [Universal Dependencies](https://universaldependencies.org/) (UD) project. In addition to English, UD provides the same 1000 sentences translated by professional translators into 21 languages:
 * [Arabic](https://github.com/UniversalDependencies/UD_Arabic-PUD),
  [Chinese](https://github.com/UniversalDependencies/UD_Chinese-PUD),
  [Czech](https://github.com/UniversalDependencies/UD_Czech-PUD),
  [Finnish](https://github.com/UniversalDependencies/UD_Finnish-PUD),
  [French](https://github.com/UniversalDependencies/UD_French-PUD),
  [Galician](https://github.com/UniversalDependencies/UD_Galician-PUD),
  [German](https://github.com/UniversalDependencies/UD_German-PUD),
  [Hindi](https://github.com/UniversalDependencies/UD_Hindi-PUD),
  [Indonesian](https://github.com/UniversalDependencies/UD_Indonesian-PUD),
  [Icelandic](https://github.com/UniversalDependencies/UD_Icelandic-PUD),
  [Italian](https://github.com/UniversalDependencies/UD_Italian-PUD),
  [Japanese](https://github.com/UniversalDependencies/UD_Japanese-PUD),
  [Korean](https://github.com/UniversalDependencies/UD_Korean-PUD),
  [Polish](https://github.com/UniversalDependencies/UD_Polish-PUD),
  [Portuguese](https://github.com/UniversalDependencies/UD_Portuguese-PUD),
  [Russian](https://github.com/UniversalDependencies/UD_Russian-PUD),
  [Spanish](https://github.com/UniversalDependencies/UD_Spanish-PUD),
  [Swedish](https://github.com/UniversalDependencies/UD_Swedish-PUD),
  [Thai](https://github.com/UniversalDependencies/UD_Thai-PUD),
  and [Turkish](https://github.com/UniversalDependencies/UD_Turkish-PUD).

750 of the sentence are originally in English (IDs starting with `n01` or `w01`), the other 250 sentences are originally in German (02), French
(03), Italian (04) or Spanish (05) and translated via English to the other languages.

For example the following graph represents the sentence `n01001013`:

<img src="images/sem.png" width="300px" alt="AMR graph for sentence n01001013"/>

And corresponds to the dependency syntax trees in different languages:

* English <img src="images/synt-en.png" alt="UD annotation of sentence n01001013 in English"/>
* French <img src="images/synt-fr.png" alt="UD annotation of sentence n01001013 in its French translation"/>
* Turkish <img src="images/synt-tr.png" alt="UD annotation of sentence n01001013 in its Turkish translation"/>
* Arabic <img src="images/synt-ar.png" alt="UD annotation of sentence n01001013 in its Arabic translation"/>
* Finnish <img src="images/synt-fi.png" alt="UD annotation of sentence n01001013 in its Finnish translation"/>
* German <img src="images/synt-de.png" alt="UD annotation of sentence n01001013 in its German translation"/>
* Hindi <img src="images/synt-hi.png" alt="UD annotation of sentence n01001013 in its Hindi translation"/>
* Chinese <img src="images/synt-zh.png" alt="UD annotation of sentence n01001013 in its Chinese translation"/>

# Licence 

* The sentences from UD-English-PUD are licensed under the [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
* The AMR graphs are licensed under [Attribution-ShareAlike 4.0 International, CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)

# Reference

If you use this dataset, please cite our [article](https://universaldependencies.org/udw26/papers/7_Paper.pdf):

```
@inproceedings{heinecke2026-PUD,
  author = {Heinecke, Johannes},
  booktitle = {Ninth Workshop on Universal Dependencies @ LREC 2026},
  title = {{Syntax is the Key to Semantics: Universal Dependencies and Abstract Meaning Representation}},
  year = {2026},
  address = {Palma de Mallorca, Spain},
  url = {https://universaldependencies.org/udw26/papers/7_Paper.pdf}
}
```
