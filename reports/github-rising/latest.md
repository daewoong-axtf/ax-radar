# 12월 둘째 주 GitHub 별 급상승 AI·개발 도구 BEST 10

TOP 시리즈 · 2026-12-14

> 집계 기간: 2026-12-07 11:19 ~ 2026-12-14 18:24 (KST). GitHub Trending과 검색으로 후보를 모으고, 지난 7일 동안 늘어난 별 수를 직접 세서 매긴 별 급상승 순위예요. GitHub 공식 Trending 순서와는 다를 수 있어요.
> 첫 주라 7일 전 기록이 없고 별 기록도 읽지 못해서, 이번 주에 새로 생긴 저장소만 집계했어요. 다음 주부터는 매일 기록과 비교해서 전체 후보를 집계해요.

| 순위 | 저장소 | 별 증가 | 지난주 대비 | 라이선스 | 한 줄 | 단, 확인할 것 |
|---|---|---|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | +20,874 | 지난주 1위 = | MIT | 코딩 에이전트 여러 개를 한 IDE에서 동시에 돌리고 Slack·휴대폰에서 지시하는 앱 | Claude Code나 Codex는 직접 준비해야 해요 |
| 2 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | +13,044 | 지난주 8위 ▲6 | AGPL-3.0 | DeepSeek Harness를 휴대폰에서 돌리고 내 컴퓨터도 원격 조종하는 앱 | Android만 배포돼요. iOS는 직접 빌드해야 하고 라이선스는 AGPL-3.0이에요 (README) |
| 3 | [Niko1221/Strata](https://github.com/Niko1221/Strata) | +8,913 | 지난주 10위 ▲7 | MIT | 큰 오픈 모델을 내 PC(Windows·Linux·Mac)에서 돌리는 로컬 추론 앱 | 모델 팩이 10~28GB이고 6GB 이상 그래픽카드나 16GB Mac이 필요해요. 설치는 원격 스크립트 실행 방식이에요 (README) |
| 4 | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | +8,580 | 새로 진입 | Apache-2.0 | Open source inference engine that spreads models across your GPU, RAM, and SSD so they run on everyday Macs and PCs. Works on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU. | - |
| 5 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | +8,577 | 지난주 6위 ▲1 | MIT | Claude Code·Codex 등 내 컴퓨터의 코딩 에이전트를 한 화면과 휴대폰에서 조종하는 앱 | 에이전트가 먼저 내 컴퓨터에 설치·로그인돼 있어야 해요 (README) |
| 6 | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | +7,911 | 새로 진입 | MIT | The bitter lesson, applied to agent harnesses: preset workflows help weaker models but hold frontier ones back. Freehand keeps only one bash tool, a ~200-word prompt, a context the model manages itself, and a meter for context, cost and time, and leaves the rest to the model. | - |
| 7 | [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | +7,551 | 새로 진입 | MIT | Hindsight: Agent Memory That Learns | - |
| 8 | [morluto/rea](https://github.com/morluto/rea) | +7,342 | 지난주 3위 ▼5 | MIT | 바이너리·앱 동작까지 에이전트로 역공학하는 MCP 도구 | 분석할 권한이 있는 앱·바이너리에만 쓰세요 |
| 9 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | +7,329 | 지난주 4위 ▼5 | AGPL-3.0 | 여러 에이전트가 실제 도구로 침투 테스트를 하고 증거를 남기는 자체 호스팅 플랫폼 | 허가받은 대상에만 쓰세요. 원본(Autumn-27/ARTEX)을 가져온 저장소이고 AGPL-3.0이에요 (README) |
| 10 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | +6,669 | 새로 진입 | MIT | Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote. | - |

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

**5위 pingdotgg/t3code**

```bash
curl -fsSL https://t3.codes/install.sh | sh
```

**8위 morluto/rea**

```bash
npx rea-agents setup
```


## 빠진 곳

- [wrong-nebula/forma](https://github.com/wrong-nebula/forma) · 지난주 2위
- [mattpocock/skills](https://github.com/mattpocock/skills) · 지난주 5위 (이번 주 +5,382)
- [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) · 지난주 7위 (이번 주 +2,309)
- [janestreet/agent_skills](https://github.com/janestreet/agent_skills) · 지난주 9위 (이번 주 +1,495)

## 출처

- GitHub REST API: 검색(`/search/repositories`), 저장소 정보(`/repos`), 별 기록(`/repos/{owner}/{repo}/stargazers`)
- 후보 1889개 중 별 증가 순. 필터: 포크 5개 이상, AI 관련 키워드
