### Instanceof 키워드

* Instanceof는 클래스 타입을 확인할 때 사용한다.   
ex) Person p = new Student(); -> p instanceof Student -> true

* 부모클래스 
```
package poly.instanceof_;

public class Person_Ex{

	String name;
	int age;
	
	Person_Ex(String name, int age) {
		super();
		this.name = name;
		this.age = age;
		
	}
	Person_Ex(String name) {
		this(name, 1);
	}
	
	Person_Ex() {
		this("이름x", 1);
	}
	
	String info() {
		return "이름: " + name + " 나이: " + age;
	}
}

```

* 자식클래스 (Student, Teacher, Employee)
```
package poly.instanceof_;

public class Student_Ex extends Person_Ex {

	
	String studentId;
	
	// 이름 나이 학번을 전달 받아서 초기화 하는 생성자 this 키워드를 사용
	
	Student_Ex(String name, int age, String studentId) {
		super(name, age); // 부모 클래스가 있고 멤버변수를 받아주는 생성자가 있다
		this.studentId = studentId;
	}
	
	
	String info() {
		return "이름: " + name + " 나이: " + age + " 학번:" + studentId;
	}
}

```

* 메인클래스
```
package poly.instanceof_;

public class MainClass_Ex {

	public static void main(String[] args) {

		// 다형성을 적용한 경우
		Person_Ex hong = new Student_Ex("홍길동", 20, "123");

		Person_Ex lee = new Teacher_Ex("이승철", 40, "음악");
	
		Person_Ex son = new Employee_Ex("손흥민", 20, "축구");
	
		personInfo(hong);
		personInfo(lee);
		personInfo(son);
	}
	
	public static void personInfo(Person_Ex p) {
		
		// instanceof로 타입확인 후 캐스팅
		
		if(p instanceof Student_Ex) {
			
			System.out.println("학생 정보 입니다.");
			Student_Ex s = (Student_Ex)p;
			System.out.println(s.info());
			
		} else if(p instanceof Teacher_Ex) {
			
			System.out.println("선생님 정보 입니다.");
			Teacher_Ex t = (Teacher_Ex)p;
			System.out.println(t.info());
			
		} else if(p instanceof Employee_Ex) {
			
			System.out.println("직원 정보 입니다.");
			Employee_Ex e = (Employee_Ex)p;
			System.out.println(e.info());
			
		} else { // 부모타입은 항상 마지막에
			
			System.out.println("사람 정보 입니다.");
			System.out.println(p.info());		
		}
	}
}

```