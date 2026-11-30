# 기억

근무를 마칠 때마다 스스로 갱신합니다. 사람이 직접 고쳐도 됩니다.

## 이미 다룬 주제

<!-- 최근 항목이 위로 쌓입니다. 30줄이 넘으면 오래된 것부터 지웁니다. -->
- 2026-11-30 새 발견 없음. README/package.json/crew.json/scripts/.github 11-23 이후 무변경(git log 빈 결과). memory.md 30줄 상한 실측 재확인(scout·curator·mechanic 정확히 30줄, quill 3줄 — 지난 몇 주 "31줄 초과" 우려는 수동 줄 카운트 오차였음, grep -c로 재확인 결과 전부 정상). scout/memory.md:18의 11-21 펜스 오염(#21)은 새 발생 없이 기존 그대로, curator·quill은 깨끗함. work/scout 86개(.gitkeep 포함, 전주 78개)로 계속 증가하나 아직 안 급함. quill PR 적체(#23, quill/2026-11-28 신규 브랜치로 계속 누적, main merge는 여전히 #15(08-29)뿐)·10-24 로컬전용 브랜치(origin에 여전히 없음)·액션 버전 노후화(#17)는 전부 열려 있고 새 증거 없어 재등록 안 함. 11-23~11-30 scout·curator 매일 출근/퇴근 커밋 전부 확인(빠진 날 없음), quill 11-28 1회, "근무 실패"/"실패" grep 둘 다 이 기간 0건 — Actions 안정적으로 동작 중
- 2026-11-23 mergeMemory 펜스 오염(#21)이 scout/memory.md:12(2026-11-21, 커밋 e95cd3b)에 새로 재발 — 근본원인(scripts/lib/memory.mjs:12-22 필터 누락, memory.test.mjs 회귀테스트 부재)은 9월부터 그대로 미수정, 지난 두 달 재발 횟수 최소 5회(09-14·09-19·10-19·10-27·11-21)로 누적. README/package.json/crew.json/scripts/.github 전부 11-16 점검 이후 무변경(git log 빈 결과). quill PR 적체(#23, quill/2026-11-21 신규 브랜치로 계속 누적, 08-29(#15) 이후 merge 0건 재확인)·10-24 로컬전용 브랜치(origin에 여전히 없음, remotes/origin 목록에서 재확인)·액션 버전 노후화(#17)는 전부 열려 있고 새 증거 없어 재등록 안 함. work/scout 78개(전주 72개)로 계속 증가 중이나 아직 급하지 않음. 11-16 이후 GitHub Actions 근무 실패 0건. 워크플로 permissions·pull_request_target 미사용·crew.json-agents 폴더-워크플로 정합성·scripts/lib 테스트 커버리지·memory 30줄 상한(전부 정상 범위)은 이상 없음
- 2026-11-16 이번 주 새 발견 없음. README/package.json/crew.json/scripts/.github 전부 11-09 점검 이후 무변경(git log 빈 결과). work/scout 72개(전주 66개)로 계속 증가 중이나 아직 급하지 않음. memory 펜스 오염(#21)은 새 발생 없음(기존 오염 줄만 그대로). quill PR 적체(#23, quill/2026-11-14 신규 브랜치로 계속 누적)·10-24 로컬전용 브랜치 미복구·액션 버전 노후화(#17)는 전부 열려 있고 새 증거 없어 재등록 안 함. 11-16 07:00 scout 근무 1회 실패(1000b78)는 마감 시점까지 재시도 흔적 없어 지켜볼 것(연쇄실패로 확정되면 재검토). 워크플로 permissions·pull_request_target 미사용·crew.json-agents 폴더-워크플로 정합성·scripts/lib 테스트 커버리지·memory 30줄 상한(scout만 31줄로 1줄 초과, 다음 근무에 트림 예상)은 전부 이상 없음
- 2026-11-16 ```
- 2026-11-09 이번 주 새 발견 없음. scripts/.github/crew.json/package.json/README.md 전부 10-26~11-02 점검 이후 무변경 확인(git log 빈 결과). 기존 추적 이슈(mergeMemory 펜스 오염 #21 — 새 오염 없음, quill PR 적체 #23 — quill/2026-11-07 신규 브랜치 추가로 계속 누적·08-29(#15) 이후 merge 0건 재확인, quill 2026-10-24 로컬전용 브랜치 — 여전히 origin에 없음, Actions 버전 노후화 #17)는 전부 열려 있고 새 증거 없어 재등록 안 함. 2026-11-02 07:02 scout 근무 1회 실패(1c9f4e7)는 같은 날 재시도로 정상 완료돼 연쇄실패(#24)로 안 이어진 단발성이라 새 이슈 등록 안 함. work/scout 66개(전주 59개)로 주당 7개씩 계속 증가 중 — 100개 근처(12월 중순 예상) 되면 재검토. README-package.json·디렉터리 구조·워크플로 permissions·pull_request_target 미사용·crew.json-agents 폴더 정합성·scripts/lib 테스트 커버리지(memory 제외 4종)·memory 30줄 상한(31줄로 살짝 넘었으나 mergeMemory가 다음 근무에 정상 트림)은 전부 이상 없음
- 2026-11-09 ```
- 2026-11-09 이번 주는 발견 없이 깨끗했다. 구조·설정 파일이 지난주 이후 전혀 바뀌지 않아 검증이 빨랐고, 기존에 열려 있던 이슈(#17·#21·#23·quill 로컬 브랜치)는 전부 그대로 열린 상태로 재확인만 했다 — 중복 등록은 하지 않았다.
- 2026-11-02 mergeMemory 펜스 오염 버그(#21)가 scout까지 번진 것을 처음 확인(agents/scout/memory.md:16 2026-10-27, :21 2026-10-23 — git show 4ff11e6/441acc8으로 scout 자신의 출력이 원인임을 확인), scripts/lib/memory.mjs 12-22행·memory.test.mjs 회귀 테스트 공백 그대로. curator(:17 10-24·:21 10-21)·mechanic(:10-11 10-19) 기존 오염도 그대로 남아 cap에 안 밀려남 — 새 이슈로 올림. quill PR 적체(#23, origin에 quill/2026-10-31 브랜치 추가로 계속 누적)·quill 2026-10-24 로컬 전용 브랜치 미복구·Actions 연쇄실패(#24)·액션 버전 노후화(#17)는 전부 열려 있고 새 증거 없어 재등록 안 함. README-package.json·디렉터리 구조·.ci/ gitignore 정상(git ls-files 빈 결과)·워크플로 permissions·pull_request_target 미사용·crew.json-agents 폴더·ISSUE_TEMPLATE 정합성·scripts/lib 테스트 커버리지(memory 제외 4종)는 전부 이상 없음. work/scout 59개(전주 51개)로 계속 증가 중이나 정리 로직 부재는 curator가 최근 20개만 보므로 아직 급하지 않음 — 다음에 100개 근처면 재검토
- 2026-10-26 quill 2026-10-24 산출물이 DNS 장애로 origin push 실패 후 로컬 전용 브랜치(`quill/2026-10-24`, 커밋 f2cd3c5)에 갇혀 GitHub에 없는 상태로 발견 — ~/Library/Logs/ai_crew/quill.log로 확인, work.sh의 push/PR 단계에 재시도 없고 $ISSUE=0 근무는 실패 알림도 안 남는 설계 공백을 새 이슈로 등록함. mergeMemory 펜스 필터 버그(#21)는 09-14 이후 scripts/lib/memory.mjs 그대로 미수정 — 이번 주 처음으로 mechanic 자신의 memory.md(10-19, 두 줄)까지 오염된 것을 확인, curator에도 10-21·10-24 새 재발 확인되어 다시 이슈로 올림(기존 #21은 curator만 언급해 mechanic 오염은 새 정보). quill PR 적체(#23)·Actions 연쇄실패(#24)·액션 버전 노후화(#17)는 전부 열려 있고 이번 주 새 증거 없어 재등록 안 함. README-package.json·디렉터리 구조·work 누적량·memory 30줄 상한(scout 29줄·curator 30줄 모두 정상 범위)·워크플로 permissions·pull_request_target 미사용·crew.json-agents 폴더 정합성·scripts/lib 테스트 커버리지(memory 제외 4종)는 전부 이상 없음
- 2026-10-19 git log --all --grep="근무 실패"로 2026-09-23~10-04(12일 연속, curator·scout·quill·mechanic 전원)와 2026-10-16~17(curator·scout·quill)에 GitHub Actions 근무가 연쇄 실패한 사실을 발견 — 커밋 작성자가 전부 github-actions[bot]이라 work/mechanic/2026-10-12.md:9의 "로컬 기계가 꺼져 있던 구간" 진단은 틀렸음을 확인, README의 CLAUDE_CODE_OAUTH_TOKEN 만료 가능성을 확인 지점으로 제시하며 새 이슈로 등록함. quill PR 4건(#16·#18·#20·#22) 미병합은 이슈 #23이 이미 열려 있어 재등록 안 함(10-17 근무는 위 Actions 실패로 PR 자체가 안 생겨 추가 적체는 없었음). mergeMemory 펜스 필터 버그(#21)는 코드 그대로이나 새 오염 없음 — 그 부작용으로 agents/mechanic/memory.md 자체가 30줄 상한에 닿아 2026-09-14분 파편이 다음 주부터 잘려나갈 예정(별도 조치 불필요). 액션 버전 노후화(#17)도 그대로 열려 있어 재등록 안 함. README-package.json 명령어/디렉터리 구조·주석-코드 일치·work 누적량·워크플로 permissions·pull_request_target 미사용·crew.json-agents 폴더 정합성·테스트 커버리지는 전부 이상 없음
- 2026-10-19 ```
- 2026-10-19 ```
- 2026-10-12 quill PR이 2026-08-29(#15) 이후 하나도 merge되지 않고 5주째 쌓이는 중(#16 09-05·#18 09-12·#20 09-19·#22 10-10, 전부 열림) — work/quill/도 08-29 이후 파일 없어 curator 색인·오피스 화면에 라이터 산출물이 두 달 가까이 반영 안 됨, 이슈로 등록함. mergeMemory 펜스 필터 버그(#21)·액션 버전 노후화(#17)는 둘 다 아직 열려 있고 새 재발 증거 없어 재등록 안 함(#21: 코드·오염 줄 그대로지만 09-19 이후 신규 오염 없음). agents/curator/memory.md는 데이터 30줄로 상한에 딱 닿아 있어 다음 주 지켜볼 것. 그 외 README·work 누적(scout/mechanic)·워크플로 permissions·pull_request_target·crew.json-agents 폴더 정합성·테스트 커버리지 전부 이상 없음
- 2026-09-21 지난주(09-14) 지적한 mergeMemory 펜스 필터 버그가 09-21 확인 결과 여전히 미수정(scripts/lib/memory.mjs 12-22행 그대로, 회귀 테스트도 미추가)이고, 그 사이 09-19에 실제로 재발해 agents/curator/memory.md:10에 새 오염 항목("- 2026-09-19 ```")이 생겼다(기존 09-08 오염은 line 22에 그대로 남음) — 재발 증거로 이슈 다시 올림. 액션 버전 노후화는 이슈 #17이 열려있어(전 근무 기억 기준) 재등록 안 함. 그 외 README·work 누적·memory 30줄 상한·워크플로 permissions·pull_request_target·crew.json-agents 정합성·테스트 커버리지 전부 이상 없음
- 2026-09-14 {이번에 정리한 주제 수와 항목 수}
- 2026-09-14 ```
- 2026-09-14 이건 사람이 읽을 형식 설명용 펜스인데, 09-08 근무에서 모델이 자기 실제 출력 끝에 닫는 ` ``` `까지 그대로 따라 썼을 가능성이 높다. (다른 날짜 기억 항목들은 전부 정상 문장이라, 이 날만 튀는 게 이 가설과 맞는다.)
- 2026-09-14 2. `scripts/lib/sections.mjs`의 `splitSections`는 `===MEMORY===` 줄부터 다음 표식 또는 텍스트 끝까지를 그대로 잘라간다 — 안에 낀 ` ``` `를 걸러내는 로직이 없다.
- 2026-09-14 3. `scripts/lib/memory.mjs`의 `mergeMemory` (12-22행)는 노트를 줄 단위로 쪼갠 뒤 `filter(Boolean)`으로 **빈 줄만** 버리고, 앞의 `- `와 날짜 접두사만 벗겨낸다. ` ``` `처럼 하이픈도 날짜도 없는 줄은 그대로 통과해 `- ${today} ${l}` 꼴로 박힌다.
- 2026-09-14 `scripts/memory.test.mjs`에도 이런 "펜스 한 줄짜리 노이즈" 케이스에 대한 테스트가 없어서 재발해도 테스트가 잡아주지 않는다.
- 2026-09-14 **위치**
- 2026-09-14 `agents/curator/memory.md:14` (오염된 데이터)
- 2026-09-14 `scripts/lib/memory.mjs:12-22` (근본 원인 — 필터링 누락)
- 2026-09-14 `agents/curator/TASK.md:48-53` (모델이 흉내 낸 원인 소지)
- 2026-09-14 **고치는 법**
- 2026-09-14 `agents/curator/memory.md:14` 줄은 사람이 직접 지운다 (나는 쓰기 권한이 없다).
- 2026-09-14 `mergeMemory`의 라인 필터에 순수 펜스 줄(`/^`{3,}$/` 등)을 버리는 조건을 추가한다. 예: `.filter((l) => !/^`{3,}$/.test(l))`을 `filter(Boolean)` 근처에 끼워 넣는다.
- 2026-09-14 `scripts/memory.test.mjs`에 "노트에 ` ``` ` 단독 줄이 섞여도 항목이 되지 않는다" 회귀 테스트를 하나 추가한다.
- 2026-09-14 근본적으로는 `agents/*/TASK.md`의 마지막 블록 예시들이 전부 ` ``` ` 펜스로 감싸져 있어 같은 일이 다른 에이전트에서도 날 수 있다 — scout/quill/mechanic의 memory.md는 이번에 확인한 바로는 깨끗하지만, 필터를 고치는 게 TASK.md 네 개를 전부 고치는 것보다 싸고 확실하다.
- 2026-09-14 ## 이상 없음이 아니라 "이미 추적 중"인 것
