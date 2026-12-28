# 12월 넷째 주 GitHub 별 급상승 AI·개발 도구 BEST 10

TOP 시리즈 · 2026-12-28

> 집계 기간: 2026-12-21 09:15 ~ 2026-12-28 09:42 (KST). GitHub Trending과 검색으로 후보를 모으고, 지난 7일 동안 늘어난 별 수를 직접 세서 매긴 별 급상승 순위예요. GitHub 공식 Trending 순서와는 다를 수 있어요.
> 첫 주라 7일 전 기록이 없고 별 기록도 읽지 못해서, 이번 주에 새로 생긴 저장소만 집계했어요. 다음 주부터는 매일 기록과 비교해서 전체 후보를 집계해요.

| 순위 | 저장소 | 별 증가 | 지난주 대비 | 라이선스 | 한 줄 | 단, 확인할 것 |
|---|---|---|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | +18,244 | 지난주 3위 ▲2 | MIT | 코딩 에이전트 여러 개를 한 IDE에서 동시에 돌리고 Slack·휴대폰에서 지시하는 앱 | Claude Code나 Codex는 직접 준비해야 해요 |
| 2 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | +14,548 | 지난주 4위 ▲2 | AGPL-3.0 | DeepSeek Harness를 휴대폰에서 돌리고 내 컴퓨터도 원격 조종하는 앱 | Android만 배포돼요. iOS는 직접 빌드해야 하고 라이선스는 AGPL-3.0이에요 (README) |
| 3 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | +9,316 | 지난주 1위 ▼2 | MIT | 말하면 화면을 보고 클릭해 주는 음성·화면 데스크톱 에이전트 | Apple 실리콘 macOS 14 이상만 지원하고 Windows·Linux는 미리보기예요. 앱이 아직 서명되지 않았고 모델 API 키가 필요해요 (README) |
| 4 | [anthropics/rattle](https://github.com/anthropics/rattle) | +8,151 | 지난주 2위 ▼2 | Apache-2.0 | Anthropic이 공개한 형식 검증용 Rust계 프로그래밍 언어 | 연구 프리뷰라 유지보수·기여를 받지 않고 보안 감사도 안 됐어요. 지금은 x86-64 Linux만 지원해요 (README) |
| 5 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | +7,777 | 새로 진입 | MIT | 여러 플랫폼 UI/UX 설계를 돕는 디자인 지식 스킬 | npm으로 깔 때는 ui-ux-pro-max-cli를 쓰세요. 예전 uipro-cli는 오래된 버전이라 쓰지 말라고 해요 (README) |
| 6 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | +7,661 | 지난주 10위 ▲4 | MIT | Claude Code·Codex 등 내 컴퓨터의 코딩 에이전트를 한 화면과 휴대폰에서 조종하는 앱 | 에이전트가 먼저 내 컴퓨터에 설치·로그인돼 있어야 해요 (README) |
| 7 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | +7,532 | 새로 진입 | MIT | 코딩 에이전트가 출시 영상을 코드로 만드는 모션 디자인 스킬 | 로컬 렌더링에는 Python 3.10 이상과 FFmpeg가 필요하고, 효과음은 녹음마다 라이선스를 확인해야 해요 (README) |
| 8 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | +7,482 | 새로 진입 | MIT | API 없는 웹사이트의 요청을 읽어 API 클라이언트를 만드는 도구 | 이용 권한과 약관을 확인한 사이트에만 쓰세요. 저장된 녹화·대화 기록은 purge로 지울 수 있어요 (README) |
| 9 | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | +7,356 | 지난주 9위 = | AGPL-3.0 | 여러 에이전트가 실제 도구로 침투 테스트를 하고 증거를 남기는 자체 호스팅 플랫폼 | 허가받은 대상에만 쓰세요. 원본(Autumn-27/ARTEX)을 가져온 저장소이고 AGPL-3.0이에요 (README) |
| 10 | [morluto/rea](https://github.com/morluto/rea) | +7,081 | 새로 진입 | MIT | 바이너리·앱 동작까지 에이전트로 역공학하는 MCP 도구 | 분석할 권한이 있는 앱·바이너리에만 쓰세요 |

## 💡 핵심 인사이트

- **코딩 에이전트 관제 앱이 1·2위 탈환.** orca가 +18,244로 1위(▲2), dsh-Go가 +14,548로 2위(▲2)예요. t3code도 +7,661로 10위에서 6위로 올랐고, 같은 부류인 alma는 공개 나흘 만에 +6,889로 예비 11위예요.
- **지난주 신작 급등은 진정.** 1위였던 freefall은 +36,097에서 +9,316으로 74% 줄어 3위, 2위였던 rattle은 +25,665에서 +8,151로 68% 줄어 4위예요.
- **디자인·영상도 에이전트 스킬로.** UI 설계 지식 스킬 ui-ux-pro-max가 +7,777로 5위, 출시 영상을 코드로 만드는 cinetic이 +7,532로 7위에 새로 들어왔어요. 예비 15위 popost(+4,923)도 콘텐츠 제작 스킬이에요.
- **역공학 도구 동반 진입.** 웹사이트 요청을 API 클라이언트로 바꾸는 reverse-api-engineer가 +7,482로 8위에 처음 들었고, 앱·바이너리를 분석하는 rea는 +7,081로 10위에 한 주 만에 복귀했어요.
- **이탈과 제외.** sculta(5위→예비 12위)·hyperframes(6위, 이번 주 +3,998)·Decepticon(7위→예비 13위)·mattpocock/skills(8위→예비 16위)가 빠졌어요. mitnc(+13,378)는 별 증가로는 3위지만 도구가 아닌 라이선스 문서라 지난주처럼 순위에서 뺐어요.

## 바로 써 보기 (설치 한 줄)

**1위 stablyai/orca**

```bash
brew install --cask stablyai/orca/orca
```

**2위 ccch1mneyyy/dsh-Go**

```bash
git clone https://github.com/ccch1mneyyy/dsh-go.git
```

**3위 walidboulanouar/freefall**

```bash
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
```

**5위 nextlevelbuilder/ui-ux-pro-max-skill**

```bash
npm install -g ui-ux-pro-max-cli
```

**6위 pingdotgg/t3code**

```bash
curl -fsSL https://t3.codes/install.sh | sh
```


## 빠진 곳

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) · 지난주 5위 (이번 주 +6,323)
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · 지난주 6위 (이번 주 +3,998)
- [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · 지난주 7위 (이번 주 +5,116)
- [mattpocock/skills](https://github.com/mattpocock/skills) · 지난주 8위 (이번 주 +4,773)

## 제외한 곳

별은 많이 늘었지만 AI·개발 도구가 아니라서 순위에서 뺐어요.

- [the-shop/mitnc](https://github.com/the-shop/mitnc) · +13,378 · 주제와 무관한 화제성 저장소

## 출처

- GitHub REST API: 검색(`/search/repositories`), 저장소 정보(`/repos`), 별 기록(`/repos/{owner}/{repo}/stargazers`)
- 후보 2241개 중 별 증가 순. 필터: 포크 5개 이상, AI 관련 키워드
