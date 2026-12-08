# Scene Builder
연기 연습용 짧은 대본을 AI(Google Gemini)로 만들어 주는 웹앱. 참여 인원·이름·역할, 팀 나누기 방식, 장르·분위기·상황을 고르면 대본을 써 주고, 연출 피드백·다시 쓰기·PDF 저장까지 됩니다.

**상태**: 멈춘 실험 추정 — 2026-04-26~27 이틀간 개발, 마지막 커밋 2026-04-27(행동지문 양 조절 방식 수정), 커밋 4개. 이 저장소는 **공개**.

## 어디서 돌아가나
- Python Streamlit 앱. 배포 설정 파일은 폴더에 없음. 코드가 `st.secrets`도 읽도록 돼 있어 Streamlit Community Cloud 배포를 염두에 둔 것으로 추정되나 확인되지 않음.
- AI 호출: Gemini API(`gemini-2.5-flash`).

## 구조
- `app.py` — 전부 여기(약 940줄)
  - 사이드바: 인원·배우 이름·역할명, 팀 나누기(랜덤 / 앙상블 / 유닛 분할), 대본 설정
  - `build_prompt()` / `generate_script()` — 대본 생성 요청
  - `generate_director_report()` — 대본에 대한 연출 피드백
  - `generate_retake()` — 지시를 넣어 다시 쓰기
  - `generate_pdf()` — PDF 저장(윈도우 맑은 고딕 등 컴퓨터에 있는 한글 글꼴 사용)
  - 기록은 `history.json`에 저장
- `requirements.txt` — 필요한 파이썬 패키지(streamlit, python-dotenv, requests, fpdf2)

## 로컬에서 열기/실행
```
pip install -r requirements.txt
streamlit run app.py
```

## 필요한 비밀값 (이름만)
- `GEMINI_API_KEY` — `.env` 파일이나 Streamlit secrets에 넣음. 값은 로컬 `.env`에 있음. 없으면 Google AI Studio에서 새로 발급하면 됨.

## GitHub에 안 올라간 것
- `.env`(API 키), `history.json`(만든 대본 기록) — 컴퓨터에만 있음

_이 메모는 2026-12-08 코드와 문서를 읽고 정리했습니다._
