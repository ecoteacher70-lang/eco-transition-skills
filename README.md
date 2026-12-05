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

### 1. claude.ai 플러그인으로 (가장 쉬움)
1. claude.ai 왼쪽 **플러그인** › 오른쪽 위 **추가 ⌄** › **마켓플레이스 추가** › **저장소에서 추가**를 누릅니다.
2. 이 저장소 주소 `https://github.com/ecoteacher70-lang/eco-transition-skills` 를 넣습니다.
3. **내 마켓플레이스에서**에 보이는 **eco-transition-skills**를 눌러 설치합니다.
4. 새 대화에서 「3학년 생태소양 1차시 지도안 짜 줘」처럼 부탁하면 스킬이 저절로 쓰입니다.

저장소로 설치하면 새 판이 나올 때 다시 받지 않아도 됩니다.

### 2. zip 파일로
1. **[eco-transition-skills-plugin.zip 받기](https://github.com/ecoteacher70-lang/eco-transition-skills/raw/main/dist/eco-transition-skills-plugin.zip)** (오른쪽 **Releases**에도 있습니다)
2. claude.ai **플러그인** › **추가 ⌄** › **플러그인 업로드**에 zip을 풀지 않은 채 올립니다.

화면 판에 따라 **사용자 지정 › 스킬**(claude.ai/customize/skills)에 「스킬 올리기」가 있으면, 스킬만 든 [eco-transition-lesson.zip](https://github.com/ecoteacher70-lang/eco-transition-skills/raw/main/dist/eco-transition-lesson.zip)을 거기에 올려도 됩니다. 이 길은 화면 판에 따라 없을 수 있습니다. 누리집 [Claude 스킬 받기](https://www.ecoteacher.co.kr/ko/claude-skill) 쪽에서도 받을 수 있습니다.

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

**Install**
1. On claude.ai open **Plugins** › **Add ⌄** › **Add marketplace** › **Add from repository**, enter `https://github.com/ecoteacher70-lang/eco-transition-skills`, then install **eco-transition-skills** from your marketplaces.
2. Or download [`eco-transition-skills-plugin.zip`](https://github.com/ecoteacher70-lang/eco-transition-skills/raw/main/dist/eco-transition-skills-plugin.zip) (also in Releases) and use **Plugins** › **Add ⌄** › **Upload plugin**. If your Claude shows an upload button under Customize › Skills, you can upload the skill-only [`eco-transition-lesson.zip`](https://github.com/ecoteacher70-lang/eco-transition-skills/raw/main/dist/eco-transition-lesson.zip) there instead; that screen may not exist in every version.
3. In Claude Code, use the plugin commands above.

Website: https://www.ecoteacher.co.kr · License: CC BY-NC-SA 4.0
