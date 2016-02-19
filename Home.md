This page is in Hungarian in part. English translation is planned just after the ACL submission 29 Feb. If you need it, please let us know, e.g. makrai.hlt@gmail.com

# determining the number of word senses

* (Gábor) from monolingual dictionaries (Longman, Collins)
  * the number of senses attributed by the lexicographers
  * comparing 4lang graphs of different meanings
* (Gábor) [from bilingual dictionaries](https://github.com/makrai/multiwsi/wiki/ambiguity-level-from-bilingual-dictionaries)
* (Dávid és Marci) with non-uniform [multi-prototype embeddings (MPE)](https://github.com/makrai/multiwsi/wiki/tool)
* attic: (Dávid és Marci) különböző _k_ jelentésszámokkal _k_-uniform vagy max _k_ jelentést tartalmazó embedding tanítani, és azt vizsgálni, hogy a több jelentés jobban leírja-e az adatot

# további lépések

* compare the distribution of words sense numbers
  * parametric families of distribution: [gamma](https://en.wikipedia.org/wiki/Gamma_distribution) and [beta](https://en.wikipedia.org/wiki/Beta_distribution) distribution
* compare the ambiguity levels of each word form by different sources
* translation from MPE
  * preproc: egyértelműsítő cimkékkel ellátni egy korpuszt, például a _UMBC WebBase corpus_ t
  * az egyértelműsített korpuszon sima embeddinget tanítani
  * tesztelni, hogy MPE-k (az out-of-the-boxok is, de különösen a mienk: az uniformakból összevágott illetve az egyértelműsített korpuszon tanított) jobbak-e szófordításban, mint a simák

# graph of word senses

* H Younb, L Sutton, E Smithe, C Moore, JF Wilkinsf, I Maddiesonh, W Croft and T Bhattacharyai (2016) [On the universal structure of human lexical semantics](http://www.pnas.org/content/early/2016/01/25/1520752113.full.pdf)
* nagy összefüggő komponens Johannes Dellert () [Evaluating Cross-Linguistic Polysemies as a Model of
Semantic Change for Cognate Finding](https://svn.spraakdata.gu.se/kbc/public/web/workshop/papers/5.pdf)