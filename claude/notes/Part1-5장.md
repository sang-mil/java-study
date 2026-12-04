# Part1 5장 강의 노트

> 「독하게 시작하는 Java」(널널한 개발자 TV) Part1 5장. 튜터 브리핑을 바탕으로 작성. 영상 밖 내용은 **보충**으로 표시.

---

## 5.1 JDK와 JRE (6:11) 📝
- 강의일 2026-12-04 · **튜터 브리핑(영상 미시청)** · 이해도 3(튜터: 원인·PATH 등록값은 정확, 탐색 순서에서 폴더를 "파일"로 표현해 약점 #1 재발, 포함 관계는 확인 못 함)

### 핵심 개념
1. **포함 관계 JDK ⊃ JRE ⊃ JVM**: JVM = 바이트코드 실행 엔진, JRE = JVM + 표준 라이브러리(실행에 필요한 것), JDK = JRE + 개발 도구(`javac` 등). 실행만 하려면 JRE, 만들려면 JDK. (보충: 최근 버전에서는 JRE를 따로 배포하지 않고 JDK만 설치하는 경우가 많음)
2. **`javac.exe`는 JDK 설치 폴더의 `bin` 폴더 안에 있다** (6.1의 "javac는 JDK 도구, JVM은 JRE 안"과 같은 위치)
3. **PATH에는 그 `bin` 폴더(파일이 아니라 폴더)를 등록**한다. `javac`를 치면 컴퓨터는 ① 현재 폴더 → ② PATH의 폴더들을 앞에서부터 차례로 열어 `javac.exe` 검색 → ③ 처음 발견한 것을 실행, 끝까지 없으면 "내부 또는 외부 명령이 아닙니다" 오류

```mermaid
flowchart TB
  subgraph SW["SW 층"]
    S1("터미널: javac Hello.java"):::entry --> S2("PATH: 폴더 목록<br/>JDK의 bin 폴더 등록"):::svc
    S3("JDK ⊃ JRE ⊃ JVM"):::svc
  end
  subgraph HW["HW 층"]
    H1[("SSD: jdk 설치 폴더의<br/>bin 폴더 안 javac.exe")]:::store
    H2[("RAM")]:::store
    H3("CPU"):::svc
  end
  S2 -- "폴더를 앞에서부터 열어 검색" --> H1
  H1 -- "실행 시 적재" --> H2
  H2 -- "Fetch" --> H3

  classDef entry fill:#F4C542,stroke:#1F2937,color:#000;
  classDef svc   fill:#4F71BE,stroke:#1F2937,color:#fff;
  classDef store fill:#4FAD5B,stroke:#1F2937,color:#fff;
  linkStyle default stroke:#4472C4,stroke-width:1.5px;
```

```mermaid
flowchart TB
  subgraph JDK["JDK"]
    T("개발 도구<br/>javac.exe (bin 폴더)")
    subgraph JRE["JRE"]
      V("JVM")
      L("표준 라이브러리")
    end
  end
```
- 포함 관계는 SW 구성이라 HW 층은 위쪽 그림에 그렸다.

### 확인 질문 (약점 #1)
- Q. JDK를 `C:\dev\jdk-21`에 설치했는데 `javac Hello.java`에서 "'javac'은(는) 내부 또는 외부 명령…" 오류. 원인, PATH에 추가할 값, 추가 후 찾는 순서
  - ① 원인 ✅(PATH에 `javac.exe`가 든 폴더가 없음) ② `C:\dev\jdk-21\bin` ✅(폴더) ③ "현재 자신의 파일 → PATH에 등록된 파일" ✗ → **현재 폴더 → PATH 폴더들을 앞에서부터 차례로 열어 검색**이 맞음(폴더를 파일로 표현하는 오개념 재발)
