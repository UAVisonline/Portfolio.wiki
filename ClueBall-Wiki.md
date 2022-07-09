# 보드게임 'Clue'와 '숫자야구'를 결합한 게임을 제작, 이를 2가지 UI로 플레이해 선호도를 조사하는 HCI 프로젝트

해당 게임은 'Clue'와 '숫자야구'를 결합한 디자인으로, 플레이어는 일정 기회만큼 추리를 진행해 용의자, 범행도구, 범행장소에 대한 정보를 얻는다. 이러한 정보를 얻는 과정은 숫자야구 식으로 진행되며, 기회가 전부 소진되거나 정보가 충분하다고 판단하면 최종추리를 진행해 정답을 맞출 수 있다. 또한 얻었던 정보를 기록할 수 있는 정보 Note가 제공되어 플레이어는 이를 이용해 이전 정보를 프로그램 내에서 기록할 수 있다. 플레이어는 여기서 2가지 UI를 이용해 게임을 플레이 가능하다.

해당 프로젝트는 2022년 4월 HCI를 수강하면서 주제를 직접 선정하는 프로젝트를 진행할 때, 'UI간 선호도'라는 주제를 선정하고 이를 조사하기 위해 진행, 완료한 게임 프로젝트이다.  

해당 위키에서는 프로젝트에 대해 아래 네 항목에 관해 설명하고자 한다.
* 두 가지 UI를 게임 시스템에서 어떻게 구현하였는가?
    
* 버튼 내 다양한 기능을 어떻게 구현하였는가?
   
* 정보 Note를 어떻게 구현했는가?
   
* 프로젝트에서 아쉬운 점은 무엇인가?

## 두 가지 UI를 게임 시스템에서 어떻게 구현하였는가?
   
### **1. UI 인터페이스를 위한 기본 작업 및 Script 상속 (InterfaceManager Script, DirectionalInterfaceManager Script, StandardInterfaceManager Script)**

Game에서는 기본형, 방향형 인터페이스가 존재하며 플레이어는 게임을 시작할 때 어떤 인터페이스를 사용할 지 선택해 플레이할 수 있다. 이러한 인터페이스는 버튼의 위치가 다를 뿐, 그 외에는 기본적으로 같은 기능을 사용한다. 따라서 두 인터페이스를 구현하는데 도움이 되는 부모 InterfaceManager Script를 작성, 이는 아래와 같은 기능을 가지고 있다.
       
* 9개의 Button UI Script 변수

* 위 Button을 전부 SetActiveFalse하는 함수 ( set_active_false() ) 

* 추리 버튼에 대해 button 상호작용을 꺼버리는 함수 ( set_interactable_false_first_button(), set_interactable_false_eighth_button() )

* Button UI에 대해 CommandObject 기능을 할당하는 함수 ( set_button_event(int index, CommandObject value, string str="") )

위 Script의 기능을 통해 기본적인 청사진을 만들었으면 각 UI interface는 위 Script를 상속받아 제작한다. 이 때 위 기능을 interface Script가 그대로 사용할 수 없는 경우, 해당 function을 오버라이딩해 맞춤 변경해주도록 한다. 

이를 통해 표준형 interface Script(StandardInterfaceManager Script)를 아래와 같이 작성하였다.

```
....
33  public void set_number_of_choice(int value) // y_pos 설정을 위한 함수 (전체 보기의 갯수를 불러온다)

39  public override void set_button_event(int index, CommandObject value, string str = "")
    {
        ........
        int tmp = current_button;
        if(index==9) // back button에 대한 경우
        {
            tmp = 9;
        }
        else // 그렇지 않은 경우
        {
            current_button++;
        }

        switch (tmp)
        {
            case 1:
                first_button.GetComponent<RectTransform>().anchoredPosition = new Vector2(0.0f, y_pos);
                first_button.set_command_object(value, str);
                break;
            case 2:
                second_button.GetComponent<RectTransform>().anchoredPosition = new Vector2(0.0f, y_pos);
                second_button.set_command_object(value, str);
                break; ....
``` 




