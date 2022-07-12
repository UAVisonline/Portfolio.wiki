* 아래 소개할 모든 Algorithm Script는 Python으로 작성되었습니다. 

# Apriori Algorithm 구현 (apriori.py)
해당 프로젝트는 수많은 Transaction에 대해 서로 겹치는 ItemSet(Support) 및 연관관계 ItemSet(Confidence)를 조사하여, 사용자가 설정한 목표치보다 높은 Confidence 및 Support를 갖는 ItemSet을 반환하는 작업을 시행하는 Apriori Algorithm을 만드는 것을 목표로 하였다.    

프로젝트에 있어서 Input은 Transaction의 Itemset 항목들로 주어졌으며 ItemSet은 공백으로, Transaction은 줄바꿈으로 구분하고 있으며, 그 형태는 아래와 같다.
```
7	14
9
18	2	4	5	1
15	7	6	11	18	9	12	19	14
9
10
1	13	8	9	3	16	4
......
```
이에 대해 Output은 위에서 이야기한대로 Itemset의 Confidence 및 Support를 반환하며 형태 상 아래와 같다.
```
 A  ⊂    B    support  confidence
{3}	{16}	25.2	 84.0
{16}	{3}	25.2	 59.43
{3}	{17}	7.6	 25.33
......
```

### 1.main 함수

### 2.support 구하기

### 3.confidence 구하기 및 결과 출력


***
# Decision Tree Algorithm 구현




***
# DBSCAN Algorithm