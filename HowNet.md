## 什么是HowNet
HowNet 秉承还原论思想，认为词汇/词义可以用更小的语义单位来描述。这种语义单位被称为「义原」（Sememe），顾名思义就是原子语义，即最基本的、不宜再分割的最小语义单位。
在英语世界中最具知名度的是 WordNet，采用同义词集（synset）的形式标注词汇/词义的语义知识。HowNet 采取了不同于 WordNet 的标注思路，可以说是我国学者为 NLP 做出的最独具特色的杰出贡献。
### 怎么表示
「顶点」一词在 HowNet 有两个代表义项，分别标注义原信息如下，其中每个「xx|yy」代表一个义原，「|」左边为英文右边为中文；义原之间还被标注了复杂的语义关系，如 host、modifier、belong 等，从而能够精确地表示词义的语义信息。


```
#1DEF={Boundary|界限:host={entity|实体},modifier={GreaterThanNormal|高于正常:degree={most|最}}}顶点 
#2DEF={location|位置:belong={angular|角},modifier={dot|点}}
```

---
参考资料：
- 刘知远：在深度学习时代用HowNet搞事情
- https://www.jiqizhixin.com/articles/2018-01-09-2
