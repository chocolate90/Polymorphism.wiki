### 클래스 Casting

#### 강제 타입 변환(Type Casting)

* 강제 타입 변환은 부모 타입을 자식 타입으로 변환하는 것을 말한다.
* 부모 타입으로 한번 형변환이 된 자식 객체만 강제 타입 변환을 사용할 수 있다.
* 다항성 적용시 자식 클래스가 가지고 있는 재정의되지 않은 메서드를 사용할 수 없다는   
단점이 있다.
* 이 단점을 극복하기 위해 강제 타입 변환을 사용해서 자식 메서드를 호출한다.

* 부모클래스
```
package poly.basic02;

public class Parent {

	public void method01() {
		System.out.println("부모의 1번 메서드 실행");
	}
	
	public void method02() {
		System.out.println("부모의 2번 메서드 실행");
	}
}

```

* 자식클래스
```
package poly.basic02;

public class Child extends Parent {

	public void method02() {
		System.out.println("자식의 재정의된 2번 메서드 실행");
	}
	
	public void method3() {
		System.out.println("자식의 3번 메서드 실행");
	}
}

```

* 메인클래스
```
package poly.basic02;

public class PolyMainClass {

	public static void main(String[] args) {
		
		Parent p = new Parent();

		Child c = new Child();

		
		System.out.println("-------다형성-------");
		
		// Parent의 기능만 사용할 수 있는데, 오버라이딩된 메서드는 우선 실행
//		Parent p1 = new Child();
		Parent p1 = c;
		p1.method01();
		p1.method02();
//		p1.method3(); // 부모의 기능만 사용 가능
		
		System.out.println(c);
		System.out.println(p1);
		System.out.println(c == p1);
		
		System.out.println("-------클래스 캐스팅-------");
		
		/*
		 *  다형성 적용시 자식이 가지고 있던 본래 멤버들에는 접근할 수 없는 문제가 발생한다.
		 *  단, 재정의된 클래스는 가능
		 *  이 문제는 클래스 캐스팅으로 해결할 수 있다.
		 */
		
		Parent pp = new Child();
		Child cc = (Child)pp;
		
		cc.method01();
		cc.method02();
		cc.method3(); // 강제 타입 변환으로 오버라이딩 안된 메서드도 사용 가능
		
		/*
		 *  다형성이 일어나지 않은 객체를 대상으로 캐스팅을 실행하면 에러가 발생한다.
		 */
		
//		Parent p3 = new Parent();
//		Child c3 = (Child)p3;
	}
}

```