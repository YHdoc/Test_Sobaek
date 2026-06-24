# 자존감 명언집 (Mindful Green)

자존감을 높여주는 명언 10가지를 보여주는 아름답고 세련된 디자인의 웹 애플리케이션입니다. Python Flask 백엔드를 기반으로 개발되었으며, Vercel을 통해 간편하게 호스팅할 수 있도록 설정되어 있습니다.

## 주요 특징
- **에메랄드/세이지 그린 그라데이션**: 편안하고 치유감을 주는 초록색 톤의 디자인.
- **글래스모피즘(Glassmorphism)**: 투명하고 세련된 명언 카드 레이아웃.
- **자동 순환 타이머**: 10초마다 자동으로 명언이 전환되며, 하단 프로그레스 바를 통해 남은 시간을 시각적으로 표현.
- **다양한 제어 기능**: 재생/일시정지(스페이스바 가능), 이전/다음 명언 탐색(방향키 가능), 명언 클립보드 복사 기능 제공.
- **반응형 디자인**: 모바일 및 태블릿, 데스크톱 환경 모두에 최적화된 화면 구성.

## 기술 스택
- **Backend**: Python 3, Flask
- **Frontend**: HTML5, CSS3 (Vanilla CSS), JavaScript (Vanilla JS)
- **Deployment**: Vercel (Serverless Functions)

## 디렉토리 구조
```text
.
├── api/
│   └── index.py          # Flask backend 애플리케이션 엔트리포인트
├── templates/
│   └── index.html        # 메인 프론트엔드 템플릿
├── requirements.txt      # Python 패키지 의존성 파일
├── vercel.json           # Vercel 배포용 설정 파일
└── README.md             # 프로젝트 안내서
```

## 로컬 실행 방법

### 1. 가상환경 설정 및 의존성 설치
```bash
python -m venv venv
# Windows 환경 가상환경 활성화
.\venv\Scripts\activate
# 의존성 패키지 설치
pip install -r requirements.txt
```

### 2. Flask 서버 실행
```bash
python api/index.py
```
실행 후 브라우저에서 `http://127.0.0.1:5000`으로 접속하면 웹앱을 확인하실 수 있습니다.

## Vercel 배포 방법

이 저장소는 Vercel Python Runtime에 완벽히 맞추어 설정되어 있습니다.

1. **Vercel CLI**가 설치되어 있다면 프로젝트 루트 폴더에서 다음 명령어를 실행합니다:
   ```bash
   vercel
   ```
2. 또는 **GitHub 저장소**에 업로드 한 뒤 Vercel 대시보드에서 해당 저장소를 연동(Import)하면 즉시 자동 배포됩니다. 별도의 추가 빌드 설정은 필요하지 않습니다.
