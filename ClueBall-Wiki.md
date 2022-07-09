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

39  public override void set_button_event(int index, CommandObject value, string str = "") // 오버라이딩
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
위 2개의 function은 StandardInterface에서 주로 사용하는 기능으로, 39 Line은 기존 Button UI에 Command Object를 할당하는 기능을 오버라이딩해 Button UI의 위치도 설정하는 기능을 추가하였으며 이를 위해 해당 페이지에서 button UI를 몇 개 사용하는지 받는 set_number_of_choice function을 제작하였다. 

그리고 방향형 interface Script(DirectionalInterfaceManager Script)는 아래와 같이 작성하였다.
```
29  public override void set_active_false()
    {
        base.set_active_false();
        back_button.gameObject.SetActive(false); // Back Button False (Directional Interface는 따로 BackButton을 Button UI로 사용)
        Circle.SetActive(false); // Circle Obejct False
    }

    public override void set_button_event(int index, CommandObject value, string str = "")
    {
        if(index!=0) 
        {
            if(Circle.activeSelf==false)
            {
                Circle.SetActive(true);// 가시성 Object를 True 상태로 변경
            }
        }

        switch (index)
        {
            case 0:
                back_button.set_command_object(value, str, false); // BackButton 할당
                break;
            case 1:
                first_button.set_command_object(value, str, false);
                break;
            case 2:
                second_button.set_command_object(value, str, false);
                break; ...
```
Directional Interface Script는 부모 Script의 함수를 오버라이딩해 자기 자신이 필요하도록 작성했는데, set_active_false()함수는 backButtonUI와 Circle Object를 false하는 부분을 추가하였으며, set_button_event()함수는 backButtonUI가 아닌 UI를 할당할 때 가시성을 위해 Circle Object를 True하는 부분을 추가하였다. 
   
### **2. GameManager를 통한 UI interface 선택 실행(GameManager Script)**

위 UI를 게임을 시작할 때 선택할 수 있어야 하는데 우선 Player가 무슨 UI를 선택했는지 시스템은 기록해야 한다. 이는 게임 전체에 있어서 데이터를 관리하는 GameManager Script내 아래 내용을 통해 해결하였다.

```
40  private Interface_mode interface_mode;

42  [SerializeField] private GameObject mainScreenCanvas;
    [SerializeField] private GameObject standardInterfaceCanvas;
    [SerializeField] private GameObject directionInterfaceCanvas;
...
158 public void set_interface_mode(Interface_mode value)
    {
        interface_mode = value;
        mainScreenCanvas.SetActive(false); // Main화면 Off

        switch(interface_mode) // Interface mode에 따른 InterfaceCanvas 상태 설정
        {
            case Interface_mode.standard:
                standardInterfaceCanvas.SetActive(true);
                directionInterfaceCanvas.SetActive(false);
                break;
            case Interface_mode.direction:
                standardInterfaceCanvas.SetActive(false);
                directionInterfaceCanvas.SetActive(true);
                break;
        }
    }
...
```
위 내용 40 Line에서 어떤 Interface를 선택했는지 저장하며, 42~44 Line에서 해당 Interface Object 및 메인화면 Object를 연결한다. 그 뒤 Interface mode를 선택하는 버튼을 누르면 해당 버튼에서 위 set_interface_mode()을 호출한다. 해당 함수에서는 Main화면을 종료하고 interface 종류에 맞는 Canvas를 ActiveTrue하여 실제 게임에 있어서 해당 Interface를 사용할 수 있게 해준다. 

## 버튼 내 다양한 기능을 어떻게 구현하였는가?
### **1. Button과 CommandObject (CommandObject Script 및 ButtonUI Script)**
Game에는 Interface 선택 외에도 페이지 이동, 뒤로가기, 용의자/범행장소/범행도구 선택과 같은 기능을 요하고 있으며, 이 중 일부 버튼의 기능들은 Interface Canvas 내 존재하는 Button에서 사용해야 한다. 그러나 이러한 Interface의 Button을 기능마다 만드는 것은 굉장히 시간이 많이 소모되며 관리도 어렵기 때문에, 한 개의 Button에서 기능을 교체하는 작업이 필요하며 이를 위해 Button에 넣을 기능은 전부 동일한 Script 상속을 통해 만들어야 한다.
```
public interface Command // Design Pattern - Command
{
    void execute();

    //void de_execute();
}

public abstract class CommandObject : MonoBehaviour, Command
{
    abstract public void execute();

    //abstract public void de_execute();
}
```
Button에 넣어서 사용할 기능을 위 Script의 Design Pattern - Command를 이용해 제작, 클래스 CommandObject를 정의하여 Button의 기능을 CommandObject를 상속받아 execute 함수를 오버라이딩하는 것으로 구현할 수 있다. 그 중 Interface에 따라 Button의 기능을 교체하는 것은 ButtonCommandObject를 통해 구현했으며 이를 이용해 아래 기능을 구현하였다.  
   
* 뒤로가기 기능 (BackSpace_Command Script)   
* 용의자/범행도구/장소 선택 기능 (Human_Command, Place_Command, Tool_Command Script)   
* 단순 Page 이동 기능 (ActiveCommand Script) 

그리고 Interface Canvas에 존재하는 다양한 Button들은 아래 Script의 set_command_object() 함수를 통해 CommandObject를 연결할 수 있으며, click_event() 함수를 통해서는 실행조건이 맞는 경우 CommandObject의 execute 기능을 실행하는 역할을 할 수 있다.
```
    public void click_event()
    {
        //Debug.Log(this.gameObject.name);

        if (command_object!=null && GameManager.gamemanager.get_pause()==false) // 일시정지 시 입력 불가능하게 수정
        {
            GameManager.gamemanager.click_play(); // 클릭 소리 재생
            interface_manager.set_active_false(); // Canvas 내 버튼 오브젝트 비활성화
            command_object.execute(); // Command Objecct 기능 실행
        }
    }

    public void set_command_object(CommandObject value, string str, bool number_marking = true)
    {
        command_object = value; // command obejct 할당
        set_text(str, number_marking); // 버튼 text 설정 (숫자도 보이게 할 것인가?)
        this.gameObject.SetActive(true); // 버튼 Setactive True
    }
```

## 정보 Note를 어떻게 구현했는가?
### **1.정보Note 구현 및 페이지에 따른 시각화(Information_update Script 및 Information_List Script)**

