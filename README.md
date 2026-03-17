# Hello World - Interactive Particles 🌌

최신 프론트엔드 기술(HTML5 Canvas, CSS3 애니메이션, Web Audio API)을 활용하여 제작된 **단일 파일(Single-File)** 인터랙티브 미디어 아트 웹 페이지입니다. 

단순히 텍스트를 보여주는 것을 넘어, 사용자의 상호작용(마우스, 터치)에 즉각적으로 반응하는 파티클(입자) 시스템과 사이버펑크 감성의 HUD 디자인을 갖추고 있습니다.

## ✨ 주요 기능 (Features)

* **인터랙티브 파티클 텍스트 (Interactive Particle Text)**
  * "HELLO WORLD" 글자가 수천 개의 미세한 입자(Particle) 형태로 렌더링 됩니다.
  * 마우스를 올리면(Hover) 입자들이 커서를 피해 흩어지고, 벗어나면 원래의 멋진 글자 형태로 복원됩니다.
* **마우스/터치 타격 이펙트 및 SFX**
  * 화면을 클릭(터치)하면 강렬한 밀어내기 힘이 작용하여 파티클이 극적으로 퍼져나갑니다.
  * 동시에 Web Audio API로 실시간 합성된 **사이버펑크 레이저/디지털 효과음**이 재생되어 시각과 청각을 동시에 만족시킵니다.
* **미래지향적 HUD 정보 패널 (Cyberpunk HUD Panels)**
  * 사용자의 화면 양옆에서 슬라이드 매트릭스 형태로 멋지게 등장하는 인포그래픽 패널을 제공합니다.
  * **좌측 상단**: 시스템의 현재 시간(시간:분:초)과 전체 날짜.
  * **우측 하단**: 접속 중인 IP 기반의 실시간 위치 정보 표시 (`LOCATING SECURE SIGNAL...` 로딩 연출 포함).
* **Glassmorphism & Neon Design**
  * 세련된 블러 효과(반투명)와 어두운 공간 속에서 시안(Cyan) 및 마젠타(Magenta) 컬러 기반의 네온 라이팅 효과를 결합하였습니다.

## 🚀 사용 기술 (Tech Stack)

이 프로젝트는 외부 리소스나 이미지 파일 없이 브라우저 내장 기술만을 100% 활용하여 가볍고 빠르게 동작합니다.

* **HTML5 Canvas API**: 파티클 애니메이션 픽셀 조작 및 하드웨어 가속 렌더링
* **Vanilla JavaScript (ES6+)**: 객체지향 기반 파티클 물리 엔진 및 애니메이션 루프 구현
* **CSS3**: 애니메이션, 그라데이션, `backdrop-filter` 등의 최신 스타일링
* **Web Audio API**: 효과음 합성을 위한 순수 자바스크립트 오디오 엔진
* **REST API Fetch**: ip-api.com 통신을 통한 비동기 사용자 위치 획득
* **Google Fonts**: 세련된 'Outfit', 'Inter' 폰트 사용

## 💻 실행 방법 (How to Run)

단일 파일 프로젝트이므로 설치 과정이나 서버가 전혀 필요하지 않습니다!
1. `index.html` 파일을 더블 클릭하여 웹 브라우저 (Chrome, Edge, Safari 등)에서 엽니다.
2. 마우스를 글자 위로 움직여보고, 클릭하여 효과음을 들어보세요!
3. 우측 하단의 위치 정보 갱신을 확인해보세요.

---
*Created by Antigravity (Advanced Agentic Coding AI).*
