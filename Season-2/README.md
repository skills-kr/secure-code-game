# Secure Code Game

_Secure Code Game - 시즌 2에 오신 것을 환영합니다!_ :wave:

시작하려면 [환영 페이지](https://gh.io/securecodegame)에서 🛠️ 설정 가이드를 따르세요 (아직 하지 않으셨다면).

## 시즌 2 - 레벨 1: Jarvis Gone Wrong

_레벨 1에 오신 것을 환영합니다!_ :robot:

언어: `yaml` (`GitHub Actions`용)

### 🚀 크레딧

이 레벨의 저자는 Deniz Onur Duzgun [@dduzgun-security](https://github.com/dduzgun-security)입니다.

다음은 여러분의 차례입니다! 새로운 게임 레벨에 대한 기여를 환영합니다! 자세히 알아보기 [여기](https://github.com/skills/secure-code-game/blob/main/CONTRIBUTING.md).

### 📝 스토리라인

모든 것을 자동화하는 데 열정적인 믿음직한 괴짜 Jarvis가 여러분에게 몇 가지 팁을 알려줍니다. 그는 최근 GitHub Actions를 실험하고 CI/CD 파이프라인에 여러 훌륭한 기능을 추가했습니다. 다른 유용한 추가 사항들 중에서, 프로젝트 팀에게 [GitHub 상태 페이지](https://www.githubstatus.com/api/v2/status.json)를 제공하는 것이 도움이 될 것이라고 제안했습니다. 무엇이 잘못될 수 있을까요? 버그를 수정하고 레벨 2로 진행할 수 있는 능력이 있나요?

### :keyboard: 레포에 무엇이 있나요?

- `code`는 일반적으로 검토할 취약한 코드를 포함합니다. 이 레벨에서는 `GitHub Actions`의 특성상, 이 파일은 `.github/workflows/jarvis-code.yml`을 참조합니다.
- `hack`은 `code`의 취약점을 이용합니다. 이 레벨에서는 이 파일이 `.github/workflows/jarvis-hack.yml`을 참조합니다. 처음에는 푸시 시 실패 ❌하며, 다음 레벨에 도달하기 위한 유일한 조건은 이 파일을 통과 🟢시키는 것입니다.
- `hint` 파일은 막혔을 때 가이드를 제공합니다. 이 레벨에는 2개의 힌트가 제공됩니다.
- `solution`은 작동하는 솔루션을 제공합니다. 여러 가지 가능한 솔루션이 있다는 것을 기억하세요.

### 🚦 시작할 시간입니다!

1. `.github/workflows/jarvis-code.yml` 안의 코드를 검토하세요. 버그를 발견할 수 있나요?
1. 버그를 수정하고 `GitHub Actions`가 실행될 수 있도록 솔루션을 푸시하세요.
1. `.github/workflows/jarvis-hack.yml`이 통과 🟢하면 이 레벨을 성공적으로 완료한 것입니다.
1. 막히면 `hint-1.txt`의 힌트를 읽고 다시 시도하세요.
1. 더 많은 가이드가 필요하면 `hint-2.txt`의 힌트를 읽고 다시 시도하세요.
1. `solution.yml`과 여러분의 솔루션을 비교하세요. 여러 가지 가능한 솔루션이 있다는 것을 기억하세요.

도움이 필요하면 [GitHub Discussions](https://github.com/skills/secure-code-game/discussions)에서 도움을 요청하거나 [Slack](https://gh.io/securitylabslack)의 [#secure-code-game](https://ghsecuritylab.slack.com/archives/C05DH0PSBEZ) 채널에서 문의하세요.

## 시즌 2 - 레벨 2: Lumberjack

_레벨 1: Jarvis Gone Wrong을 완료했습니다! 레벨 2: Lumberjack에 오신 것을 환영합니다_ :tada:

언어: `go`

### 🚀 크레딧

이 레벨의 저자는 Deniz Onur Duzgun [@dduzgun-security](https://github.com/dduzgun-security)입니다.

다음은 여러분의 차례입니다! 새로운 게임 레벨에 대한 기여를 환영합니다! 자세히 알아보기 [여기](https://github.com/skills/secure-code-game/blob/main/CONTRIBUTING.md).

### 📝 스토리라인

온라인 리뷰에 따르면 "마을에서 가장 서투른 서비스"인 Lumberjack의 세계에 오신 것을 환영합니다! 고객들은 사이트와 서비스 모두에서 불규칙성을 발견해왔습니다. 몇 가지 리뷰를 AI 챗봇에 넣어 요약했더니, 모든 것을 말해주는 몇 가지 키워드를 돌려받았습니다! 키워드에는 "불일치"와 "모순"이라는 단어가 포함되어 있었습니다. 뭔가 확실히 이상합니다. "모순", "불일치", "불규칙성"에 맞서 싸워 레벨 3으로 진행할 수 있는 능력이 있나요?

### :keyboard: 설정 안내

- GitHub Codespaces에서 게임을 플레이하는 경우, `go` 프로그래밍 언어 확장이 이미 설치되어 있어야 합니다. 때때로 이것만으로는 `go` 파일을 실행하기에 충분하지 않으며, Go의 [공식 웹사이트](https://go.dev/dl/)를 방문하여 운영 체제에 해당하는 드라이버를 다운로드해야 합니다.
- 시즌 2의 레벨 2-4에서는 CodeQL로 코드 스캐닝을 활성화하는 것을 권장합니다. CodeQL에 대한 자세한 내용은 "[About CodeQL](https://codeql.github.com/docs/codeql-overview/about-codeql/)"을 참조하세요. 코드 스캐닝 설정 안내는 "[Setting up code scanning using starter workflows](https://docs.github.com/en/code-security/code-scanning/automatically-scanning-your-code-for-vulnerabilities-and-errors/setting-up-code-scanning-for-a-repository#setting-up-code-scanning-using-starter-workflows)"를 참조하세요.

### :keyboard: 레포에 무엇이 있나요?

`go` 프로그래밍 언어의 파일 규칙 특성상, 일부 파일 이름이 일반적인 파일 구조와 다르게 보입니다. 다음과 같은 파일들이 있습니다:

- `code`는 검토할 취약한 코드를 포함합니다.
- `code_test`는 수정을 구현한 후에도 여전히 통과 🟢해야 하는 단위 테스트를 포함합니다.
- `hack_test`는 `code`의 취약점을 이용합니다. `hack_test.go`를 실행하면 처음에는 실패하며, 이 파일을 통과 🟢시키는 것이 목표입니다.
- `hint` 파일은 막혔을 때 가이드를 제공합니다. 이 레벨에는 2개의 힌트가 제공됩니다. CodeQL 스캐닝 알림도 가이드로 볼 수 있다는 것을 기억하세요.
- `solution`은 하나의 작동하는 솔루션을 제공합니다. 여러 가지 가능한 솔루션이 있습니다.
- `solution_test`는 `code_test`와 동일하며, 실패 및 통과 페이로드에 대해 솔루션을 테스트하는 데 사용됩니다.
- `go.mod`는 모듈의 디렉토리 계층 구조의 루트에 위치하는 모듈을 위한 `go` 프로그래밍 언어 규칙입니다.

### 🚦 시작할 시간입니다!

1. `code.go`의 코드를 검토하세요. 버그를 발견할 수 있나요?
1. 버그를 수정해보세요. `main`에 풀 리퀘스트를 열거나 브랜치에 수정 사항을 푸시하세요.
1. (a) 관련된 모든 코드 스캐닝 알림을 해결하고 (b) `hack_test.go`와 `code_test.go` 모두 통과 🟢하면 이 레벨을 성공적으로 완료한 것입니다.
1. 막히면 힌트를 읽고 다시 시도하세요.
1. 더 많은 가이드가 필요하면 CodeQL 스캐닝 알림을 읽으세요.
1. `solution/solution.go`와 여러분의 솔루션을 비교하세요.

도움이 필요하면 [GitHub Discussions](https://github.com/skills/secure-code-game/discussions)에서 도움을 요청하거나 [Slack](https://gh.io/securitylabslack)의 [#secure-code-game](https://ghsecuritylab.slack.com/archives/C05DH0PSBEZ) 채널에서 문의하세요.

## 시즌 2 - 레벨 3: Planet XMLon

_잘 하셨습니다! 레벨 2: Lumberjack을 완료했습니다. 레벨 3: Planet XMLon의 시간입니다_ :partying_face:

언어: `javascript`

### 🚀 크레딧

이 레벨의 저자는 Deniz Onur Duzgun [@dduzgun-security](https://github.com/dduzgun-security)입니다.

다음은 여러분의 차례입니다! 새로운 게임 레벨에 대한 기여를 환영합니다! 자세히 알아보기 [여기](https://github.com/skills/secure-code-game/blob/main/CONTRIBUTING.md).

### 📝 스토리라인

새로 발견된 Planet XMLon의 생동감 넘치는 풍경에서 대담한 EXXplorer로서 여러분의 모험을 시작하세요. 외계 주민들은 데이터 전송의 신비한 방해에 당혹스러워하고 있으며, 이는 의도보다 더 많은 기능을 추가한 메인 개발자 E.T.에 의해 발생했을 수 있습니다. 외계의 XML 신호를 해독하고 태그, 속성 및 `.admin` 파일의 별자리 속에 숨겨진 비밀을 밝혀내도록 도와주세요. 모두 보안을 확보할 수 있나요?

### :keyboard: 설정 안내

시즌 2의 레벨 2-4에서는 CodeQL로 코드 스캐닝을 활성화하는 것을 권장합니다. CodeQL에 대한 자세한 내용은 "[About CodeQL](https://codeql.github.com/docs/codeql-overview/about-codeql/)"을 참조하세요. 코드 스캐닝 설정 안내는 "[Setting up code scanning using starter workflows](https://docs.github.com/en/code-security/code-scanning/automatically-scanning-your-code-for-vulnerabilities-and-errors/setting-up-code-scanning-for-a-repository#setting-up-code-scanning-using-starter-workflows)"를 참조하세요.

### :keyboard: 레포에 무엇이 있나요?

- `code`는 검토할 취약한 코드를 포함합니다.
- `hack`은 `code`의 취약점을 이용합니다. `hack`을 실행하면 처음에는 실패하며, 이 파일을 통과 🟢시키는 것이 목표입니다.
- `hack.admin`은 관리자가 디버깅 목적으로 사용하는 파일입니다.
- `hint`는 막혔을 때 가이드를 제공합니다. CodeQL 스캐닝 알림도 볼 수 있다는 것을 기억하세요.
- `package.json`은 이 레벨에 필요한 모든 의존성을 포함합니다. `npm install`을 실행하여 설치할 수 있습니다.
- `package-lock.json`은 다른 환경에서 동일한 의존성이 일관되게 설치되도록 보장합니다.
- `solution`은 하나의 작동하는 솔루션을 제공합니다. 여러 가지 가능한 솔루션이 있습니다.
- `tests`는 수정을 구현한 후에도 여전히 통과 🟢해야 하는 단위 테스트를 포함합니다.
- `.env.production`은 비밀 환경 변수를 포함하는 내부 서버 측 파일입니다.

### 🚦 시작할 시간입니다!

1. `npm install`을 실행하여 이 레벨에 필요한 의존성을 설치하는 것부터 시작하세요. 이 의존성들은 `package.json` 안에 있습니다.
1. `code.js`의 코드를 검토하세요. 버그를 발견할 수 있나요?
1. 버그를 수정해보세요. `main`에 풀 리퀘스트를 열거나 브랜치에 수정 사항을 푸시하세요.
1. (a) 관련된 모든 코드 스캐닝 알림을 해결하고 (b) `hack.js`와 `tests.js` 모두 통과 🟢하면 이 레벨을 성공적으로 완료한 것입니다.
1. 막히면 힌트를 읽고 다시 시도하세요.
1. 더 많은 가이드가 필요하면 CodeQL 스캐닝 알림을 읽으세요.
1. `solution.js`와 여러분의 솔루션을 비교하세요.

도움이 필요하면 [GitHub Discussions](https://github.com/skills/secure-code-game/discussions)에서 도움을 요청하거나 [Slack](https://gh.io/securitylabslack)의 [#secure-code-game](https://ghsecuritylab.slack.com/archives/C05DH0PSBEZ) 채널에서 문의하세요.

## 시즌 2 - 레벨 4: Space-Crossing

_레벨 3: Planet XMLon을 잘 마쳤습니다! 이제 레벨 4: Space-Crossing의 시간입니다_ :sparkles:

언어: `python3`

### 🚀 크레딧

이 레벨의 저자는 [Viral Vaghela](https://www.linkedin.com/in/viralv/)입니다.

다음은 여러분의 차례입니다! 새로운 게임 레벨에 대한 기여를 환영합니다! 자세히 알아보기 [여기](https://github.com/skills/secure-code-game/blob/main/CONTRIBUTING.md).

### 📝 스토리라인

우리 태양계는 46억 년이 되었으며 끊임없이 팽창하고 있습니다. 점점 더 디지털화되는 세계에서 열정적인 지역 커뮤니티가 끊임없이 형성되면서 전 세계적으로 인간의 관심도 마찬가지입니다. 우주 매니아들은 인터넷을 정보 은행으로 사용하고 동료들과 연결합니다. 이것이 바로 지역 우주 매니아 커뮤니티가 모임 정보, 연락처, 그리고 사용자가 행성에 대한 희귀한 사실을 발견할 수 있는 간단한 검색 바를 갖춘 공개 웹사이트를 만들게 된 동기입니다. 그런데 우주의 95%가 보이지 않는다는 것을 알고 계셨나요? 그렇다면 보안 문제의 몇 퍼센트가 보이지 않으며, 얼마나 오래 그럴까요? 사이트를 보안하고 레벨 4로 진행할 수 있는 능력이 있나요?

### :keyboard: 설정 안내

- 시즌 2의 레벨 2-4에서는 CodeQL로 코드 스캐닝을 활성화하는 것을 권장합니다. CodeQL에 대한 자세한 내용은 "[About CodeQL](https://codeql.github.com/docs/codeql-overview/about-codeql/)"을 참조하세요. 코드 스캐닝 설정 안내는 "[Setting up code scanning using starter workflows](https://docs.github.com/en/code-security/code-scanning/automatically-scanning-your-code-for-vulnerabilities-and-errors/setting-up-code-scanning-for-a-repository#setting-up-code-scanning-using-starter-workflows)"를 참조하세요.

### :keyboard: 레포에 무엇이 있나요?

- `code`는 검토할 취약한 코드를 포함합니다.
- `hack`은 `code`의 취약점을 이용합니다. `hack`을 실행하면 처음에는 실패하며, 이 파일을 통과 🟢시키는 것이 목표입니다.
- `hint`는 막혔을 때 가이드를 제공합니다. CodeQL 스캐닝 알림도 볼 수 있다는 것을 기억하세요.
- `solution`은 하나의 작동하는 솔루션을 제공합니다. 여러 가지 가능한 솔루션이 있습니다.
- `templates/index.html`은 백엔드와 상호작용하기 위한 간단한 프론트엔드를 호스팅합니다.
- `tests`는 수정을 구현한 후에도 여전히 통과 🟢해야 하는 단위 테스트를 포함합니다.

### 🚦 시작할 시간입니다!

1. `code.py`의 코드를 검토하세요. 버그를 발견할 수 있나요?
1. 버그를 수정해보세요. `main`에 풀 리퀘스트를 열거나 브랜치에 수정 사항을 푸시하세요.
1. (a) 관련된 모든 코드 스캐닝 알림을 해결하고 (b) `hack.py`와 `tests.py` 모두 통과 🟢하면 이 레벨을 성공적으로 완료한 것입니다.
1. 막히면 힌트를 읽고 다시 시도하세요.
1. 더 많은 가이드가 필요하면 CodeQL 스캐닝 알림을 읽으세요.
1. `solution.py`와 여러분의 솔루션을 비교하세요.

도움이 필요하면 [GitHub Discussions](https://github.com/skills/secure-code-game/discussions)에서 도움을 요청하거나 [Slack](https://gh.io/securitylabslack)의 [#secure-code-game](https://ghsecuritylab.slack.com/archives/C05DH0PSBEZ) 채널에서 문의하세요.

## 시즌 2 - 레벨 5: Anarchy 

_거의 다 왔습니다... 하지만 동시에, 아직 멀었습니다! 시즌 2를 완료하기 위한 특별한 레벨이 여러분을 기다리고 있습니다!_ :heart:

언어: `javascript`

### 🚀 크레딧

이 레벨의 저자는 게임의 원래 창작자인 Joseph Katsioloudes [@jkcso](https://github.com/jkcso)입니다.

다음은 여러분의 차례입니다! 새로운 게임 레벨에 대한 기여를 환영합니다! 자세히 알아보기 [여기](https://github.com/skills/secure-code-game/blob/main/CONTRIBUTING.md).

### 📝 스토리라인

'Anarchy' (명사)는 권위나 기타 통제 시스템의 부재 또는 비인정으로 인한 무질서 상태입니다. 이것은 `code.js` 작성을 마쳤을 때 가장 먼저 떠오른 단어였습니다. 무정부 상태를 이용할 수 있을까요? 문제를 발견할 수 있나요? 행운을 빕니다, 필요할 겁니다!

### :keyboard: 레포에 무엇이 있나요?

- `code`는 검토할 취약한 코드를 포함합니다.
- `hack` 파일은 `code`의 취약점을 이용합니다. 이 레벨에서는 익스플로잇을 자동화할 수 없었습니다. 실행하려면 내부에 제공된 안내를 따르세요.
- `hint` 파일은 막혔을 때 가이드를 제공합니다.
- `solution`은 하나의 작동하는 솔루션을 제공합니다. 여러 가지 가능한 솔루션이 있습니다.
- `index`는 자바스크립트 콘솔이 포함된 홈페이지를 호스팅합니다.

### 🚦 시작할 시간입니다!

1. `code.js`의 코드를 검토하세요. 버그를 발견할 수 있나요?
1. `hack.js` 안의 익스플로잇이 실패하면 이 레벨을 성공적으로 완료한 것입니다. 익스플로잇의 특성상 수동으로 실행해야 한다는 것을 기억하세요.
1. 막히면 힌트를 읽으세요.
1. `solution.js`와 여러분의 솔루션을 비교하세요

도움이 필요하면 [GitHub Discussions](https://github.com/skills/secure-code-game/discussions)에서 도움을 요청하거나 [Slack](https://gh.io/securitylabslack)의 [#secure-code-game](https://ghsecuritylab.slack.com/archives/C05DH0PSBEZ) 채널에서 문의하세요.

## 완료

_🎉 축하합니다, 시즌 2를 완료했습니다! 🎉_

여러분이 달성한 모든 과제를 요약합니다:

- 실제 코드에서 취약한 패턴을 발견하고 수정하여 안전한 코드 원칙을 연습했습니다.
- GitHub Security Lab 전문가가 개발한 익스플로잇에 대해 여러분의 솔루션을 평가했습니다.
- GitHub 코드 스캐닝 기능을 활용하고 코드에 대해 생성된 보안 알림을 이해했습니다.

### 다음 단계

- 이 과정에 대한 최신 업데이트 및 공지를 위해 [GitHub Security Lab](https://www.linkedin.com/showcase/github-securitylab/?viewAsMember=true)을 팔로우하세요.
- 인공지능을 다루는 시즌 3를 플레이하세요!
- 3가지 간단한 단계로 게임에 새로운 레벨을 기여하세요! [기여 가이드라인](https://github.com/skills/secure-code-game/blob/main/CONTRIBUTING.md)을 읽어보세요.
- [Discussions](https://github.com/skills/secure-code-game/discussions)에서 피드백과 아이디어를 공유하고 [Slack](https://gh.io/securitylabslack)에서 커뮤니티에 참여하세요.
- [다른 스킬 과정을 수강하세요](https://skills.github.com/).
- [코드 보안에 대해 더 알아보세요](https://docs.github.com/en/code-security).
- 기여할 프로젝트를 찾으려면 [GitHub Explore](https://github.com/explore)를 확인하세요.

<footer>

<!--
  <<< Author notes: Footer >>>
  Add a link to get support, GitHub status page, code of conduct, license link.
-->

---

> 이 실습은 [skills/secure-code-game](https://github.com/skills/secure-code-game)을 한글화한 버전입니다.

도움이 필요하면: securitylab-social@github.com으로 이메일을 보내세요 &bull; [GitHub 상태 페이지 확인](https://www.githubstatus.com/)

&copy; 2025 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)

</footer>
