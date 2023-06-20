## getElementsById
querySelector와 거의 같은 역할. 
다만 id 나 name 을 이용해 전달할 수 있다.


## querySelector
Const 변수 = document.querySelector(“선택자”);
Css selector 자체를 전달한다.

querySelector는 선택자중 첫번째 것 만 선택된다. 
querySelectorAll 전부 선택된다.

## addEventListener
변수.addEventListener(“event”, function);

+ 변수대신 window를 사용할 수도 있다. >window에서 발생하는 이벤트를 감지
function에 ()를 쓰지 않는게 포인트
그래야 event가 실행 됐을 때 function이 실행된다.

+ removeEventListener
eventListener 자체를  onclick 등과 같은 이벤트함수로 사용할 수 있으나 비추 

## console.dir(변수) 
이 메서드를 통해 이벤트리스너를 찾을 수 있다. 
On 이 붙은 property를 찾으면 된다. 
Ex) Onclick -> click 으로 사용

++mdn으로 이벤트와 그 기능들을 찾아볼 수 있음.


js로 직접적으로 css를 변경하지 않고 css를 통해 변경하도록 하는 것이 더 좋은 방법. 
css의 변수명을 통해서 이벤트 변경 

    In js
    Const h1 = document.querySelector(“div.hello”);

    Function handleTitleClick(){
    Const clickedClass = “clicked”;
    // 변수를 이용해서 오류 줄이기. 
    변수에 저장해서 사용하는 방법이 더 안정적
    if(H1.className === clickedClass){
	h1.className = “”;}else{
	h1.className = clickedClass;
    } 
    }
    h1.addEventListener(“click”.handleTitleClick);

     In css
     H1{
    Color : blue;
     }
     .clicked{
    Color: red;
    }

===  > 값이 같은지 확인 
= > 값을 변경\


classList 

### Toggle 
- On/ off switch 개념, add() remove() 메서드를 한번에 쓸 수 있는 개념 
- 보통 event 에 classlist를 이용하여 toggle로 css style 준 클래스명을 온오프함.
- 변수명.classList.toggle(‘class명’);


Input의 유효성검사를 하기 위해서는 form 안에 들어있어야한다.

### Submit
input안의 Button or
type이 submit인 Input 클릭하면 작성한 form 이 submit됨   


### preventDefault()
브라우저의 기본동작을 막음
->브라우저는 submit을 하면 기본적으로 새로고침을 한다.

반복되는 String은 대문자변수로 저장하여 사용하기. 
->변수명으로 저장할경우 오타가나면 js에서 이유를 명시해준다. 