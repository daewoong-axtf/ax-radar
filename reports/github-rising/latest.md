# 12월 둘째 주 GitHub 별 급상승 AI·개발 도구 BEST 10

TOP 시리즈 · 2026-12-14

> 집계 기간: 2026-12-07 11:19 ~ 2026-12-14 18:24 (KST). GitHub Trending과 검색으로 후보를 모으고, 지난 7일 동안 늘어난 별 수를 직접 세서 매긴 별 급상승 순위예요. GitHub 공식 Trending 순서와는 다를 수 있어요.
> 첫 주라 7일 전 기록이 없고 별 기록도 읽지 못해서, 이번 주에 새로 생긴 저장소만 집계했어요. 다음 주부터는 매일 기록과 비교해서 전체 후보를 집계해요.

| 순위 | 저장소 | 별 증가 | 지난주 대비 | 라이선스 | 한 줄 | 단, 확인할 것 |
|---|---|---|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | +20,874 | 지난주 1위 = | MIT | 코딩 에이전트 여러 개를 한 IDE에서 동시에 돌리고 Slack·휴대폰에서 지시하는 앱 | Claude Code나 Codex는 직접 준비해야 해요 |
| 2 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | +13,044 | 지난주 8위 ▲6 | AGPL-3.0 | DeepSeek Harness를 휴대폰에서 돌리고 내 컴퓨터도 원격 조종하는 앱 | Android만 배포돼요. iOS는 직접 빌드해야 하고 라이선스는 AGPL-3.0이에요 (README) |
| 3 | [Niko1221/Strata](https://github.com/Niko1221/Strata) | +8,913 | 지난주 10위 ▲7 | MIT | 큰 오픈 모델을 내 PC(Windows·Linux·Mac)에서 돌리는 로컬 추론 앱 | 모델 팩이 10~28GB이고 6GB 이상 그래픽카드나 16GB Mac이 필요해요. 설치는 원격 스크립트 실행 방식이에요 (README) |
| 4 | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | +8,580 | 새로 진입 | Apache-2.0 | GPU·RAM·SSD에 모델을 나눠 일반 PC·Mac에서 돌리는 추론 엔진 | 데스크톱 0.3.21·0.3.22는 앱 안 업데이트가 실패해서 설치 파일을 다시 받아야 해요 (README) |
| 5 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | +8,577 | 지난주 6위 ▲1 | MIT | Claude Code·Codex 등 내 컴퓨터의 코딩 에이전트를 한 화면과 휴대폰에서 조종하는 앱 | 에이전트가 먼저 내 컴퓨터에 설치·로그인돼 있어야 해요 (README) |
| 6 | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | +7,911 | 새로 진입 | MIT | bash 도구 하나와 짧은 프롬프트로 결정을 모델에 맡기는 에이전트 하네스 | 알파 단계이고 샌드박스가 없어 명령이 내 권한으로 바로 실행돼요. 약한 모델에선 기존 하네스가 더 나아요 (README) |
| 7 | [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | +7,551 | 새로 진입 | MIT | 대화 기록을 넘어 경험에서 배우는 에이전트 메모리 시스템 | 서버(Docker 또는 pip)를 따로 띄우고 LLM API 키를 넣어야 해요. 유료 클라우드판은 별도예요 (README) |
| 8 | [morluto/rea](https://github.com/morluto/rea) | +7,342 | 지난주 3위 ▼5 | MIT | 바이너리·앱 동작까지 에이전트로 역공학하는 MCP 도구 | 분석할 권한이 있는 앱·바이너리에만 쓰세요 |
| 9 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | +7,329 | 지난주 4위 ▼5 | AGPL-3.0 | 여러 에이전트가 실제 도구로 침투 테스트를 하고 증거를 남기는 자체 호스팅 플랫폼 | 허가받은 대상에만 쓰세요. 원본(Autumn-27/ARTEX)을 가져온 저장소이고 AGPL-3.0이에요 (README) |
| 10 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | +6,669 | 새로 진입 | MIT | 에이전트가 꼭 필요한 코드만 짧게 쓰게 하는 코딩 스킬 | 코드·토큰 절감 수치는 저자 자체 벤치마크예요 (README) |

## 💡 핵심 인사이트

- **신규 진입 4곳.** magnitude(4위, +8,580)·FreeHand(6위, +7,911)·hindsight(7위, +7,551)·ponytail(10위, +6,669)가 처음 Top 10에 들었어요.
- **orca 2주 연속 1위.** stablyai/orca가 +20,874로 2위 dsh-Go(+13,044)의 1.6배예요. 1·2·5위가 모두 코딩 에이전트를 원격·휴대폰으로 조종하는 앱이에요.
- **큰 모델을 내 PC에서.** Strata가 지난주 10위에서 3위(▲7, +8,913)로 오르고, 같은 계열인 magnitude가 바로 아래 4위(+8,580)로 새로 들어왔어요.
- **하네스는 덜어내는 쪽으로.** Microsoft FreeHand는 bash 도구 하나·약 200단어 프롬프트만 쓰고, ponytail은 코드량 -53%를 내세워요. 둘 다 이번 주 새로 진입했어요.
- **하락과 이탈.** rea·ARTEX가 각각 ▼5로 8·9위, 지난주 5위 mattpocock/skills는 +5,382로 예비 13위로 밀렸고 2위였던 forma는 순위에서 빠졌어요.

## 바로 써 보기 (설치 한 줄)

**1위 stablyai/orca**

```bash
brew install --cask stablyai/orca/orca
```

**2위 ccch1mneyyy/dsh-Go**

```bash
git clone https://github.com/ccch1mneyyy/dsh-go.git
```

**3위 Niko1221/Strata**

```bash
curl -fsSL https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

**4위 magnitudedev/magnitude**

```bash
curl -fsSL https://magnitude.dev/install.sh | sh
```

**5위 pingdotgg/t3code**

```bash
curl -fsSL https://t3.codes/install.sh | sh
```


## 빠진 곳

- [wrong-nebula/forma](https://github.com/wrong-nebula/forma) · 지난주 2위
- [mattpocock/skills](https://github.com/mattpocock/skills) · 지난주 5위 (이번 주 +5,382)
- [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) · 지난주 7위 (이번 주 +2,309)
- [janestreet/agent_skills](https://github.com/janestreet/agent_skills) · 지난주 9위 (이번 주 +1,495)

## 출처

- GitHub REST API: 검색(`/search/repositories`), 저장소 정보(`/repos`), 별 기록(`/repos/{owner}/{repo}/stargazers`)
- 후보 1889개 중 별 증가 순. 필터: 포크 5개 이상, AI 관련 키워드
