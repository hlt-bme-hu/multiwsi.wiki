# multi-prototype embeddings

* EH Huang, R Socher, CD Manning, AY Ng (2012) Improving word representations via global context and multiple word prototypes
<a href="http://www.socher.org/index.php/Main/ImprovingWordRepresentationsViaGlobalContextAndMultipleWordPrototypes" target="_blank">project</a>;
<a href="https://github.com/antonyms/CMultiVec" target="_blank">more recent repo (CMultiVec)</a>;
<a href="https://github.com/kornai/paper/blob/master/Notes/tool/huang_2012.md" target="_blank">CMultiVec howto by Dávid</a>
* A Neelakantan, J Shankar, A Passos… (2015) Efficient non-parametric estimation of multiple embeddings... 
<a href="https://scholar.google.hu/scholar?cites=4125050961423499290&as_sdt=2005&sciodt=0,5&hl=en" target="_blank">scolar</a>; <a href="https://people.cs.umass.edu/~arvind/emnlp2014wordvectors" target="_blank">project</a>; <a href="https://bitbucket.org/makrai/multi-sense-skipgram" target="_blank">tool: Multi-Sense SkipGram (java)</a> 
* J Li, D Jurafsky (2015) Do multi-sense embeddings improve natural language understanding? 
<a href="https://scholar.google.hu/scholar?q=J+Li,+D+Jurafsky+%282015%29+Do+multi-sense+embeddings+improve+natural+language+understanding%3F&hl=en&as_sdt=0&as_vis=1&oi=scholart&sa=X&ved=0ahUKEwjay-qL68zKAhVDiywKHXHLAEoQgQMIHDAA" target="_blank">scholar</a>;
<a href="https://github.com/jiweil/mutli-sense-embedding" target="_blank">tool: mutli-sense-embedding</a>
  * There is inference: given learned sense-specific embeddings and global embeddings, calculate the context-based sense embeddings.
  * two options for training: global (hier softmax) precede multi-sense or joint (neg samp)
* S Bartunov, D Kondrashkin, A Osokin, D Vetrov (2015) Breaking Sticks and Ambiguities with Adaptive Skip-gram. <a href="http://arxiv.org/abs/1502.07257" target="_blank">ArXiv preprint</a>;
<a href="https://github.com/sbos/AdaGram.jl" target="_blank">tool: AdaGram</a>
* Yang Liu, Zhiyuan Liu, Tat-Seng Chua, Maosong Sun (2015) Topical Word Embeddings
  <a href="http://www.aaai.org/ocs/index.php/AAAI/AAAI15/paper/view/9314" target="_blank">paper</a>
  <a href="https://github.com/makrai/topical_word_embeddings" target="_blank">tool: topical_word_embeddings</a>
    * before training the embedding, you need to run  <a href="https://github.com/makrai/gibbsLDA" target="_blank">gibbsLDA</a>
    * three models. In TWE-1 and 3 there is a bug, but TWE-2 works with a little modification. Best results are repoted for TWE-1.


# not now

## no tool (yet)

* X Chen, Z Liu, M Sun (2014) A unified model for word sense representation and disambiguation 
<a href="https://scholar.google.hu/scholar?q=X+Chen,+Z+Liu,+M+Sun+%282014%29+A+unified+model+for+word+sense+representation+and+disambiguation&hl=en&as_sdt=0&as_vis=1&oi=scholart&sa=X&ved=0ahUKEwjJuov86szKAhUC_SwKHbY6DPIQgQMIHDAA" target="_blank">scholar</a>
* Eric Nalisnick, Sachin Ravi (2016) Infinite Dimensional Word Embeddings
<a href="http://arxiv.org/abs/1511.05392" target="_blank">paper</a>

tool: "We plan on releasing the code on GitHub after the paper is accepted somewhere.  The ICLR notification date is Feb 4th, so if all goes well, shortly thereafter."
* J Guo, W Che, H Wang, T Liu (2014) Learning sense-specific word embeddings by exploiting bilingual resources
* H Wu, D Dong, W He, X Hu, D Yu… (2014) Improve statistical machine translation with context-sensitive bilingual semantic embedding model
* F Tian, H Dai, J Bian, B Gao… (2014) A probabilistic model for learning multi-prototype word embeddings, "Skip-Gram Mixture" 
<a href="https://scholar.google.hu/scholar?q=F+Tian,+H+Dai,+J+Bian,+B+Gao%E2%80%A6+%282014%29+A+probabilistic+model+for+learning+multi-prototype+word+embeddings&hl=en&as_sdt=0&as_vis=1&oi=scholart&sa=X&ved=0ahUKEwi038eF68zKAhUFBSwKHXSGDTEQgQMIHDAA" target="_blank">scholar</a>;
<a href="https://github.com/Microsoft/distributed_skipgram_mixture" target="_blank">tool on the DMTK parameter server: distributed_skipgram_mixture</a>;

## biling embed

* M-Thang Luong, H Pham, CD Manning (2015) Bilingual word representations with monolingual quality in mind
  * sentence alignment
<a href="https://scholar.google.hu/scholar?cluster=3544136566278989017&hl=en&as_sdt=0,5&sciodt=0,5" target="_blank">scolar</a>; 
<a href="http://stanford.edu/~lmthang/bivec/" target="_blank">tool: bivec</a>
* Klementiev et al., 2012; 
* Hermann and Blunsom, 2014; 
* Koˇcisk ́y et al., 2014; 
* Chandar A P et al., 2014; 
* Gouws et al., 2014
* or probably more recent ones

## misc

* SK Jauhar, C Dyer, E Hovy (2015) _Ontologically_ Grounded Multi-sense Representation Learning for Semantic Vector Space Models
* M Faruqui, Y Tsvetkov, D Yogatama, C Dyer… (2015) Sparse overcomplete word vector representations
* M Tsubaki, K Duh, M Shimbo, Y Matsumoto (2013) Modeling and Learning Semantic Co-Compositionality through Prototype Projections and Neural Networks.
* R Chitnis, J DeNero (2015) Variable-length word encodings for neural translation models
