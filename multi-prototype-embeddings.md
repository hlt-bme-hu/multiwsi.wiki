# multi-prototype embeddings

* EH Huang, R Socher, CD Manning, AY Ng (2012) Improving word representations via global context and multiple word prototypes
[project](http://www.socher.org/index.php/Main/ImprovingWordRepresentationsViaGlobalContextAndMultipleWordPrototypes)
<a href="http://www.socher.org/index.php/Main/ImprovingWordRepresentationsViaGlobalContextAndMultipleWordPrototypes" target="_blank">[project]</a>
* A Neelakantan, J Shankar, A Passos… (2015) Efficient non-parametric estimation of multiple embeddings... 
[scolar](https://scholar.google.hu/scholar?cites=4125050961423499290&as_sdt=2005&sciodt=0,5&hl=en); 
[tool: Multi-Sense SkipGram (java)](https://bitbucket.org/jeevan_shankar/multi-sense-skipgram) 
* F Tian, H Dai, J Bian, B Gao… (2014) A probabilistic model for learning multi-prototype word embeddings, "Skip-Gram Mixture" 
[scholar](https://scholar.google.hu/scholar?q=F+Tian,+H+Dai,+J+Bian,+B+Gao%E2%80%A6+%282014%29+A+probabilistic+model+for+learning+multi-prototype+word+embeddings&hl=en&as_sdt=0&as_vis=1&oi=scholart&sa=X&ved=0ahUKEwi038eF68zKAhUFBSwKHXSGDTEQgQMIHDAA);
[tool on the DMTK parameter server: distributed_skipgram_mixture](https://github.com/Microsoft/distributed_skipgram_mixture);
* J Li, D Jurafsky (2015) Do multi-sense embeddings improve natural language understanding? 
[scholar](https://scholar.google.hu/scholar?q=J+Li,+D+Jurafsky+%282015%29+Do+multi-sense+embeddings+improve+natural+language+understanding%3F&hl=en&as_sdt=0&as_vis=1&oi=scholart&sa=X&ved=0ahUKEwjay-qL68zKAhVDiywKHXHLAEoQgQMIHDAA);
[tool: mutli-sense-embedding](https://github.com/jiweil/mutli-sense-embedding)
  * There is inference: given learned sense-specific embeddings and global embeddings, calculate the context-based sense embeddings.
  * two options for training: global (hier softmax) precede multi-sense or joint (neg samp)
* M-Thang Luong, H Pham, CD Manning (2015) Bilingual word representations with monolingual quality in mind
  * sentence alignment

[scolar](https://scholar.google.hu/scholar?cluster=3544136566278989017&hl=en&as_sdt=0,5&sciodt=0,5); 
[tool: bivec](http://stanford.edu/~lmthang/bivec/)
* S Bartunov, D Kondrashkin, A Osokin, D Vetrov (2015) Breaking Sticks and Ambiguities with Adaptive Skip-gram. [ArXiv preprint](http://arxiv.org/abs/1502.07257);
[tool: AdaGram](https://github.com/sbos/AdaGram.jl)
* Topical Word Embeddings (2015) Yang Liu, Zhiyuan Liu, Tat-Seng Chua, Maosong Sun
[paper](http://www.aaai.org/ocs/index.php/AAAI/AAAI15/paper/view/9314)
[tool: topical_word_embeddings](https://github.com/largelymfs/topical_word_embeddings)
  * three models

# not now

## no tool (yet)

* X Chen, Z Liu, M Sun (2014) A unified model for word sense representation and disambiguation 
[scholar](https://scholar.google.hu/scholar?q=X+Chen,+Z+Liu,+M+Sun+%282014%29+A+unified+model+for+word+sense+representation+and+disambiguation&hl=en&as_sdt=0&as_vis=1&oi=scholart&sa=X&ved=0ahUKEwjJuov86szKAhUC_SwKHbY6DPIQgQMIHDAA)
* Eric Nalisnick, Sachin Ravi (2016) Infinite Dimensional Word Embeddings
[paper](http://arxiv.org/abs/1511.05392)
tool: "We plan on releasing the code on GitHub after the paper is accepted somewhere.  The ICLR notification date is Feb 4th, so if all goes well, shortly thereafter."
* J Guo, W Che, H Wang, T Liu (2014) Learning sense-specific word embeddings by exploiting bilingual resources
* H Wu, D Dong, W He, X Hu, D Yu… (2014) Improve statistical machine translation with context-sensitive bilingual semantic embedding model

## misc

* * SK Jauhar, C Dyer, E Hovy (2015) _Ontologically_ Grounded Multi-sense Representation Learning for Semantic Vector Space Models
* M Faruqui, Y Tsvetkov, D Yogatama, C Dyer… (2015) Sparse overcomplete word vector representations
* M Tsubaki, K Duh, M Shimbo, Y Matsumoto (2013) Modeling and Learning Semantic Co-Compositionality through Prototype Projections and Neural Networks.
* R Chitnis, J DeNero (2015) Variable-length word encodings for neural translation models
