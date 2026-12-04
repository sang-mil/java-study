# Part1 7장 강의 노트

> 「독하게 시작하는 Java」 Part1 7장 「변수와 주석문」(인프런 31~33강). 7.1~7.3 모두 **영상 미시청**(주제 기준 튜터 강의)이라 영상 내용을 옮긴 노트가 아니다. 영상 밖 내용은 **보충**, 구조도는 `10_설명구조.md`에 따라 SW 층 + HW 층. 길이는 curriculum에 없음.

---

## 7.1 변수 이름 — 식별자 (31)
- 강의일 2026-12-05 · **영상 미시청** · 이해도 3(튜터: 규칙 2개 정확, 예약어(`class`)와 대문자 시작 변수(`Total`) 누락)

### 핵심 개념
1. **식별자는 프로그래머가 붙이는 이름**: 변수·상수·클래스·메서드의 이름
2. **규칙(어기면 컴파일 오류)**: 글자·숫자·`_`·`$`만 사용, 숫자로 시작 불가, 예약어(`int`, `class`, `if` 등) 불가, 대소문자 구분(`age` ≠ `Age`), 공백·`-`(빼기 연산자) 불가
3. **관례(어겨도 컴파일은 되지만 읽기 어려움)**: 변수·메서드 `camelCase`(`overdueDays`), 클래스 `PascalCase`(`Student`), 상수 `UPPER_SNAKE_CASE`(`MAX_FEE`). 변수는 `$`·`_`가 아니라 글자로 시작하는 것이 관례(Oracle Java 자습서의 권고). 뜻이 드러나는 이름(4.2의 `overdue` → `overdueFeePerDay`)
4. **이름은 사람용 라벨**: 컴퓨터는 이름이 아니라 번호·주소로 칸을 찾는다. (보충: 기본 설정으로 컴파일한 `.class`에는 지역 변수 이름이 남지 않고 슬롯 번호로 다룬다. 그림은 단순화.)

```mermaid
flowchart TB
  subgraph SW["SW 층"]
    S1("int age = 20;"):::entry --> S2("식별자 age<br/>사람이 붙인 이름"):::svc
    S2 --> S3("슬롯 번호<br/>컴파일 후, 보충"):::svc
  end
  subgraph HW["HW 층"]
    H1[("RAM의 한 칸<br/>값 20 저장")]:::store
    H2("CPU<br/>20을 읽어 계산"):::svc
  end
  S3 -- "칸을 배정해 저장" --> H1
  H1 -- "읽기" --> H2

  classDef entry fill:#F4C542,stroke:#1F2937,color:#000;
  classDef svc   fill:#4F71BE,stroke:#1F2937,color:#fff;
  classDef store fill:#4FAD5B,stroke:#1F2937,color:#fff;
  linkStyle default stroke:#4472C4,stroke-width:1.5px;
```

### 확인 질문 (→ 약점 #13)
```java
int 2ndPlace = 2;     // (a)
int my-score = 80;    // (b)
int class = 3;        // (c)
int _count = 1;       // (d)
int Total = 5;        // (e)
```
- Q. ① 컴파일 오류인 줄과 이유 ② 컴파일은 되지만 관례에 어긋나는 줄과 이유
  - 학습자 답: a(숫자로 시작) ✅, b(연산자) ✅, **c 누락**(`class`는 예약어), d를 관례 위반으로 지적(`_` 시작은 컴파일 가능하고 관례상 권장 안 함 → 방어 가능), **e 누락**(변수가 대문자로 시작)

---

## 7.2 변수 종류와 Stack 그리고 GC의 원리 (32)
- 강의일 2026-12-05 · **영상 미시청** · 이해도 4(튜터: 참조 재지정 → GC 대상 흐름 정확, "회수 대상"과 "회수됨" 구분 보완)

### 핵심 개념
1. **변수 종류는 어디에 선언하느냐로 갈린다**: 지역 변수(메서드 안·매개변수)는 메서드 호출 동안만 살고, 인스턴스 변수(객체 안)는 객체와 함께 살며, 클래스 변수(`static`)는 뒤 회차에서 다룬다(보충)
2. **스택**: 메서드를 호출할 때마다 프레임이 쌓이고 끝나면 맨 위부터 사라진다. 지역 변수가 프레임 안에 있고, 기본형은 값이 직접, 참조형은 주소만 들어 있다
3. **힙**: `new`로 만든 객체가 있는 곳. 메서드가 끝나도 남고, 누군가 가리키는 동안 산다
4. **GC**: 어떤 변수도 가리키지 않는 객체를 JVM이 자동 회수. 언제 돌지는 JVM이 정한다. (보충: C/C++은 직접 해제, Part 2 6.1에서 비교)

```mermaid
flowchart TB
  subgraph SW["SW 층 (JVM 메모리)"]
    S1("main 프레임<br/>s = 주소"):::svc
    S2("foo 프레임<br/>n = 5"):::svc
    S3("Student 객체<br/>s가 가리킴"):::entry
    S4("Student 객체<br/>가리키는 변수 없음 = GC 대상"):::err
  end
  subgraph HW["HW 층"]
    H1[("RAM: 스택 영역<br/>메서드 끝나면 반납")]:::store
    H2[("RAM: 힙 영역<br/>GC가 회수")]:::store
  end
  S1 -- "주소로 가리킴" --> S3
  S1 -- "호출 때 칸 배정" --> H1
  S2 -- "호출 때 칸 배정" --> H1
  S3 -- "new 때 칸 배정" --> H2
  S4 -- "회수 전까지 남음" --> H2

  classDef entry fill:#F4C542,stroke:#1F2937,color:#000;
  classDef svc   fill:#4F71BE,stroke:#1F2937,color:#fff;
  classDef store fill:#4FAD5B,stroke:#1F2937,color:#fff;
  classDef err   fill:#D9534F,stroke:#1F2937,color:#fff;
  linkStyle default stroke:#4472C4,stroke-width:1.5px;
```
- 단순화: 스택·힙을 RAM의 두 영역으로만 표시. 정식 설명은 Part 2의 런타임 데이터 영역.

### 예제
```java
void foo() {
    int n = 5;                    // 스택에 값 5
    Student t = new Student();    // 스택에 주소, 힙에 객체
}   // foo가 끝나면 n, t는 사라지고, 객체는 가리키는 변수가 없어져 GC 대상
```

### 확인 질문 (약점 #11 연결)
```java
public static void main(String[] args) {
    Student s = new Student("kim");
    s = new Student("lee");
}
```
- Q. 두 번째 줄 뒤 스택·힙 상태, GC 대상, HW 위치 → 스택에 `s` ✅, GC 대상은 `kim` ✅, 스택·힙 모두 RAM ✅, 힙의 객체 수는 "1개"로 답함
  - 보완: 회수 전까지 힙에는 `kim`과 `lee` **2개**가 있고, `kim`은 회수 대상일 뿐이다. 스택에는 `args`도 있다

---

## 7.3 주석문 (33)
- 강의일 2026-12-05 · **영상 미시청** · 이해도 5(튜터: 중첩 불가·`.class`에 안 남음 모두 정확)

### 핵심 개념
1. **주석은 컴파일러가 무시하는 설명**: `// …` 한 줄, `/* … */` 여러 줄, `/** … */` 문서화 주석(Javadoc, 보충)
2. **`/* */`는 중첩할 수 없다**: 첫 `*/`에서 주석이 끝난다
3. **주석은 `javac` 단계에서 사라진다**: `.class`에 남지 않아 JVM도 CPU도 모른다. **HW 해당 없음**(주석은 CPU까지 가지 않음)
4. **좋은 주석은 "무엇"이 아니라 "왜"**: 코드가 말해 주는 것은 쓰지 않고, 이름으로 해결되면 이름을 고친다(7.1 연결)

### 예제
```java
// 연체료 상한은 도서관 규정 3조 기준
final int MAX_FEE = 5000;
```

### 확인 질문
```java
int a = 10;
/* int b = 20;
   /* int c = 30; */
*/
System.out.println(a);
```
- Q. ① 컴파일되는가 ② 주석이 `.class`에 남는가 → ✅ 컴파일 안 됨(`/* */` 중첩 불가, 세 번째 줄 `*/`에서 끝나고 남은 `*/`가 문법 오류), ✅ 남지 않음
