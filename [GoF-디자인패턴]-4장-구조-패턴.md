## Adapter
GoF 책에서 말하는 Adapter 패턴과 안드로이드에서 흔히쓰는 Adapter와는 좀 다르다는 의견이 있다. 

[Are android adapters an example of Adapter Design pattern?](https://github.com/TeamCrazyPerformance/http/issues/9#issuecomment-511183081)

## Bridge

### 구조 > Abstraction과 Implementor의 관계의 대해서
이 둘은 상속이 아니라 Abstraction이 Implementor를 참조하여 클라이언트의 요청을 받으면 동작을 위임하는 관계이다. 이 패턴의 핵심인데 이로써 두개의 추상이 각각 독립적으로 확장 가능해진다.

### 구현4 > 다중 상속의 의미?
다중상속을 통하여 구현할 수 있지만, 예를 들어 개념적 추상에 Scroll, Icon 이 존재하고 구현적 추상에 WindowImp가 존재한다고 했을 때 MacWindowImp가 셋다 상속받아서 그 모습은 비슷할 수 있겠으나, 결국 코드가 세 인터페이스에 종속되어 버린다. 

이는 Bridge 패턴을 써서 얻으려 하는 '개념과 구현이 독립적으로 확장가능한' 구조를 얻기는 어려워진다는 것을 의미한다. 즉 진정한 의미의 Bridge 구현이라고 할 수 없다.

### JDBC API
JDBC가 Bridge 패턴의 구현이라고 할 수 있겠다. 애플리케이션 레이어에서는 데이터베이스에 접근하는 Abstraction에 대해서만 알면 되고 실제 Implementor는 각 DBMS에 맞는 드라이버로 동작시키게 된다. 자세한 내용은 아래 아티클을 참고하자.

http://www.informit.com/articles/article.aspx?p=29302

> 구글링할때 'real word exapmle'을 붙이면 은근 괜찮은 검색결과를 얻을 수 있다. 꿀팁ㅋㅋ @혜선

## Composite
책의 예제보다 디렉토리나, PPT의 그룹화 기능을 생각하면 좀 더 쉽다.

### 참여자 > Component에서도 인터페이스를 구현한다고 하고 Composite 에서도 연산을 구현한다고 하는데?
자세히 읽으면 Component에서는 적절하다면 그 인터페이스를 구현한다. 라고 기술되어 있다. 예를들어 `getChild()` 같은 연산이 있을때 모든 노드에 대해서 기본적으로는 빈 컬렉션을 반환하고 Composite 에서만 이를 오버라이딩할 수 있겠다.

### Tree와 이 패턴의 차이?
Tree는 말 그대로 자료구조니까.. 이 책에서 Tree를 보여준건 개별과 집합의 관계를 사람이 눈으로 보기 쉽게 보여주기 위한것일 뿐, 구현에 쓰일 자료구조는 상황에 맞게 적절히 선택하면 된다.

## Decorator
-

## Facade

이 패턴에서 주의할 내용은 `서브시스템을 사용하기 쉽게 묶어서 쓴다`는 개념이지, 상속처럼 부모-자식간의 관계처럼 위-아래가 아니다.

### p.256 3번째 문단 > 계층화의 의미
> 서브시스템을 계층화시킬 때. 퍼사드 패턴을 사용하여 각 서브시스템의 계층에 대한 접근점을 제공합니다.

여기서 `계층화`라는 단어는 이렇게 생각할 수 있다. 아래 그림은 **p.256에 있는 구조**다.

![p.256의 구조](https://miro.medium.com/max/875/1*MArJMovC8DDm0NZNlWfmXw.png)

Facade로 추상화 한 것들을 쭉 줄세우듯이 나열하면 계층처럼 보여서 `계층화`라는 표현을 쓴게 아닌가 싶다.

### p.258 구현2 > Facade 내부를 굳이 노출을 해서 득을 보는 경우가 있을까? 실제로 어떤 예가 있을까?
내부를 노출하고 그것을 가져다 쓸 수 있게 한다면 그만큼 결합도가 높아지는데 그게 과연 좋은 것일까? (잘 모르겠음..)

### 실제 적용할 수 있는 예제 1
JavaScript에는 여러 유틸성 라이브러리들이 많다. lodash, ramda, underscore, egjs 등.. 서로가 서로를 영감받고 영향받아서 그런지 제공하는 유틸이 많이 비슷하다. 하지만 `deepClone`이나 `foreach`와 같은 경우는 각 라이브러리마다, 혹은 상황에 따라 성능차이가 아주 많이 난다.

이럴 때 아래와 같이 묶어서 추상화 시키고, 내부에서 어떤 함수를 쓸지 결정하게 하면 좋다. 여기서 나중에 egjs가 사라졌다고 가정해보자. 그러면 그 egjs를 쓰는 부분만 바꾸면 된다.

```
myfunctions {
	deepClone: loadsh.deepClone
	foreach: underscore.foreach
	findfirst: 우리가 구현한 어떤 것
	getAgent: egjs.getAgent
}
```

### 실제 적용할 수 있는 예제 2
책이나 위와 같은 사례들뿐만이 아니라, 시스템적 차원에서 쓰는 경우가 많다. Rolling, Blue/Green, Canary 등의 배포방식을 생각해보면 된다.

### 기타
Facade 패턴에서 `p.258의 구현2`를 고려했기 때문에 `p.258의 결과3`과 같은 결과가 나온듯하다. 

## Flyweight

이 패턴을 보고 [자료구조 Trie](https://www.geeksforgeeks.org/trie-insert-and-search/)가 생각났다는 의견이 있었다.

대표적인 예는 아래와 같다.
- [Java의 IntegerCache](https://github.com/TeamCrazyPerformance/http/issues/11#issuecomment-517765638)

- [Java의 String](https://github.com/TeamCrazyPerformance/http/issues/11#issuecomment-517771045): 같은 value를 가지는 String 객체들은 같은 주소를 가리킨다. 같은 value를 가지는 String 객체들 이어도 다른 주소를 가지게 할 수 있다.

## Proxy

원격지 프록시, 가상 프록시, 보호용 프록시 등 다양한 종류의 Proxy가 있으며 여러 실 예제들을 찾아 볼 수 있다. 아래는 그 예제들이다.

- [Vue.js에서 반응형이 적용되는 과정](https://github.com/genie-youn/TIL/blob/master/Vue/Vue_Reactive_Data.md#%EB%B0%98%EC%9D%91%ED%98%95%EC%9D%B4-%EC%A0%81%EC%9A%A9%EB%90%98%EB%8A%94-%EA%B3%BC%EC%A0%95)

- [JavaScript의 Proxy객체](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Proxy)

- JPA: lazy loading 할 때