# Local Edu-Ops Dashboard & Auto-Reporter

> 코멘토 교육매니저의 데이터 핸들링 & 운영 설계 역량을 실증하는 로컬 MVP 프로젝트

---

## 프로젝트 소개

수강생의 과제 제출 로그(CSV)를 분석하여 **이탈 징후를 자동 감지**하고, **1:1 맞춤형 케어 메시지**를 생성하며, **운영 리포트를 PDF로 자동 추출**하는 로컬 웹 대시보드입니다.

클라우드 비용 없이 `Python + Streamlit`만으로 로컬에서 구동됩니다.

---

## 기술 스택

| 구분 | 기술 |
|------|------|
| 언어 | Python 3.10+ |
| 데이터 처리 | Pandas |
| 대시보드 | Streamlit |
| 시각화 | Plotly |
| PDF 생성 | FPDF2 |

---

## 핵심 기능

- 📊 **이탈 예측 대시보드** — 주차별 제출률 차트 + 위험 수강생 자동 추출
- 💬 **케어 메시지 생성기** — 수강생 이력 기반 1:1 개인화 독려 문구 자동 생성
- 📄 **운영 리포트 PDF 추출** — 기수 현황 요약 보고서 1분 이내 자동 생성

---

## 로컬 실행 방법

```bash
# 1. 저장소 클론
git clone https://github.com/roboco-io/upstage-demo.git
cd upstage-demo

# 2. 가상환경 생성 및 활성화
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # macOS/Linux

# 3. 패키지 설치
pip install -r requirements.txt

# 4. 대시보드 실행
streamlit run app.py
```

브라우저에서 `http://localhost:8501` 접속

---

## 프로젝트 구조

```
upstage-demo/
├── app.py                   # Streamlit 메인 앱
├── data/
│   ├── submissions.csv      # 수강생 과제 제출 데이터 (가상)
│   └── cohort_info.csv      # 기수 메타 데이터 (가상)
├── modules/
│   ├── data_loader.py       # CSV 데이터 로딩 및 전처리
│   ├── churn_detector.py    # 이탈 위험 수강생 감지 로직
│   ├── message_generator.py # 케어 메시지 자동 생성 로직
│   └── report_exporter.py   # PDF 리포트 생성 로직
├── reports/                 # 생성된 PDF 저장 디렉토리
├── requirements.txt
├── ideation.md              # 프로젝트 아이디어 원문
├── prd.md                   # Product Requirements Document
├── task.md                  # 구현 태스크 체크리스트
└── README.md
```

---

## 문서

- [ideation.md](./ideation.md) — 프로젝트 기획 배경
- [prd.md](./prd.md) — 제품 요구사항 문서
- [task.md](./task.md) — 구현 태스크 체크리스트
