# 생태전환교육 수업 설계 스킬 · Eco-Transition Education Lesson Design Skill

초등학교 **생태전환교육 · 환경교육 · 탄소중립 수업**을 2022 개정 교육과정 틀로 설계하는 **Claude 스킬**입니다.
생태전환책임윤리연구소(since 1995)가 30년 넘게 교실에서 다듬은 공통 틀을 다른 선생님도 Claude와 함께 쓸 수 있게 한 스킬 하나로 묶었습니다.

누리집: **https://www.ecoteacher.co.kr** (모든 자료 무료)

## 무엇을 해 주나요
Claude에게 「3학년 생태소양 수업 1차시 지도안 짜 줘」, 「탄소중립 활동지 만들어 줘」처럼 부탁하면 이 규칙을 따라 만듭니다.

| 참고 파일 | 내용 |
|---|---|
| `framework.md` | 프레임워크 — 원리 셋(한스 요나스의 책임윤리 · 마자노 체계 · ESD) + 방법 셋(공포의 발견술 · 수업 모형 좌표 · 2022 개정 교육과정), 세 덕목, 다섯 가지 세트 |
| `unit-design.md` | 단원 설계 — 거꾸로 설계 일곱 걸음, 설계 도구 여섯, 점검표 |
| `lesson-plan.md` | 지도안 틀 — 도입~정리 과정표(5분 단위 40분, 핵심 발문 셋까지) |
| `worksheet.md` | 활동지 — 다듬기 네 가지, 마자노 수준별 꼴 |
| `lesson-screen.md` | 프로젝트수업 화면 규칙 — 교사가 눌러 가며 이끄는 화면 |
| `assessment.md` | 평가 — 한 줄 기준표(수행평가) · 함께 평가하기 |

## 내려받아 쓰는 법

### 1. claude.ai 에서 (가장 쉬움)
1. **[eco-transition-lesson.zip 받기](https://github.com/ecoteacher70-lang/eco-transition-skills/raw/main/dist/eco-transition-lesson.zip)** (오른쪽 **Releases**에도 있습니다). 또는 누리집 [Claude 스킬 받기](https://www.ecoteacher.co.kr/ko/claude-skill) 쪽에서 받습니다.
2. 먼저 claude.ai › 설정 › 기능(Capabilities)에서 **파일 생성 및 편집**(Code execution and file creation)을 켭니다.
3. [claude.ai/customize/skills](https://claude.ai/customize/skills)(왼쪽 아래 **사용자 지정** › **스킬**)에서 **+** › **스킬 만들기** › **스킬 올리기**를 누르고 zip을 풀지 않은 채 그대로 올립니다.
4. 새 대화에서 「3학년 생태소양 1차시 지도안 짜 줘」처럼 부탁하면 스킬이 저절로 쓰입니다.

### 2. Download ZIP
저장소 첫 화면 초록 **Code** 단추 › **Download ZIP** → `skills/eco-transition-lesson` 폴더를 씁니다.

### 3. Claude Code 플러그인
```
/plugin marketplace add ecoteacher70-lang/eco-transition-skills
/plugin install eco-transition-skills@eco-transition-skills
```

## 이용 허락
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ko) — 출처(생태전환책임윤리연구소 · 고재욱)를 밝히면 비영리로 자유롭게 쓰고, 고치고, 같은 조건으로 나눌 수 있습니다.

---

## English

A **Claude skill** for designing elementary **eco-transition, environmental and carbon-neutrality (net-zero) lessons** within Korea's 2022 revised national curriculum, built on the common framework of the Eco-Transition Responsibility Ethics Institute (since 1995).

- **Framework**: three principles (Hans Jonas's ethics of responsibility · Marzano's New Taxonomy · UNESCO ESD / OECD Learning Compass agency) + three methods (the heuristics of fear · teaching-model coordinates · the 2022 curriculum).
- **Covers**: unit design (backward design), lesson plans, worksheets, classroom lesson screens, single-point rubrics and self-assessment.
- Content is written in Korean; Claude can apply it in any language.

**Install**: download [`eco-transition-lesson.zip`](https://github.com/ecoteacher70-lang/eco-transition-skills/raw/main/dist/eco-transition-lesson.zip) (also in Releases) then on claude.ai turn on **Code execution and file creation** (Settings › Capabilities), open [claude.ai/customize/skills](https://claude.ai/customize/skills) (Customize › Skills) and choose **+** › **Create skill** › **Upload a skill** with the zip as is. Or use the Claude Code plugin commands above.

Website: https://www.ecoteacher.co.kr · License: CC BY-NC-SA 4.0
