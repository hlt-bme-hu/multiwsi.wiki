## embeddings
|                    | hu embed | en embed | has global | is adaptive | disambig |
|--------------------|----------|----------|------------|-------------|----------|
| CMultiVec          |          | [umbc](/mnt/store/ndavid/LM/Others/CMultiVec3/huang/corpus_en) same as [here?](/mnt/store/hlt/Language/English/Embed/multiprot/CMultiVec/umbc)| no, but original: `umbc.embed`| N/A  | yes | 
| Neelakantan        | wk       | [umbc](/mnt/store/hlt/Language/English/Embed/multiprot/neelakantan)     | no           | no            | N/A | 
| jiweil/mutli       | [wk](/mnt/store/hlt/Language/Hungarian/Embed/multiprot/jiweil/webkorp)       |          | yes  |  yes           |  no | 
| adagram            | wk,mnsz  |          |            |             | |
| Topical (LDA)      |          |          |            |             | | 

## correlations
correlations of the number of meanings
### hu
|                    | CMultiVec     | Neelakantan | jiweil | adagram | Topical (LDA) |
|--------------------|---------------|-------------|--------|---------|---------------|
| CMultiVec          |               |             |        |         |               |
| Neelakantan        |               |             |        |         |               |
| jiweil             |               |             |        |         |               |
| Topical (LDA)      |               |             |        |         |               |

### en
|                    | CMultiVec     | Neelakantan | jiweil | adagram | Topical (LDA) |
|--------------------|---------------|-------------|--------|---------|---------------|
| CMultiVec          |               |             |        |         |               |
| Neelakantan        |               |             |        |         |               |
| jiweil             |               |             |        |         |               |
| Topical (LDA)      |               |             |        |         |               |

## number of senses
* correlations az adat és a scriptek, amin alapulnak: /mnt/store/hlt/Work/MultiWSI
* a hom könyvtár alatt vannak a file-ok a jelentésszámokkal (korábban? itt volt: `nessie:/home/gaebor/multi-wsi/hom`)