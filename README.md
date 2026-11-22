# 노영래의 개발 노선도

2023년부터 진행한 프로젝트와 공모전을 분야별 노선으로 정리한 GitHub Pages 사이트입니다.

- 주소: https://sozerong.github.io/
- 구성: `index.html` 한 파일(화면·스타일·스크립트) + `data/projects.json`(모든 내용)
- 빌드 도구 없음. 저장소에 올리면 GitHub Pages가 그대로 배포합니다.

## 로컬에서 보기

`fetch`로 JSON을 읽기 때문에 파일을 더블클릭하면 열리지 않습니다. 저장소 폴더에서 아래 명령을 실행한 뒤 http://localhost:8000 을 엽니다.

```sh
python -m http.server 8000
```

## 프로젝트 추가·수정

내용은 `data/projects.json`의 `stations` 배열만 고칩니다. `index.html`은 건드리지 않습니다.

| 필드 | 필수 | 설명 |
|---|---|---|
| `id` | O | 영문 고유 이름. `https://sozerong.github.io/#id`로 바로 열 수 있음 |
| `name` | O | 소개 카드 제목 |
| `label` | | 노선도 역 이름(짧게). 없으면 `name` 사용 |
| `line` | O | `data`, `ai`, `web`, `contest`, `act` 중 하나 |
| `year`, `m` | O | 노선도 위치. `m`은 월(1~12, 소수 가능) |
| `lab` | O | 역 이름 위치. `up`, `up2`(한 칸 더 위), `down` |
| `short` | O | 역 이름 아래 날짜 |
| `date` | O | 소개 카드 기간 |
| `desc` | O | 한두 문장 소개 |
| `proj` | | 프로젝트 수에 포함할 때 `true` |
| `contestFlag`, `contest` | | 공모전 출품작이면 `true`와 대회 이름 |
| `award` | | 수상 내역. 있으면 금색 테두리 |
| `pending` | | 결과 발표 전이면 `true` |
| `featured` | | 주요 프로젝트 순서(1~6). 이 경우 `tech` 필수 |
| `tech` | | 기술 포인트 한 줄 |
| `stack` | | 사용 기술·데이터 목록 |
| `repo` | | github.com/sozerong/ 뒤 저장소 이름 |
| `link`, `linkLabel` | | 추가 링크 |

역을 추가하면 노선도에서 이름표가 겹치지 않는지 확인합니다. 겹치면 `m`을 0.3~0.5 정도 옮기거나 `lab`을 바꿉니다. `updated`는 "지금" 선의 위치이므로 내용을 고칠 때 함께 바꿉니다.

## 문구 작성 기준

토스 테크니컬 라이팅 가이드(https://technical-writing.dev)의 문장 다듬기 원칙을 따릅니다.

- 문장의 주체를 분명하게: 팀 프로젝트는 맡은 역할을 적음 (예: "6인 팀 PM", "AI·풀스택 개발 담당")
- 일관되게 쓰기: 소개 문단은 합니다체, 카드 설명은 명사형 종결(개조식)
- 필요한 정보만 남기기: 꾸미는 말과 맥락 없는 추상 동사(구축·개선·최적화·고도화) 대신 무엇을 했는지 적음
- 가치를 먼저: 설명 첫 문장은 누구를 위한 무엇인지부터
- 긴 줄표 기호는 쓰지 않음
