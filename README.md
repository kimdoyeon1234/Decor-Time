<p align="center">
  <img src="DecoTime_banner.png" alt="DecoTime — Make every day your own" width="100%"/>
</p>

<div align="center">

**내가 그린 스티커로 하루를 채우는 캘린더 & 다이어리**

![Java](https://img.shields.io/badge/Java-E8DBF5?style=flat-square&logo=openjdk&logoColor=563778)
![Swing](https://img.shields.io/badge/Swing-9470BA?style=flat-square&logoColor=white)
![Java2D](https://img.shields.io/badge/Java2D-E8DBF5?style=flat-square&logoColor=563778)
![Serialization](https://img.shields.io/badge/Local%20Serialization-9470BA?style=flat-square)
![Solo Project](https://img.shields.io/badge/Project-Solo-F3E4F5?style=flat-square&labelColor=664B84&color=EADDF8)

[프로젝트 소개](#-프로젝트-소개) · [실행 화면](#-실행-화면) · [주요 기능](#-주요-기능) · [기술 구현](#-기술-구현) · [회고](#-회고)

</div>

---

## 🌷 프로젝트 소개

일기를 쓸 때 제공되는 이모티콘만으로는 그날의 감정이나 분위기를 자유롭게 표현하기 어렵다는 불편함에서 출발했다. 일정 관리와 글쓰기뿐 아니라, **사용자가 직접 스티커를 그리고 기록에 활용할 수 있는 공간**을 만들고자 Java Swing 기반 데스크톱 애플리케이션을 개발했다.

| 항목 | 내용 |
| :--- | :--- |
| 개발 형태 | 1인 개인 프로젝트 · 자바 프로그래밍 응용 수업 |
| 개발 기간 | 약 1개월 |
| 담당 역할 | 서비스 기획, UI 설계, 전체 기능 구현 및 데이터 저장 |
| 개발 환경 | Java, Swing, AWT / Java2D |
| 데이터 저장 | Java 객체 직렬화(`.ser`), PNG 이미지 파일 |

## 🖼️ 실행 화면

<p align="center">
  <img src="deco-screenshots.png" alt="기존 DecoTime 실행 화면: 로그인, 캘린더, 일기 편집, 스티커 목록" width="100%"/>
</p>

> 기존 포트폴리오의 실제 실행 이미지에서 기능별 핵심 영역을 발췌했다. 상단 배너는 프로젝트의 디자인 콘셉트를 표현한 일러스트다.

## ✨ 주요 기능

| 기능 | 구현 내용 |
| :--- | :--- |
| **계정 관리** | 로컬 회원가입 및 로그인, 사용자별 데이터 관리, 프로필 설정 |
| **캘린더** | 월별 날짜 표시, 날짜 선택, 날짜별 색상 설정 및 일정 등록·관리 |
| **다이어리** | 일기 목록과 페이지 이동, 글 작성 및 편집, 텍스트 색상·정렬, 이미지·스티커 삽입 |
| **스티커 제작** | 직접 그릴 수 있는 캔버스, 펜·도형·지우개, 색상과 펜 두께 선택, PNG 이미지 저장 |
| **스티커 보관함** | 저장한 스티커 목록 열람 및 일기 편집기에 삽입 |
| **로컬 저장** | 사용자별 일정, 일기, 날짜 색상, 스티커 정보 저장 및 복원 |

## 🛠️ 기술 구현

### 1. 커스텀 스티커 제작 및 일기 삽입

정해진 이미지 선택 기능을 넘어, 사용자가 직접 그림을 그려 저장하고 다시 활용할 수 있도록 구현했다.

```text
드로잉 캔버스
  └─ MouseListener / MouseMotionListener
       └─ Graphics2D + BufferedImage
            └─ PNG 파일 저장
                 └─ 스티커 보관함 → 일기 편집기
```

- 마우스 이벤트를 활용해 자유 그리기와 도형 그리기를 처리했다.
- `Graphics2D`와 `BufferedImage`를 활용해 그림을 이미지로 저장했다.
- 저장한 스티커를 `JTextPane` 기반 일기 편집기에 삽입할 수 있도록 연결했다.

### 2. 사용자별 로컬 데이터 저장

프로그램을 종료해도 일정과 일기, 스티커 정보를 유지할 수 있도록 Java 객체 직렬화를 이용했다.

- `HashMap`과 `ArrayList`를 활용해 일정과 일기 데이터를 관리한다.
- `ObjectOutputStream`과 `ObjectInputStream`으로 데이터를 저장·복원한다.
- 사용자별 `user_<id>.ser` 파일을 구분하여 해당 계정의 기록을 불러온다.
- 이미지 자체는 PNG 파일로 저장하고 스티커 경로와 제목을 기록한다.

### 3. Swing 기반 인터랙션 설계

`JFrame`, `JPanel`, `JTextPane` 등 Swing 컴포넌트를 사용해 로그인, 캘린더, 일기, 스티커 제작 화면을 구성했다. 기존 컴포넌트의 스타일을 조정하고 이벤트 처리를 연결하며 화면 전환과 사용자 입력을 구현했다.

## 📂 소스 코드

| 파일 | 역할 |
| :--- | :--- |
| [Decor Time.java](./Decor%20Time.java) | UI, 이벤트 처리, 계정·일정·일기·스티커 기능 및 데이터 저장 로직 |
| [SerializationExample.java](./SerializationExample.java) | Object Stream 기반 직렬화 저장·복원 예제 |
| [image1.png](./image1.png) | 기본 이미지 리소스 |

> 이 저장소는 수업 당시 구현 코드의 아카이브다. 현재 소스는 JDK 기반 Swing/AWT 환경을 사용하며, 초기 데이터 파일 없이 실행하는 흐름 및 이미지 리소스 경로는 추가 정비가 필요하다. 별도 설치 파일이나 운영 서버는 제공하지 않는다.

## 💭 회고

### 불편함을 기능으로 바꾸는 경험

평소 느낀 작은 불편함을 직접 해결하는 과정에서, 단순히 주어진 요구사항을 구현하는 것과 사용자 관점에서 필요한 기능을 정의하는 것이 다르다는 점을 경험했다. 특히 그림판에서 만든 스티커를 일기에 다시 활용하게 하는 과정은 개별 기능을 하나의 사용자 흐름으로 연결하는 경험이었다.

### 데이터 저장의 한계와 다음 목표

로컬 파일에 데이터를 저장하는 방식은 소규모 프로젝트에서 간단하게 기록을 유지할 수 있었지만, 여러 기기 간 동기화나 복잡한 데이터 검색·수정에는 한계가 있다. 이 경험을 계기로 데이터베이스와 서버를 활용한 체계적인 데이터 관리의 필요성을 느꼈다.

향후 개선한다면 UI와 데이터 로직의 분리, 데이터베이스 도입, 계정 인증 방식 및 초기 실행 흐름 개선을 우선적으로 진행하고 싶다.

---

<div align="center">

**DecoTime** · Designed & developed by [김도연](https://github.com/kimdoyeon1234)

</div>
