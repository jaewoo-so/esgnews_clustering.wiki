- Mainly use *.parquet format in this repository. 

** raw data is hidden => *.csv , *.feather, *.parquet is ignored. (in final step)


### Folder rule 

**Folder Structure**

root
├─v01_tfidf
│  │  01_basic_metric_kmean.ipynb
│  │  
│  └─data
└─v02_bert_klue
    └─data


### File name rule

- 00_EDA.ipynb
- 01_metric_compare.ipynb

### notebook Header rule

**data processing**
- Author 
- Data src 
- Summary

```markdown
Autor: so jae woo
Data src :  qesg news / 28 cat / 본문 포함. 
Summary : 기본적인 TfIdf를 적용해 벡터를 만든다. 
```

**experiment**
- Author 
- Data Version 
- Summary 

```markdown
Autor: so jae woo
Data version :  v01 
Summary : 기본적인 basic metric을 사용해서 k-mean 수행.  
```

### 사용 데이터 포멧 
- parquet을 사용한다. 

### 약어 

tr : train
val : validation
te : test
cat : category
n_news : number of news

### 사용 환경 
- ubuntu 20.4
- docker images : 



