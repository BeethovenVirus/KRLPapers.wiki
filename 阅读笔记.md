## Survey
### 知识表示学习研究进展 2016 刘知远

表示学习：将研究对象的语义信息表示成稠密低维实值向量(低维空间中对象距离越近语义相似度越高)，知识表示学习面向知识库中实体和关系进行表示学习。
知识库：
- 语义知识库 wordnet
- 世界知识库 Freebase
知识库产品：
- 谷歌知识图谱
- 微软Bing Satori
- 百度知心
- 搜狗知立方
知识库描述现实世界中的实体间的关系，知识库的主要研究目标：从无结构的互联网信息获取有结构知识，自动融合构建知识库、服务知识推理等相关应用。
**知识表示是知识获取与应用的基础**

基于网络形式的知识表示面临诸多挑战性的问题，主要包括：
1. 计算效率问题：往往需要设计专门的图算法，存在可移植性差问题
2. 数据稀疏问题：大规模知识库遵守长尾分布，在长尾部分的实体和关系上，面临严重的数据稀疏问题，长尾部分的罕见实体由于只有极少的知识和路径涉及，对实体的语义和推理关系准确率低。

表示学习的研究：
- 单词 
  - ACL 2010 word representations: A simple and general method for semi-supervised learning
- 短语 
  - NIPS 2013 distributed representations of words and phrases and their compositionality
  - AAAI 2015 phrase type sensitive tensor indexing model for semantic composition
- 实体
  - IJCAI 2015 Representation learning for measuring entity relatedness with rich information
- 句子
  - NIPS 2014 Convolutional neural network architectures for matching natural language sentences
- 文档
  - ACM 2014 Distributed representations of sentences and documents
- 社会网络
  - ACM 2014 Deepwalk: Online learning of social representations
  - ACM 2015 LINE: Large-scale information network embedding
  - IJCAI 2015 Network representation learning with rich text information

在词方面：
- 一词多义
  - ACL 2012 Improving word representations via global context and multiple word prototypes
  - HLT-NAACL 2010 Multi-prototype vector-space models of word meaning
  - ACM 2014 A probabilistic model for learning multi-prototype word embedding
- 语义组合
  - AAAI 2015 Phrase type sensitive tensor indexing model for semantic composition
  - ACL 2013 Parsing with compositional vector grammars
  - ACL 2013 Recursive deep models for semantic compositionality over a sentiment treebank
  - ACL 2012 Semantic compositionality through recursive matrix-vector spaces
- 可解释性
  - COLING 2012 Learning effective and interpretable semantic models using non-negative sparse embedding
  - ACL 2014 Interpretable semantic vectors from a joint model of brain-and text-based meaning
  - ACL 2015 Sparse overcomplete word vector representations 
