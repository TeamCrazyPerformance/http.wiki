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

## Mediator

## Memento

## Observer

## State

## Strategy

## Template Method

## Visitor
