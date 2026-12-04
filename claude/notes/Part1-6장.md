# Part1 6장 강의 노트

> 「독하게 시작하는 Java」 Part1 6장 「독하게 시작하기」(인프런 25~30강, 섹션 전체 1시간 36분). 6.1~6.6 모두 **영상 미시청**(주제 기준 튜터 강의)이라 영상 내용을 옮긴 노트가 아니다. 영상 밖 내용은 **보충**, 비유는 "비유"로 표시. 구조도는 `10_설명구조.md`에 따라 SW 층 + HW 층.

---

## 6.1 Java의 특징과 JVM (28:00)
- 강의일 2026-11-26 · **영상 미시청** · 이해도 4(튜터: 흐름 정확, JVM의 번역을 "컴파일"이라 불러 javac와 혼용)

### 핵심 개념
1. **플랫폼 독립성**: 소스를 한 번 컴파일하면 같은 `.class`가 어느 OS에서나 돈다. 컴파일 결과가 특정 CPU용 기계어가 아니라 **바이트코드**이기 때문
2. **역할 분담**: `javac`는 번역(`.java` → `.class`)만, 실행은 `java` 명령으로 JVM이 맡는다
3. **JVM은 기계마다 따로 있다**: 바이트코드는 같고, JVM이 그 기계의 기계어로 바꿔 실행. "JVM이 OS 차이를 흡수한다"
4. 그 밖의 특징: 객체지향, 자동 메모리 관리(GC), 멀티스레드 지원 (세부는 뒤 회차)
5. **보충**: JVM은 바이트코드를 해석하다가 자주 도는 부분을 JIT로 기계어로 미리 바꿈(3.4). 대가는 JVM 설치 필요, 시작 시간·메모리 추가 사용
- 비유: 바이트코드 = 국제 공용 문서, JVM = 나라마다 있는 통역사
- 용어: **컴파일은 javac의 일**, JVM은 "바이트코드를 해석·번역해 실행"으로 구분

```mermaid
flowchart TB
  subgraph SW["SW 층"]
    S1("Hello.java"):::entry --> S2("javac"):::svc
    S2 --> S3[("Hello.class<br/>바이트코드")]:::store
    S3 --> S4("JVM<br/>(OS·CPU별)"):::svc
  end
  subgraph HW["HW 층"]
    H1[("SSD")]:::store
    H2[("RAM")]:::store
    H3("CPU"):::svc
  end
  S3 -- "파일로 저장" --> H1
  H1 -- "실행 시 적재" --> H2
  H2 -- "Fetch" --> H3
  S4 -- "기계어로 번역" --> H3

  classDef entry fill:#F4C542,stroke:#1F2937,color:#000;
  classDef svc   fill:#4F71BE,stroke:#1F2937,color:#fff;
  classDef store fill:#4FAD5B,stroke:#1F2937,color:#fff;
  linkStyle default stroke:#4472C4,stroke-width:1.5px;
```

### 예제
```bat
javac Hello.java   :: Hello.class 생성 (바이트코드)
java Hello         :: JVM이 실행 (확장자 .class는 쓰지 않음)
```

### 확인 질문 (약점 #5)
- Q. Windows에서 `javac`로 만든 `Hello.class`를 Linux로 복사해 `java Hello` 했더니 실행된다. javac·바이트코드·JVM으로 이유를 설명하고, `.class`가 기계어인지 답하라. → ✅ 정답
  - javac(JDK)가 `.class`로 변환 → Linux용 JVM이 바이트코드를 기계어로 번역해 실행. 바이트코드는 CPU에서 직접 동작하지 않으므로 기계어가 아님("JVM이라는 가상 기계의 명령어"로 볼 수는 있음)

---

## 6.2 CPU 수준 자료형 소개 (13:19)
- 강의일 2026-11-26 · **영상 미시청** · 이해도 4(튜터: 비트 결과 정확, 이유가 "연산에는 문제 없다"로 간략)

### 핵심 개념
1. **CPU는 비트로만 계산**: 1칸 = 1비트, 8비트 = 1바이트. 자료형은 "몇 비트를 어떻게 해석할지"의 약속
2. **n비트로 만들 수 있는 가짓수는 2ⁿ개**: 부호 없는 정수 0 ~ 2ⁿ−1, 부호 있는 정수 −2ⁿ⁻¹ ~ 2ⁿ⁻¹−1. 음수는 **2의 보수**, 맨 앞 비트가 부호
3. **같은 비트도 해석이 다르면 값이 다름**: 8비트 `11111111` = 부호 없이 255, 부호 있게 −1
4. **범위를 넘으면 오버플로**: 에러 없이 반대쪽 끝으로 돈다 (약점 #4 int 범위, #6과 같은 원리)
- 비유: 자동차 주행거리계가 999999에서 000000으로 돌아가는 것

| 비트 | 부호 있는 범위 | Java 자료형 |
|---|---|---|
| 8 | −128 ~ 127 | `byte` |
| 16 | −32,768 ~ 32,767 | `short` |
| 32 | 약 ±21억 | `int` |
| 64 | 약 ±922경 | `long` |

```mermaid
flowchart TB
  subgraph SW["SW 층"]
    S1("byte b = 127; b + 1"):::entry --> S2("자료형 = 8비트를<br/>부호 있는 정수로 해석"):::svc
  end
  subgraph HW["HW 층"]
    H1[("RAM: 0111 1111")]:::store
    H2("CPU: 이진 덧셈"):::svc
    H3[("결과: 1000 0000")]:::store
  end
  S1 -- "값 적재" --> H1
  H1 -- "Fetch" --> H2
  H2 --> H3
  H3 -- "부호 비트 1 → -128로 해석" --> S2

  classDef entry fill:#F4C542,stroke:#1F2937,color:#000;
  classDef svc   fill:#4F71BE,stroke:#1F2937,color:#fff;
  classDef store fill:#4FAD5B,stroke:#1F2937,color:#fff;
  linkStyle default stroke:#4472C4,stroke-width:1.5px;
```
- 단순화: 8비트 CPU 기준. 실제 Java는 `byte` 연산을 `int`로 승격해 계산한다(6.6 보충).

### 확인 질문
- Q. 8비트 부호 있는 정수 `01111111`(127)에 1을 더하면? → ✅ `1000 0000` = −128
  - 이유: CPU는 범위 검사 없이 8칸 이진 덧셈만 하고, 그 결과를 부호 있게 해석한 것. Java도 `int` 오버플로에 예외를 던지지 않음

---

## 6.3 실수형과 부동소수점 오차 (14:19)
- 강의일 2026-12-01 · **영상 미시청** · 이해도 3(튜터: `double`이 `false`인 결론·BigDecimal은 맞음, 이유와 "10을 곱하기"가 틀림)

### 핵심 개념
1. **부동소수점**: 실수를 `±가수 × 2^지수` 꼴로 저장. double 64비트 = 부호 1 + 지수 11 + 가수 52, float 32비트 = 1 + 8 + 23 (IEEE 754는 보충)
2. **크기 vs 정밀도**: double 약 15~16자리, float 약 7자리. 지수가 범위를, 가수 비트 수가 유효 숫자를 정함
3. **오차가 생기는 이유**: 10진수 `0.1`은 2진수로 무한 반복 → 52비트에서 잘라 저장하면 아주 조금 어긋남 (비유: 1/3 = 0.333…)
4. **실무 규칙**: 실수끼리 `==` 비교 금지. `Math.abs(a - b) < 1e-9` 같은 오차 허용 비교, 정확성이 필요하면 `BigDecimal`(보충). 가격은 처음부터 원 단위 정수로 관리

```mermaid
flowchart TB
  subgraph SW["SW 층"]
    S1("0.1 + 0.2 (double)"):::entry --> S2("2진 부동소수점으로 근사<br/>부호1·지수11·가수52"):::svc
    S4("결과 0.30000000000000004"):::entry
  end
  subgraph HW["HW 층"]
    H1[("RAM: 64비트 저장")]:::store
    H2("CPU: 실수 연산 장치"):::svc
  end
  S2 -- "64비트로 저장" --> H1
  H1 -- "Fetch" --> H2
  H2 -- "2진 근사값끼리 더함" --> S4

  classDef entry fill:#F4C542,stroke:#1F2937,color:#000;
  classDef svc   fill:#4F71BE,stroke:#1F2937,color:#fff;
  classDef store fill:#4FAD5B,stroke:#1F2937,color:#fff;
  linkStyle default stroke:#4472C4,stroke-width:1.5px;
```
- 단순화: CPU의 실수 연산 장치(FPU)는 보충. 하드웨어 세부 구조는 생략.

### 예제
```java
System.out.println(0.1 + 0.2);        // 0.30000000000000004
System.out.println(0.1 + 0.2 == 0.3); // false
```
- `0.1f + 0.2f == 0.3f`는 `true`: float의 거친 정밀도에 반올림되어 우연히 같아짐(Python float32 모의로 확인, Java 직접 실행은 아님). 오차가 없는 게 아니라 가려진 것
- `(0.1 + 0.2) * 10`은 `3.0000000000000004` → "10을 곱해 소수를 없앤다"는 안 통함(곱셈도 부동소수점 연산)
- 보충: `new BigDecimal("0.1")`처럼 **문자열**로 만들 것. `new BigDecimal(0.1)`은 이미 어긋난 값을 그대로 가져옴

### 확인 질문 (→ 약점 #10)
- Q. `0.1f + 0.2f == 0.3f`와 `0.1 + 0.2 == 0.3` 중 `false`가 확실한 쪽과, 안전한 비교 방법
  - 결론(double 쪽) ✅, 근거 "8바이트가 더 정확해서" ✗ (둘 다 0.1을 정확히 못 담음), "10을 곱해 소수 제거" ✗, BigDecimal ✅, 오차 허용 비교 누락

---

## 6.4 Java의 자료형 (11:29)
- 강의일 2026-12-01 · **영상 미시청** · 이해도 4(튜터: #6 확인 정답, 자료형 크기·`L`·`f` 접미사는 확인 못 함)

### 핵심 개념
1. **기본 자료형 8개**
   | 구분 | 자료형 | 크기 | 비고 |
   |---|---|---|---|
   | 정수 | `byte` / `short` / `int` / `long` | 1 / 2 / 4 / 8바이트 | `long` 리터럴은 `L` |
   | 실수 | `float` / `double` | 4 / 8바이트 | `float` 리터럴은 `f`, 기본은 `double` |
   | 문자 | `char` | 2바이트 | 0 ~ 65,535 (보충: 부호 없는 16비트) |
   | 논리 | `boolean` | — | 크기는 규격에 정해져 있지 않음(보충) |
2. **기본 리터럴**: 정수는 `int`, 실수는 `double`
3. **크기는 OS·CPU와 무관하게 고정**: `int`는 항상 32비트(C와 대비, 6.1의 플랫폼 독립성과 연결)
4. **오른쪽 식은 피연산자 타입으로 먼저 계산한 뒤 저장**. 작은 타입끼리 계산해도 `int` 이상으로 승격(보충)

```mermaid
flowchart TB
  subgraph SW["SW 층"]
    S1("double avg = 7 / 2;"):::entry --> S2("int끼리 계산 → 3"):::svc
    S2 --> S3("double로 변환 → 3.0"):::svc
  end
  subgraph HW["HW 층"]
    H1("CPU: 정수 연산"):::svc
    H2[("RAM: avg 64비트")]:::store
  end
  S2 -- "정수 연산 요청" --> H1
  S3 -- "64비트 실수로 저장" --> H2

  classDef entry fill:#F4C542,stroke:#1F2937,color:#000;
  classDef svc   fill:#4F71BE,stroke:#1F2937,color:#fff;
  classDef store fill:#4FAD5B,stroke:#1F2937,color:#fff;
  linkStyle default stroke:#4472C4,stroke-width:1.5px;
```

### 예제
```java
double avg = 7 / 2;                       // 3.0
long t  = 2_000_000_000 + 1_000_000_000;  // int 오버플로 후 저장
long ok = 2_000_000_000L + 1_000_000_000; // 3000000000
double r = (double) 5 / 2;                // 2.5 (캐스팅은 피연산자에)
```

### 확인 질문 (약점 #6)
- Q. `(A) double r = 5 / 2;` `(B) double r = 5 / 2.0;` `(C) double r = (double) (5 / 2);` 의 값 → ✅ A 2.0, B 2.5, C 2.0
  - 이유: 피연산자 중 하나라도 `double`이면 계산이 `double`로 맞춰짐. A·C는 정수 계산 뒤에 변환
  - 보충: (C)처럼 괄호 전체를 캐스팅하면 늦음 → `(double) 5 / 2`

---

## 6.5 객체, 클래스, 인스턴스, 참조 — 용어정리
- 길이: curriculum에 없음(6.5+6.6 합계 약 29분, 계산값)
- 강의일 2026-12-04 · **영상 미시청** · 이해도 4(튜터: 주소 복사 원리 정확, "객체는 s1만 생성"이라 참조 변수와 객체를 혼용)

### 핵심 개념
1. **클래스 = 설계도(타입 정의), 객체 = 그 설계도로 메모리에 만든 실체**. **인스턴스**는 같은 대상을 "어떤 클래스에서 나왔는가"에 초점을 두고 부르는 말 (비유: 붕어빵 틀 / 붕어빵)
2. **`new`는 힙에 객체를 만들고 그 위치(주소)를 돌려준다**
3. **참조 변수는 객체가 아니라 주소를 담는다**: 기본형은 값 자체. `s2 = s1`은 객체 복사가 아니라 **주소 복사** → 같은 객체를 가리킴
4. 아무것도 가리키지 않으면 `null`. (보충: 어떤 변수도 가리키지 않는 객체는 GC가 치움, 7.2)

```mermaid
flowchart TB
  subgraph SW["SW 층"]
    S1("Student s1 = new Student(kim)"):::entry --> S2("Student s2 = s1"):::entry
    S3("객체는 1개<br/>s1·s2는 참조 변수"):::svc
  end
  subgraph HW["HW 층 (RAM)"]
    H1[("스택 영역: s1, s2<br/>주소만 저장")]:::store
    H2[("힙 영역: Student 객체<br/>name = kim")]:::store
  end
  S1 -- "new: 객체 생성" --> H2
  S1 -- "주소 저장" --> H1
  S2 -- "같은 주소 복사" --> H1
  H1 -- "주소로 접근" --> H2

  classDef entry fill:#F4C542,stroke:#1F2937,color:#000;
  classDef svc   fill:#4F71BE,stroke:#1F2937,color:#fff;
  classDef store fill:#4FAD5B,stroke:#1F2937,color:#fff;
  linkStyle default stroke:#4472C4,stroke-width:1.5px;
```
- 단순화: 스택·힙은 RAM 안의 영역으로만 표시. 정식 설명은 7.2.

### 확인 질문 (→ 약점 #11)
```java
Student s1 = new Student("kim");
Student s2 = s1;
s2.name = "park";
System.out.println(s1.name);
```
- Q. 객체 수와 출력 → ✅ 1개, `park`. 이유: `s2`가 `s1`의 주소를 복사해 같은 객체를 참조
- 용어 보완: `s1`은 객체가 아니라 객체를 가리키는 **참조 변수**

---

## 6.6 문자와 문자(배)열 및 인코딩
- 강의일 2026-12-04 · **영상 미시청** · 이해도 5(튜터: 출력·승격 이유·`(char)` 캐스팅 모두 정확)

### 핵심 개념
1. **컴퓨터는 글자를 모르고 번호만 안다**: 글자마다 번호를 붙인 약속이 **문자 집합**(ASCII는 영문 128개, 유니코드는 전 세계 문자)
2. **인코딩 = 번호를 바이트로 저장하는 규칙**: UTF-8은 가변 길이(영문 1바이트, 한글 3바이트). 저장·읽기 규칙이 다르면 글자가 깨짐
3. **`char`는 문자 하나(작은따옴표, 2바이트, 숫자처럼 계산), `String`은 문자열(큰따옴표, 6.5의 참조형)**
4. 문자열은 `char`의 나열이라 문자 배열과 닮음. (보충: `String`은 만든 뒤 내용을 바꿀 수 없는 불변 객체)

| 글자 | 번호 | UTF-8 바이트 |
|---|---|---|
| `'A'` | 65 (U+0041) | `41` (1바이트) |
| `'가'` | U+AC00 (44032) | `EA B0 80` (3바이트) |

```mermaid
flowchart TB
  subgraph SW["SW 층"]
    S1("글자 가"):::entry --> S2("유니코드 번호<br/>U+AC00"):::svc
    S2 --> S3("UTF-8 인코딩<br/>EA B0 80"):::svc
  end
  subgraph HW["HW 층"]
    H1[("RAM: 3바이트")]:::store
    H2[("SSD: 파일")]:::store
  end
  S3 -- "바이트로 저장" --> H1
  H1 -- "파일로 기록" --> H2
  H2 -- "같은 인코딩으로 읽어야 복원" --> S1

  classDef entry fill:#F4C542,stroke:#1F2937,color:#000;
  classDef svc   fill:#4F71BE,stroke:#1F2937,color:#fff;
  classDef store fill:#4FAD5B,stroke:#1F2937,color:#fff;
  linkStyle default stroke:#4472C4,stroke-width:1.5px;
```

### 예제
```java
char c = 'A';
System.out.println(c + 1);         // 66  (char + int → int)
System.out.println((char) (c + 1)); // B
```

### 확인 질문 (6.4 연결)
- Q. 위 두 줄의 출력과 첫 줄이 `B`가 아닌 이유 → ✅ `66`, `B`. `char`(2바이트)와 `int`(4바이트)가 만나 `int`로 승격되어 `65 + 1`
  - 보충: `byte`·`short`·`char`는 같은 크기끼리 연산해도 항상 `int` 이상으로 승격. 기본형의 큰 타입 → 작은 타입 변환은 "축소 변환"(다운캐스팅은 주로 참조형 부모 → 자식)
