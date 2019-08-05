## Abstract Factory


## Builder


## Factory Method


## Prototype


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

