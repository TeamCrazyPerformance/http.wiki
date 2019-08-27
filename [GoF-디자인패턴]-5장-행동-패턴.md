## Chain of Responsibility
이 책에서는 GUI의 도움말 기능을 예제로 동기를 설명하고 있는데, DOM에서 이벤트 버블링이 되는 과정을 생각하면 더 잘 이해된다는 의견이 있었다


#### 활용성 >어떤 것이 선행자인지 모를 때의 의미?

> 영어 원문
>
> *more than one object may handle a request, and the handler isn't known a priori. The handler should be ascertained automatically.* 

 요청을 처리 할 수있는 객체가 두 개 이상 있으며, 핸들러는 우선 순위를 알 수 없지만 자동으로 결정되야 할때. 즉, 우선 순위를 모르더라도 이 요청이 자동으로 처리되도록 하고 싶을 때를 의미하는 것 같습니다.

[참고한 곳](https://github.com/tectijuana/pddcs6b-Archived/issues/18)



#### 기타 >Vue의 Event는 왜 DOM과 다른게 구현했을까.

![img](https://user-images.githubusercontent.com/16642635/63220903-98f18e00-c1cb-11e9-837d-78bcc8aa6486.png)

[javascript에서 이벤트 버블링](https://joshua1988.github.io/web-development/javascript/event-propagation-delegation/)

특정 화면 요소에서 이벤트가 발생했을 때 해당 이벤트가 더 상위의 화면 요소들로 전달된다

[vue에서 이벤트 처리](https://vuejs.org/v2/guide/events.html#Why-Listeners-in-HTML)

vue에서 event는 dom에서의 이벤트 처리와 다르게 이벤트가 발생했을 때 부모의 부모에게 계속 전달되지 않는다. 암묵적인 이벤트 버블링의 흐름이 코드를 이해를 더 어렵게 만들기 때문이라는 이슈를 찾을 수 있다. 

> You might be concerned that this whole event listening approach violates the good old rules about “***separation of concerns*”**. Rest assured - since all Vue handler functions and expressions are strictly bound to the ViewModel that’s handling the current view, it won’t cause any maintenance difficulty. In fact, there are several benefits in using `v-on`:
>
> 1. It’s easier to locate the handler function implementations within your JS code by skimming the HTML template.
> 2. Since you don’t have to manually attach event listeners in JS, your ViewModel code can be pure logic and DOM-free. This makes it easier to test.
> 3. When a ViewModel is destroyed, all event listeners are automatically removed. You don’t need to worry about cleaning it up yourself.

이 부분은 이벤트 버블링 공부 후 좀 더 보완해보고 싶습니다

<br>

## Command

#### 활용성> 314p  Comman객체는 원래의 요청과 다른 생명주기(lifetime)가 있습니다.

콜백은 특정 상황에서 함수가 동작하도록 만들 때 사용한다. 무언가를 순서대로 실행하고 싶거나, 조건이 충족되면 실행하고 싶을 때 콜백 함수를 사용한다. ( 이 설명으로 지훈이의 이해를 도울 수 있을까 🤔)

[자바스크립트 콜백함수 (Callback function)의 이해와 사용법](https://codingapple.com/board/view.php?&bdId=column&sno=3)



#### 구조 > receiver은 커맨드 패턴에서 꼭 필요한가?

[Why do we need a “receiver” class in the Command design pattern](https://stackoverflow.com/questions/16561473/why-do-we-need-a-receiver-class-in-the-command-design-pattern)

> 답변 1) 
>
> 명령 패턴이 적용되는 문제는 객체 A(Client)가 객체 B(receiver)에서 메소드를 호출하는 맥락에서 발생하므로 수신자는 문제의 일부이지 해결책의 일부가 아니다.
>
> 명령 패턴이 제공하는 해결책이나 아이디어는 객체(Command)에서 A에서 B로 호출하는 방법을 캡슐화하는 것인데, 사실 이것은 형식 패턴 정의에 가깝다. 요청을 객체로 관리하면 일부 문제를 해결하거나 일부 기능을 구현할 수 있다.



아래 링크는 위 질문 아래에 달린 답변이고
https://stackoverflow.com/a/16576972

그 답변에 달린 댓글에서는 "[JUnit](http://junit.sourceforge.net/doc/cookstour/cookstour.htm)에 커맨드 패턴 쓰는데, 거기에는 receiver가 존재하지 않음"라고 하네요 

> The command pattern is used in JUnit, there is no receiver in this case. We always put our testing code in the concrete command class.

(by 혜선)

<br>

## Interpreter

## Iterator

 반복자라 칭해지는 본 패턴은 '**객체 지향적 프로그래밍**' 범주 안에서 정의된 개념으로, **배열 혹은 이와 유사한 자료 구조**의 내부 구조를 순회하는 '**객체**'이다.

 발표자는 젊다. 책을 읽기 전에 영상 교육물부터 시청하는 습관이 있다고 밝혔다. 따라서 목적하는 시청각자료를 살핀 뒤 책을 읽었다.

 발표자는 순회할 수 있는 것을 객체로 빼낸다는 뜻으로 이해했다. 그러나 왜, 무슨 목적을 위하여 빼는지 알지 못하며 이것이 그렇게 중요한지에 대해 이해하지 못한다.

 여기에 발표자 왼편의 참여자(이하 최)가 묻는다. 
  - '이터레이터'가 없다면 어떨까. 
  
  그리고 발표자(이하 강)는 답한다. 
  - 반복문을 중요하게 다뤄야 하는 건지 모르겠다. 

 곧바로 스터디장(이하 윤)이 언급한다. 
  - 자료구조 수업을 배열밖에 학습하지 않았기 때문에 그럴 수 있다. 트리 순회를 사용해 보았는가?

 강은 없다 대답한다. 윤은 말을 잇는다.

  - 각 개별 객체의 순회 로직을 클래스 안에 모두 기술하였다고 하자. 그러면 그 크기가 커지는 등 객체구조적으로 좋은 구조가 아니란 것은 직감하게 된다. 개발중에는 비슷한 객체가 점점 생겨남을 고려하라. 이렇게 되면 개별 객체를 사용하는 자율성, 엔티티 호환성 및 표현성 등에 대한 구조적인 문제를 해결해야만 하게 된다.

 강이 말을 붙인다. 

  - 여타 그러한 기능이 중요한 것은 이해하고 있다. 허나, 이 패턴은 언어 자체에서 기능을 제공해 주어야만 사용이 가능한 것이 아닌가 한다.

 최가 입을 열었다.
  - 네가 구현할 수 있다.

 윤이 덧붙인다.
  - 물론 언어 차원에서 기능이 제공된다면 js처럼 편하게 그 기능을 이용할 수는 있다. 하지만 무조건 언어가 제공하지 않는다고 해서 사용하지 못하는 패턴은 아니다.

 언어의 기능 내장에 대한 고찰
------------------------

 언어가 어떤 특정한 유용한 기능을 문법적으로 제공하는 것에 대해 한번 고찰해볼 수 있다.

 가령, 언어 차원에서의 스레드 기능이나, 언어 차원에서의 Generator 기능의 제공, Goroutine의 제공, Iterator의 제공, Stream의 제공, lambda의 제공 등과 같다.

 초기 언어인 C는 정말 단순한 반복, 조건분기, 평가와 같은 단순한 기능만을 제공하였다. 이 때 고급 기술이라 칭해지는 기능은 모두 운영체제에 종속적이었다.

 이는 언어가 제공하는 기능 외의 기능을 사용하고자 한다면 Kernel 함수를 호출해야 함을 의미하며 이는 미들단 코드와 기계어를 직접적으로 사용하지 않으면 안 되는 경우도 있었음을 뜻한다. 보안과 효율성 등의 많은 문제로 이러한 기능을 운영체제가 API로 제공하기 시작한다. 하지만 운영체제별로 그 API가 상이하여 각 운영체제별 코딩을 할 때 고려할 수많은 상황들이 생긴다. 이를 관리하기 위하여 사람들은 저마다의 운영체제 API Wrapper를 제작하게 된다.   
 또한 C에서는 문자열을 다루는 기능이 쉽지 않다. 이 덕분에 사람들은 저마다의 독자적인 문자열 관리 클래스를 유틸성으로 제작하여 개발효율성을 높이고자 노력하였다.   
 JS에서 비동기 서버 통신을 위한 기능은 XHR 객체를 통해 이뤄진다. 그러나 ~~나쁜 IE~~ 여러 브라우저간 지원하는 객체의 종류가 상이하며 통신하는 로직 자체가 달랐기에 이를 또 효율적으로 처리하기 위해 사람들은 개별적으로 유틸성 관리 클래스를 만들게 된다.   

 사람들은 모두 똑같은 문제상황을 처리하기 위한 저마다의 방식을 갖게 된다. 그리고 이들이 이직하면서 자신이 만든 문자열 관리 클래스와 그 회사에서 만든 문자열 관리 클래스 두 개를 보고 하나를 포기해야 함에 좌절한다. 남이 포기하면 편하지만 내것을 포기하면 새로 배워야 한다. 무수한 불만이 나오게 되고 이는 언어 표준을 관리하는 단체에 전달된다.   

 하지만 언어 표준 정의 단체는 매우 신중하며 여러 대기업들의 눈치를 봐야 하므로 대응이 빠르지 못하다. 이에 특정 집단이 먼저 움직여 이러한 기능들을 제공하기 시작하는데 이러한 예시가 Jquery, Asio, C STL 등이다.

 문서 읽기가 귀찮으니 결론만 말하면 이러한 것들의 사용이 확대되고 거대화 되면서 언어에 녹아들어가게 되는데 이것이 보통 '언어가 제공하는' 기능이 되게 된다. Js의 generator, java의 lambda 및 Thread 클래스 등.

 이건 귀찮으니 조금 있다가 다시 작성하자.

 '다형성을 지닌 반복'에 대하여. 글 작성자 왼편에 있던 학습자(이하 재)는 '구현을 신경쓰지 않고 순회를 수행할 수 있도록 하는' 개념으로 보았고 최 또한 '자료구조에 무관하게 반복을 일반화하기 위한' 개념으로 보았다. 이에 윤은 결과적으로 자료구조 자체를 모르게 함을 목적으로 하는 것이며 List와 SkipList에 대한 내용을 모르더라도 단 한가지 반복하는 인터페이스 사용법만 알면 순회가 가능하게 하는 자체가 중요하다고 언급하였다.

 서적은 객체지향 언어에 국한되므로 윤은 덧붙여 함수의 다형성을 언급하였다. 기본 구현은 일관적이나 그 구현이 수행할 함수를 인자로 어떤 것을 넣느냐에 따라서 같은 함수를 호출하더라도 인자에 따라 달라지게 된다는 개념을 설명하였다. 즉, 함수형의 장점이 다형성을 인자로 제공함으로써 가능하게 함이라 언급하며, 이터레이터도 유사하다고 언급하였다.

 윤은 이어서 다형성 지난 반복에 대하여 첨언하며, 사용자가 무엇을 쓴다 하더라도 같은 인터페이스만을 쓰게 되며 그 이터레이터는 클래스가 만들어 주는 것이라 하였다. 자료구조 변경에 대한 여파는 자료구조 내부로 국한되는 것이며 따라서 외부는 모르는 것이란 점을 강조한다.

 최가 질문한다.
  - 팩토리 메서드가 생성한다는 것이 어떤 개념인가.

 윤이 답한다.
  - 오버라이딩 된 자가 그 생성을 책임진다. 누군가는 무조건 기능의 구체적인 구현을 알기는 알아야 하며 이는 서브클래스에 있다. 그 기능을 아는 자가 구체 인스턴스를 생성하여 주는 것이므로 팩토리 메서드를 언급한 것이라 이해하면 된다. 그런데 만일 이터레이터 구현에 공통적인 부분이 있다면 응당 디폴트 메서드를 사용할 수도 있음을 명심하여라.

## Mediator

## Memento

## Observer

## State

## Strategy

## Template Method

## Visitor
