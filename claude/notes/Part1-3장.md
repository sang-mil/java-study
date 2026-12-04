# Part1 3장 강의 노트

> 「독하게 시작하는 Java」(널널한 개발자 TV) Part1 3장. 학습자 요약·메모와 튜터 정리를 바탕으로 작성. 영상 밖 내용은 **보충**으로 표시.

---

## 3.1 고급어와 저급어 그리고 JVM ★ (25:32)
- 강의일 2026-11-23 · **영상 미시청**(주제 기준 강의) · 이해도 4(튜터)

### 핵심 개념
1. **저급어 vs 고급어**: 좋고 나쁨이 아니라 추상화 수준
   | 구분 | 예 | 특징 |
   |---|---|---|
   | 기계어 | `10110000 01100001` | CPU가 직접 실행 |
   | 어셈블리어 | `MOV AL, 61h` | 기계어와 1:1, CPU 종류에 묶임 |
   | 고급어 | `int c = a + b;` | 사람 언어에 가까움, 번역이 필요 |
2. **기계어는 CPU·OS마다 다르다**: CPU 명령어 체계(x86-64 vs ARM), 실행 파일 형식(Windows `.exe` / 리눅스 ELF / macOS Mach-O) → C/C++은 플랫폼별로 따로 컴파일
3. **Java 실행 흐름**: `.java` → javac → `.class`(바이트코드) → JVM → 그 컴퓨터의 기계어 → CPU
4. **JVM과 WORA**: JVM은 OS·CPU별로 따로 존재 → `.class`는 한 번만 만들면 됨 (비유: 바이트코드 = 국제 표준 악보, JVM = 각 나라 연주자)
5. **대가**: 중간 계층 → 시작이 느리고 메모리를 더 씀. 보완책 JIT(3.4), 대신 메모리 관리를 JVM이 해 줌(Part2 6.1)

```mermaid
flowchart TB
  J["Hello.java<br/>(고급어)"] -- "javac (컴파일, 한 번)" --> C["Hello.class<br/>(바이트코드)"]
  C --> W["Windows x86용 JVM"] --> CW["x86 기계어 → CPU"]
  C --> M["macOS ARM용 JVM"] --> CM["ARM 기계어 → CPU"]
  C --> L["Linux용 JVM"] --> CL["해당 CPU 기계어 → CPU"]
```

```mermaid
flowchart LR
  S["hello.c"] -- "Windows용 컴파일" --> E1["hello.exe<br/>(Windows · x86 기계어)"]
  S -- "Mac용으로 다시 컴파일" --> E2["hello<br/>(macOS · ARM 기계어)"]
```

### 예제: 바이트코드 들여다보기
```java
public class Add {
    public static void main(String[] args) {
        int a = 3; int b = 4; int c = a + b;
        System.out.println(c);
    }
}
```
```bat
javac Add.java
java Add
javap -c Add
```
```
iconst_3 / istore_1   // 3 → a
iconst_4 / istore_2   // 4 → b
iload_1 / iload_2     // a, b 불러오기
iadd                  // 정수 더하기 (1.4 연산)
istore_3              // 결과 → c
```
- `int c = a + b;` 한 줄 = 불러오기 → 연산 → 저장. `i` = int 전용 명령

### 확인 질문
- Q. Windows에서 만든 C `hello.exe`와 Java `Hello.class`를 Mac(ARM)에서 실행하면? → ✅ 정답
  - `hello.exe` ❌: Windows용 실행 파일 형식 + x86 기계어로 번역된 결과라 Mac에서 실행 불가
  - `Hello.class` ⭕: 바이트코드는 특정 CPU용이 아니고, Mac용 JVM이 그 기계에 맞는 기계어로 바꿔 실행
  - 보완: 다른 건 "파일명"이 아니라 **실행 파일 형식**. 그리고 Mac에 **JVM(JDK/JRE)이 설치되어 있어야** 한다는 전제 조건 (5.1 JDK와 JRE)

---

## 3.4 컴파일러와 인터프리터 ★ (9:45) 📝
- 강의일 2026-12-04 · **튜터 브리핑(영상 미시청)** · 이해도 5(튜터: 오류 종류·명령·위치·`.class` 미생성 4항목 모두 정확)

### 핵심 개념
1. **컴파일**은 실행 전에 전체를 한 번에 번역. 문법·타입 오류를 미리 잡고, 오류가 있으면 실행 파일(`.class`)이 만들어지지 않는다
2. **인터프리트**는 실행하면서 한 줄씩 번역. 오류는 그 줄에 도달해야 드러난다
3. **Java는 둘 다**: `javac`가 컴파일(소스 → 바이트코드), JVM이 바이트코드를 해석하고 자주 도는 부분은 **JIT**로 기계어로 미리 바꿈(보충). 그래서 오류가 둘로 갈린다 — 컴파일 오류(`javac` 단계) / 실행 오류(`java` 단계)
4. 오류 메시지에서 **위치는 내 코드의 파일:줄**(`Shop.java:5`). 종류(컴파일 vs 실행)·명령(javac / java)과 함께 읽는다

```mermaid
flowchart TB
  subgraph SW["SW 층"]
    S1("Shop.java"):::entry --> S2("javac<br/>컴파일, 실행 전"):::svc
    S2 --> S3[("Shop.class")]:::store
    S3 --> S4("JVM<br/>해석 + JIT, 실행 중"):::svc
    S2 -- "오류" --> S5("컴파일 오류<br/>.class 안 만듦"):::err
    S4 -- "예외" --> S6("실행 오류<br/>프로그램 중단"):::err
  end
  subgraph HW["HW 층"]
    H1[("RAM")]:::store
    H2("CPU"):::svc
  end
  S3 -- "실행 시 적재" --> H1
  H1 -- "Fetch" --> H2
  S4 -- "기계어로 번역" --> H2

  classDef entry fill:#F4C542,stroke:#1F2937,color:#000;
  classDef svc   fill:#4F71BE,stroke:#1F2937,color:#fff;
  classDef store fill:#4FAD5B,stroke:#1F2937,color:#fff;
  classDef err   fill:#D9534F,stroke:#1F2937,color:#fff;
  linkStyle default stroke:#4472C4,stroke-width:1.5px;
```

### 확인 질문 (약점 #7)
```
(가) Shop.java:5: error: incompatible types: possible lossy conversion from double to int
(나) Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3
        at Shop.main(Shop.java:12)
```
- Q. ① 컴파일/실행 오류 ② javac/java ③ 내 코드 위치 ④ (가)의 `.class` 생성 → ✅ 가: 컴파일 오류·javac·`Shop.java:5`·미생성 / 나: 실행 오류·java·`Shop.java:12`
  - 표기는 확장자까지(`Shop.java:5`). 보충: `length 3`은 칸이 3개라 유효 인덱스가 0~2
