
# 졸업프로젝트 : 가상현실 및 사용자 신체활동을 결합한 리듬게임제작


해당 게임 프로젝트는 필자의 한양대학교 졸업을 위해 진행된 프로젝트이며, 총 3명의 팀으로 프로젝트 기획 및 제작이 진행되었다.  
해당 프로젝트는 VR(Oculus Rift 1)으로 플레이 하는것이 가능하며, 게임 내 6가지 음악에 따라 앞에 나오는 물체를 타이밍에 맞춰서 주먹으로 처리하는 방식으로 진행된다. 또한 5개의 음악에 대해서 주변 환경 내 연출이 존재하며 해당 졸업 프로젝트에서는 이러한 연출이 사용자에게 어떠한 영향을 미치는지 파악하는 것을 목표로 한다.   

해당 프로젝트는 2022년 3월부터 개발이 진행되었으며 2023년 7월 말 개발이 완료, 8월 사용자 조사 및 보고서 작성을 통해 프로젝트가 완료되었다.   

이번 Wiki에서는 해당 프로젝트 내에서 필자가 맡아 개발한 영역에 대해 서술하고자 하며 이를 요약하면 아래와 같다.

* 게임 내 음악 및 연출, 난이도 선택 기능

* 음악에 따른 가상현실 연출 효과 제어

## 1. 게임 내 음악 및 연출, 난이도 선택 기능
### **1.플레이를 위해서 게임은 어떠한 정보를 담아야 하는가? (Unity - ScriptableObject)**

해당 게임은 6가지 음악에 대해 연출, 난이도 밑 멀티플레이 유무를 선택할 수 있으며 이에 따라 실제 게임의 내용이 변화한다. 우선 이때 제작자가 음악 항목에 대해서 고려할 요소는 아래와 같다.   

`1. 음악 제목 및 작곡가 이름`  
`2. 재킷 이미지`  
`3. 음악 음원`  
`4. 음악 난이도에 따른 패턴 및 해당 난이도 level`  
`5. 음악 연출 설정에 따른 연출감독 오브젝트 (2. 음악에 따른 가상현실 연출 효과 제어에서 설명)`  

이러한 정보를 담을 수 있는 클래스 Script를 만들 수 있지만, 이를 게임 내 객체로 저장하면 각 음악마다 게임 오브젝트를 만들어야하는 상황이 발생한다. 변경되지 않는 단순한 정보를 저장/불러오는 용도로 게임 오브젝트를 사용하기에는 부하가 된다. 그렇기에 해당 프로젝트에서는 Unity의 ScriptablObject를 사용하여 이 문제를 해결하였다. 

프로젝트에는 MusicTemplateObject라는 Script가 있으며 해당 Script는 아래와 같은 코드 내용을 통해 위에서 언급한 정보를 저장 및 관리, 사용이 가능하다.
```
10     [TabGroup("UI Component")] [SerializeField] private Sprite album_jacket;
       ...... // 데이터 변수
27     [BoxGroup("Director Object")] [SerializeField] private GameObject nothing_director;

29     public Sprite get_album_jacket()
       ...... //데이터 반환 함수
96     public GameObject get_nothing_stage()
```

또한 게임 내 패턴 데이터(MusicPatternObject Script)도 ScriptableObject형식으로 틀을 작성, 패턴 데이터 내 각 노트에 대한 데이터 배열을 넘겨주는 반환함수를 통해 실제 게임과 상호작용 하도록 하였다. 단 해당 ScriptableObject는 제작편의를 위해 아래와 같은 함수가 추가되어있다.   

`1. set_temp_position : 노트 데이터 배열의 위치 구조체 배열값을 읽어서 Vector 위치값을 할당하는 함수 (3번 개선 함수로 변경)`   
`2. apply_reference : reference TextAsset을 읽어서 노트 데이터의 시간 및 위치 구조체 값을 읽는 함수`   
`3. amke_pattern_using_reference : 위 2번 함수에서 읽은 시간/위치 구조체 값을 이용해 실제 노트 데이터를 채우는 함수`   

***

### **2. 위 정보를 게임 시스템은 어떻게 처리하는가? (AlbumSelect Script 및 GameStart Script)**

<p align="center"><img src="https://github.com/UAVisonline/Portfolio/blob/master/img/GratitudeProject/Select_Screen.PNG" width="600px" height="400px" alt="BGM Game"></img></p>

실제 게임 내에서는 사용자가 위 음악 정보들을 선택할 수 있어야 하며, 이를 위해 게임 내에서 선택 오브젝트가 필요하다. 해당 선택 오브젝트 내에는 AlbumSelect Script가 있으며, 해당 Script에는 노래에 관한 위 ScriptablObject 배열 및 현재 가리키는 노래 index 변수 및 난이도, 연출모드, 멀티선택모드 열거체 변수가 존재한다.  
  
게임이 시작하면 AlbumSelect Script에서는 위 4가지 변수 4개를 기본값으로 설정하며 function_about_clip_change()라는 함수를 이용해 음악 재생 및 Text UI에 해당 음악에 대한 정보를 반영한다. 그 뒤 앞, 뒤 버튼을 이용해 index값을 변환하고 위 함수를 다시 실행해 정보를 변경, 난이도 및 연출, 멀티플레이 버튼을 누르는 것으로 열거체 변수를 변경한다.  
  
그 뒤 플레이할 음악 및 난이도, 연출유무를 고르고 게임시작을 누르면 GameStart Script에서 AlbumSelect Script 정보를 가져와 GameManager에 집어 넣은후 Play field로 전환한다. Play field에서는 GameManager에서 방금 받아온 정보를 읽어 음악 및 노트, 연출장치를 미리 생성하며, 3가지 모두 생성이 되었을 때 음악을 실행시켜서 노트 및 연출장치를 시간에 맞춰 동작시킨다.  
  
<img src="https://github.com/UAVisonline/Portfolio/blob/master/img/GratitudeProject/AlbumSelect%20Img.PNG" width="1000px" height="600px" alt="BGM Game"></img>

## 2. 음악에 따른 가상현실 연출 효과 제어
### **1.가상현실 연출의 추상화**

***

### **2.연출 관리자를 통한 연출 제어 (DirectorObject)**