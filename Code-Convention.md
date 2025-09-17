### 폴더구조

- application(service)
- domain
    - entity
    - repository
- dto
    - request
    - response
- exception
    - errorCode(enum)
    - exception
- presentation(controller)

### 에러 코드 정의

- 커스텀 코드를 정의해서 메시지와 함께 보내주기로 했음
- 에러코드는 `도메인구분+http상태코드+에러번호(16진수)`
    - ex) `A401B`
        
        **`A: 게시글`**, 401: UNAUTHORIZED, B: 11번째 에러
        
        **`B: 인증`**
        
        **`C: 회원`**
        
        **`D: 감정`**
        
        **`E: 동물`**
        
        **`F: 게시글 공감`**
        
        **`G: 동물 프로필`**
        
        **`H: 이용약관`**
        
        **`I: 음악`**
        

```json
{
	"code": "A4041",
	"message": "해당하는 리소스가 없어요"
}
```

### 수정 및 삭제 시 응답 메세지 여부

- 204 No Content로 응답

## 우리만의 컨벤션

### 비어있는 블록 개행

💫 비어있는 블록 개행 💫

```java
void doNothingElse() {
}
```

### 클래스 첫 줄, 마지막 줄에 빈 줄 넣기

💫 클래스 첫 줄, 마지막 줄에 빈 줄 넣기 💫

```java
public class MyClass {
	// 빈 줄
	private final field;
  ...

	public void method() {
	}
	// 빈 줄
}
```

### 필드 사이의 빈 줄

💫 애너테이션 있으면 띄우고, 아니면 붙이기 💫

```java
public class MyClass {

	private final field1; 
	private final field2;

	@Column(name = "field3")
	private field3;

	@ManyToOne
	private Composite composite;
}
```

### 열거형 빈 줄

💫 무조건 한줄씩 💫

```java
public enum Enums {
	FIRST,
	SECOND
}
```

### 파라미터 변수가 너무 많을 때의 개행

- 💫 클래스 / 메서드 선언 시 줄바꿈 💫

```java
public record MyClass (
	@NotBlank
	FirstParameter firstParameter,
	SecondParameter secondParameter
) {
}
```

- 💫 인스턴스 생성 시 줄바꿈 💫

```java
MyClass myClass = new MyClass(
	firstParameter,
	secondParameter,
	thirdParameter,
	fourthParameter..
);
```

### 어노테이션 순서

- **중요하다고 생각되는 어노테이션 순으로**

```java
@Entity
@Table
@Getter
```

- 테스트 어노테이션 순서 **Test - DisplayName**

```java
@Test
@DisplayName()
public void test() {
    //given

    //when

    //then
}
```

- 주관적일 수 있기 때문에, 코드를 작성하면서 한번 신경쓴다는 느낌으로~~!

### **빌더 사용**

- 매개 변수가 **1개**인 경우 → **생성자**
- 매개 변수가 **2개** 이상 → **빌더**

---

![image.png](attachment:d76a3fc1-567b-4a5d-85a8-1177de3a5474:image.png)