## Abstract Factory


## Builder


## Factory Method


## Prototype

### 동적로딩(Lazy Loading)이란?
모든 클래스가 로딩되지 않고 필요한 시점에 클래스를 로딩하여 사용한다.
- 장점
1.	일부 클래스가 변경되어도 전체 어플리케이션을 다시 컴파일 하지 않아도 된다.
2.	변경사항이 발생해도 비교적 적은 작업으로 처리가능한 유연한 어플리케이션 작성이 가능하다

- 종류
1.	로드 타임 동적로딩(load-time dynamic loading): 하나의 클래스를 로딩하는 과정에서 필요한 다른 클래스를 동적으로 로딩하는 것.
2.	런타임 동적 로딩 (run-time dynamic loading): 코드를 실행하는 순간에 필요한 클래스를 로딩하는 것이다.

### 객체의 복사
1. 단순 객체복사: 주소값을 복사한 경우, 그저 변수명만 다르고 같은 곳을 참조한다.
2.	얕은복사(shallow copy) : 객체가 가진 멤버들의 값을 따로 새로운 객체를 생성해 복사한다. 만약 객체가 참조타입의 멤버를 가지고 있다면 참조값만 복사가 된다. (주소값 복사)
3.	깊은복사(deep copy) : 전체 복사라고도 한다. 객체가 가진 모든 멤버를 재귀적으로 따로새로운 객체를 생성해 복사하는 것을 말한다. 만약 객체가 참조 타입의 멤버를 포함할 경우 참조값 복사가 아닌 참조된 객체 자체가 복사된다. (주소값과 값 모두 복사)

### 컴파일(compile)이란?
high level language → low level language로 변환해주는 것, 즉 프로그래밍 언어로 작성된 프로그램을 컴퓨터가 이해할 수 있는 기계어로 변환해주는 과정이다.

**컴파일 과정**
- java  
소스 파일(.java)를 컴파일러에 의해 기계어 파일(.class)로 만들고 java.exe 프로그램이 JVM 기계를 실행시켜 최종적으로 기계어로 바꿔준다. 컴파일한 결과를 실행시키는 것이 인스턴스화(instantiate)이다.  → 인스턴스화는 항상 런타임에 실행됨.  
new 연산자를 통해 생성된 객체는 메모리 힙(heap) 영역에 생성된다. new 연산자는 객체를 생성시키고 객체의 주소를 참조 변수에 저장한다. 이 변수를 통해 객체를 사용할 수 있다.

## Singleton

### 싱글톤 패턴을 쓰는 이유
고정된 메모리 영역을 얻어 한번의 new로 인스턴스를 사용하기 때문에 메모리 낭비를 방지한다. 또한 싱글톤으로 만들어진 클래스의 인스턴스는 전역 인스턴스이기 때문에 다른 클래스 인스턴스들이 데이터를 공유하기 쉽다.  
Ex) DBCP(DataBase Connection Pool), 쓰레드풀, 캐시, 대화상자, 사용자 설정, 레지스트리 설정, 로그 기록 객체 등
### Double checked Locking이란?
먼저 Singleton을 알아보자.
1. 기본 싱글톤  
클래스가 로딩될 때 싱글톤 객체가 생성된다. 그리고 클래스 로더에 의해 클래스가 최초 로딩될 때 객체가 생성되므로 Thread-safe 하다.  
하지만 싱글톤객체 사용유무에 관계없이 클래스가 로딩되는 시점에 싱글톤 객체가 생성되어 메모리를 잡고 있어 비효율적이다.
```java
public class EagerInitialization {
        //private static으로 선언
        private static SingleTon instance = new EagerInitialization();

        //생성자
        private SingleTon() {}

        //인스턴스 리턴
        public static SingleTon getInstance() {
        	return instance;
        }
}
```

2. 늦은 초기화(Lazy initialize)  
싱글톤 객체가 필요할 때 인스턴스를 얻을 수 있다. 사용시점까지 싱글톤 객체의 생성을 미루어 클래스의 인스턴스가 사용되기 전까지 메모리를 점유하지 않는다.  
하지만 multi-thread환경에서 인스턴스가 두번 생성될 여지가 있다.
```java
public class SingleTon{

        private static SingleTon instance;

        private SingleTon() {}

        public static SingleTon getInstance(){
            if(instance == null){
                instance = new SingleTon();
            }
            return instance;
        }
}
```

3. 스레드 안전한 늦은 초기화(Thread safe Lazy initialization)  
<u>Synchronized</u>를 이용해 Multi-thread환경에서 thread-safe하게 한다.  
하지만 프로그램에 전반적인 성능저하를 가져온다.
```java
public class SingleTon{

        private static SingleTon instance;

        private SingleTon() {}

        public static synchronized SingleTon getInstance(){
            if(instance == null){
                instance = new SingleTon();
            }
            return instance;
        }
}
```

4. Thread safe Lazy initialization + **Double checked Locking(DCL)**  
Singleton을 구현할 때 멀티스레드 환경에서, 늦은 초기화(lazy initialize)를 하면서 인스턴스를 리턴 받을 때마다 Thread동기화 때문에 불필요하게 Lock을 잡는 부하를 없앨 수 있다. 성능 저하를 보완.  
하지만 멀티코어(멀티CPU) 환경에서, 하나의 CPU를 제외한 다른 CPU가 lock이 걸리게 될 수 있다.
```java
public class SingleTon {
 
        private static SingleTon instance;
 
        private SingleTon(){}
     
        public static SingleTon getInstance(){  
            if(instance == null){
                synchronized (SingleTon.class) {
                    if(instance == null)
                        instance = new SingleTon();
                }
            }
            return instance;
	}
}
```

5. volatile 키워드 이용  
클래스 인스턴스에 volatile키워드를 사용해 멀티 쓰레드의 가시성 문제를 해결한다. 모든 객체에 대해 synchronized 키워드가 불리는 것을 막는다.
```java
public class SingleTon {
 
        private volatile static SingleTon instance;
 
        private SingleTon(){}
     
        public static SingleTon getInstance(){  
            if(instance == null){
                synchronized (SingleTon.class) {
                    if(instance == null)
                        instance = new SingleTon();
                }
            }
            return instance;
	}
}
```
* volatile : Multi Thread 환경에서 동기화를 해주는 키워드. 하나의 Thread만 read & write하고 나머지 Thread가 read하는 상황에서 가장 최신의 값을 보장한다.
* 가시성 문제 : 쓰레드가 변경한 값이 메인 메모리에 저장되지 않아 다른 쓰레드가 이 값을 볼 수 없는 상황

