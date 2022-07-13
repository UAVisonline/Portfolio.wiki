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
프로그램은 (숫자),(input name),(output name) 순서로 3개의 인자를 받는다. 이 때 main함수에서는 첫번째 인자를 support, confidence 기준치로 삼으며 그 후 input file을 읽어 transaction Itemset을 transactions 전역변수에 집어넣는다. 이 때 지역변수 items를 선언해 새로운 Item을 집어넣을 때마다 해당 item을 items 변수에도 넣어주어 전체 Itemset의 어떤 item 종류가 있는지 표기하도록 한다. (Line 326~348)     
     
그 뒤 items 변수를 이용해 itemset_sup class 객체를 만든다. 이렇게 생성되는 Itemset 객체는 크기가 1인 itemset에 대한 support를 구할 수 있으며 이를 이용, Scan function을 통해 support를 계산하도록 한다. (Line 350~361)

### 2.support 구하기 
scan function은 Support를 구해야 하는 itemset 모음과 해당 Scan function이 몇번째로 실행된지 표시하는 iteration 인자를 갖는다. 우선 itemset 모음에서 하나씩 itemset을 뽑아 전체 transaction과 비교를 진행, support 기준치를 만족하면 satisfied_itemset에 이를 넣고 그렇지 않은 경우 unsatisfied_itemset에 집어 넣는다. 이 때 구한 support를 기록하기 위해 기존 객체를 새로운 itemset 객체로 만들어서 집어넣는다. (Line 141~152)     
     
그 뒤 satisfied, unsatisfied인 itemset 배열을 get_next_itemset function에 인자로 넣어주어 다음 크기 itemset 모음을 구한다. 여기서 satisfied itemset을 순회하는 두 변수를 선언, 이를 이용해 O(N^2) 속도로 새로운 itemset을 만든다.    
 이렇게 만든 itemset이 unsatisfied itemset 중 하나라도 가지고 있으면 support를 만족할 수 없으므로(Frequent Pattern의 부분집합은 전부 Frequent pattern으로 이루어지기 때문) 제외하도록 한다. 이렇게 구한 itemset은 new_itemset에 집어넣고 탐색이 종료되면 반환한다. (Line 168~215)    
    
scan function은 반환한 itemset을 인자로 받아 다시 scan function을 진행하여 support를 구한다. 이러한 재귀실행은 satisfied itemset이 2개 이상인 경우에 대해 계속 반복하며 그렇지 않은 경우 프로그램을 종료하게 된다.

### 3.confidence 구하기 및 결과 출력
scan function에서 인자로 받은 itemset들의 크기가 2 이상이면 연관관계를 만들 수 있으며, support 조건을 만족해야 confidence도 구하기로 했으므로 satisfied_itemset에 대해서 association을 구하는 함수, get_association_support을 실행한다. (Line 155)    
     
우선 인자로 받은 itemset 객체 모음에 접근, 객체 하나를 꺼내 item 중 하나를 left, 나머지를 right에 놓은 tuple형태로 만들어서 tuple_list에 집어넣는다. 
이렇게 만든 tuple_list는 반복문을 이용, left item을 가지는 Transaction을 전체 transaction에 찾아 기록(A)하며 이들 중 right item을 가진 transaction 숫자(B)를 기록해 confidence(B/A)를 구한다. 
이렇게 구한 confiednce가 목표치를 만족하면 save_association 함수를 이용해 output file에 저장한다.      
     
탐색을 마친 tuple에 대해서는 right item 하나를 꺼내 left item에 집어넣는 방식으로 새로운 tuple을 생성, 이를 다시 tuple_list에 집어 넣는다. 이 때 tuple은 내부 index를 이용해 중복된 형태의 tuple을 만들지 않게 된다. 해당 작업과 위 작업을 반복해 더 이상 tuple_list에 꺼낼 수 있는 tuple이 존재하지 않는 경우 get_association_support 함수를 종료하도록 한다.    
    
<이미지 란>

***
# Decision Tree Algorithm 구현
해당 프로젝트는 복수의 Attribute 값 및 Class 값을 가지는 element data set을 학습해, Class값이 없는 새로운 element들에 대해 Class를 구분하는 작업을 시행하는 Decision Tree Algorithm을 만드는 것을 목표로 하였다.    

프로젝트에 있어서 Input은 2개 주어졌으며 이는 Train data, 실제 계산할 element가 존재하는 Test data로 나누어 진다.
```
attribute1    attribute2 ...... attributeN Class(Test data에는 Class 항목이 존재하지 않음)

attr1valueA   attr2valueA   ... attrNvalueC  class A
attr1valueB   attr2valueA   ... attrNvalueA  class B
........
```

이에 대해 Output은 Test Data에 대해 Class 항목을 추가한 형태로 저장된다.

### 1.main 함수

### 2.Tree Making

### 3.Information Gain 구하기


***
# DBSCAN Algorithm