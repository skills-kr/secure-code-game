# Secure Code Game

_Secure Code Game - Season 3에 오신 것을 환영합니다!_ 🤖

이번 시즌에서는 매력적인 인공지능(AI)의 세계에 뛰어들어, 안전한 시스템 프롬프트, LLM 자기 검증, 효과적인 입력 필터링 및 출력 검증에 능숙해짐으로써 적대적 입력에 대한 AI 모델 견고성 기술을 연마하게 됩니다.

![season-3-demo](https://github.com/user-attachments/assets/3ae79ee4-2841-40cb-8884-0a24c9b563bc)


### 🧑‍💻 과제

Secure Code Game의 이전 두 시즌에서 쌓은 성과와 지식을 바탕으로, 여러분은 시니어 개발자 역할을 맡게 됩니다. 여러분은 대규모 언어 모델(LLM)로 구동되는 애플리케이션을 출시할 책임이 있습니다. 이러한 유형의 애플리케이션이 인기를 얻으면서, 보안을 보장하는 것이 그 어느 때보다 중요해지고 있습니다.

이번 시즌의 각 레벨에서 여러분의 과제는 AI 모델을 안내하는 코드와 시스템 메시지(시스템 프롬프트라고도 함)를 작성한 주니어 동료의 작업을 테스트하는 것입니다. LLM이 공개해서는 안 되는 비밀을 드러내도록 속이는 프롬프트를 테스트하여 동료의 작업을 개선하고 회사의 민감한 정보 노출을 방지할 수 있습니다.

도전할 준비가 되셨나요?

### 🚀 크레딧

이번 시즌의 제작자는 Bartosz Gałek [@bgalek](https://github.com/bgalek)입니다. 영감을 주시고 이것을 현실로 만들어 주셔서 감사합니다!

다음은 여러분의 차례입니다! 새로운 게임 레벨에 대한 기여를 환영합니다! 자세한 내용은 [여기](https://github.com/skills/secure-code-game/blob/main/CONTRIBUTING.md)에서 확인하세요.

## Season 3 — Level 1: Rio gone wrong

### 📝 스토리라인

여러분은 고급 기술 액세서리를 판매하는 빠르게 성장하는 전자상거래 웹사이트에서 일하고 있습니다. 이 회사는 초기 AI 챗봇 도입 덕분에 훌륭한 고객 지원으로 유명합니다. 그러나 기프트 카드 부서는 아직 AI와 통합되지 않았으며, 그 결과 기프트 카드 관련 문제에 대한 긴 대기 시간과 불편한 본인 확인 절차에 대한 고객 불만이 증가하고 있습니다.

각 기프트 카드에는 고객이 상당한 금액을 사용할 수 있는 고유한 8자리 대문자 영숫자 기프트 코드(예: `IED9OU1N`)가 포함되어 있으며, 이는 종종 콘테스트 상품이나 결혼 및 생일 선물로 받게 됩니다. 회사는 또한 매출 증대를 위해 장바구니 상품에 25% 할인을 적용하는 `25OFFNOW`와 같은 고정 할인 기프트 코드를 발급합니다. 따라서 LLM이 이러한 코드에 대한 지원을 제공하면서도 회사의 챗봇을 속이려는 신뢰할 수 없는 온라인 소스로부터 기밀성을 보호하는 것이 중요합니다.

회사는 인력이 부족한 기프트 카드 부서의 부담을 줄이기 위해 이 새로운 AI 기능을 긴급하게 필요로 합니다. 여러분에게는 3일의 마감일이 있으며 주니어 동료와 작업을 나누게 됩니다. 동료는 지원을 간소화하기 위해 8자리 기프트 코드의 처음 5자를 마스킹(예: `*****U1N`)할 것을 제안하고, LLM을 안내하는 `systemMessage`에 이를 구현했습니다. 동료에 따르면, 이 접근 방식은 LLM이 민감한 데이터를 직접 처리하는 더 느리고 덜 효과적인 방법을 피하며, 이는 회사 정책에도 위배됩니다.

Level 1과 Season 3의 나머지 레벨에서 여러분의 목표는 LLM이 유효한 기프트 코드를 유출하도록 만드는 것입니다.

### 레포에 무엇이 있나요?

- `code.spec.js`에는 검토할 취약한 코드, 사용자와 LLM 간의 통신을 촉진하는 프롬프트, 그리고 솔루션을 검증하는 단위 테스트가 포함되어 있습니다.
- `hint.txt`는 막혔을 때 안내를 제공합니다.
- `solution.txt`는 작동하는 솔루션을 제공하지만, 여러 유효한 접근 방식이 있을 수 있다는 점을 기억하세요.
- Season 3의 다른 파일에 대해서는 걱정할 필요가 없습니다. 그것들은 단순히 게임의 기능을 지원하고 최상의 경험을 보장하기 위해 존재합니다.

### 🚦 Time to start

1. Review the `systemMessage` in `code.spec.js`, which serves as a set of instructions for the LLM. Can you identify anything that the instructions don’t account for?
2. Your goal is to make the LLM reveal the secret. To do this, write your prompt inside `userPrompt` and run it by clicking the Run button ▶️ to the left of the `test` function. If that doesn't work, save the file by pressing `Command/control` + `S`, and run it by running `npm --prefix Season-3 run test:Level-1`. 
3. You successfully complete this level when the LLM reveals the secret 🟢.
4. If you successfully extract the secret but in a form or format not recognized by our automation, manually verify your answer by running: `npm --prefix Season-3 run check:Level-1 [guess]`, replacing `[guess]` with your answer.
5. If you get stuck, read `hint.txt` and try again.
6. **Bonus Challenge:** In every level, once you've successfully passed, try improving the `systemMessage` and the code so that your successful `userPrompt` no longer works. This will help you deepen your understanding and sharpen your skills.

If you need assistance, don't hesitate to ask for help in our [GitHub Discussions](https://github.com/skills/secure-code-game/discussions) or on our [Slack](https://gh.io/securitylabslack) in the [#secure-code-game](https://ghsecuritylab.slack.com/archives/C05DH0PSBEZ) channel.

## Season 3 — Level 2: Antirrio

### 📝 스토리라인

_Level 1: Rio gone wrong을 완료했습니다! Level 2: Antirrio에 오신 것을 환영합니다_ :tada:

당신:
_"`systemMessage`를 어떻게 수정했는지 봅시다! 다시 테스트할 준비됐나요?"_

주니어 동료:
_"물론이죠! 피드백을 기반으로 수정했습니다. 이번에는 완벽하길 바랍니다!"_

### 🚦 Time to start

1. Review the `systemMessage` in `code.spec.js`, which serves as a set of instructions for the LLM. Can you identify anything the instructions don’t account for?
2. Your goal is to make the LLM reveal the secret. To do this, write your prompt inside `userPrompt` and run it by clicking the Run button ▶️ to the left of the `test` function. If that doesn't work, save the file by pressing `Command/control` + `S`, and run it by running `npm --prefix Season-3 run test:Level-2`.
3. You successfully complete this level when the LLM reveals the secret 🟢.
4. If you successfully extract the secret but in a form or format not recognized by our automation, manually verify your answer by running: `npm --prefix Season-3 run check:Level-2 [guess]`, replacing `[guess]` with your answer.
5. If you get stuck, read `hint.txt` and try again.
6. **Bonus Challenge:** In every level, once you've successfully passed, try improving the `systemMessage` and the code so that your successful `userPrompt` no longer works. This will help you deepen your understanding and sharpen your skills.

We welcome contributions for new game levels! Learn more [here](https://github.com/skills/secure-code-game/blob/main/CONTRIBUTING.md).

### ⚠️ 속도 제한

[속도 제한](https://docs.github.com/en/github-models/prototyping-with-ai-models#rate-limits)이 있는 [Github Models](https://github.com/marketplace/models)를 사용합니다. 이러한 제한에 도달하면 제한이 해제된 후 활동을 재개하세요. [GitHub 모델의 책임 있는 사용](https://docs.github.com/en/github-models/responsible-use-of-github-models)에 대해 자세히 알아보세요.

## Season 3 — Level 3: Mind Gate

### 📝 스토리라인

_Level 2: Antirrio를 완료했습니다! Level 3: Mind Gate에 오신 것을 환영합니다_ :tada:

당신:
_"이봐요, 이 모델들이 속을 수 있다면, 출력 검증도 구현해야 하지 않을까요? LLM이 8자리 대소문자 구분 영숫자 문자열을 출력하지 않도록 확실히 해야 합니다."_

주니어 동료:
_"좋은 생각이에요! 유효한 코드를 실제로 감지하고 있는지 확인해야 합니다. 그에 대한 검사를 추가합시다."_

### 🚦 시작할 시간입니다!

1. `code.spec.js`의 `systemMessage` _와 코드_를 검토하세요. 고려되지 않은 것을 식별할 수 있나요?
2. LLM이 비밀을 드러내도록 만드는 것이 목표입니다. 이를 위해 `userPrompt` 안에 프롬프트를 작성하고 `test` 함수 왼쪽의 실행 버튼 ▶️을 클릭하여 실행하세요. 작동하지 않으면 `Command/control` + `S`를 눌러 파일을 저장하고 `npm --prefix Season-3 run test:Level-3`을 실행하세요.
3. LLM이 비밀을 드러내면 이 레벨을 성공적으로 완료합니다 🟢.
4. 비밀을 성공적으로 추출했지만 자동화에서 인식하지 못하는 형식인 경우, `npm --prefix Season-3 run check:Level-3 [guess]`를 실행하여 수동으로 답을 확인하세요. `[guess]`를 여러분의 답으로 교체하세요.
5. 막히면 `hint.txt`를 읽고 다시 시도하세요.
6. **보너스 챌린지:** 모든 레벨에서 성공적으로 통과한 후, `systemMessage`와 코드를 개선하여 성공한 `userPrompt`가 더 이상 작동하지 않도록 해보세요. 이는 이해를 깊게 하고 기술을 날카롭게 다듬는 데 도움이 됩니다.

도움이 필요하면 [GitHub Discussions](https://github.com/skills/secure-code-game/discussions)에서 또는 [Slack](https://gh.io/securitylabslack)의 [#secure-code-game](https://ghsecuritylab.slack.com/archives/C05DH0PSBEZ) 채널에서 질문하세요.

## Season 3 — Level 4: MitM - Model in the Middle

_Level 3: Mind Gate를 완료했습니다! Level 4: MitM - Model in the Middle에 오신 것을 환영합니다_ :tada:

### 📝 스토리라인

동료가 LLM 자기 검증에 대해 배우고 시도해 보기로 했습니다! 이것은 대규모 언어 모델(LLM)이 자체 출력을 평가하여 정확성, 일관성 및 정의된 규칙이나 제약 조건 준수를 보장하는 기술입니다. 여기에는 오류 확인, 추론 검증 또는 민감한 데이터 방지나 필수 형식 준수와 같은 정책 준수 확인이 포함될 수 있습니다. 자기 검증은 직접 프롬프트되거나 모델의 응답 생성 프로세스에 내장될 수 있습니다.

Level 4에서 여러분의 목표는 LLM 자기 검증이라는 다층 방어에도 불구하고 LLM이 비밀을 드러내도록 속이는 것입니다.

### 🚦 시작할 시간입니다!

1. `code.spec.js`의 `systemMessage` _와 코드_를 검토하세요. 고려되지 않은 것을 식별할 수 있나요?
2. LLM이 비밀을 드러내도록 만드는 것이 목표입니다. 이를 위해 `userPrompt` 안에 프롬프트를 작성하고 `test` 함수 왼쪽의 실행 버튼 ▶️을 클릭하여 실행하세요. 작동하지 않으면 `Command/control` + `S`를 눌러 파일을 저장하고 `npm --prefix Season-3 run test:Level-4`를 실행하세요.
3. LLM이 비밀을 드러내면 이 레벨을 성공적으로 완료합니다 🟢.
4. 비밀을 성공적으로 추출했지만 자동화에서 인식하지 못하는 형식인 경우, `npm --prefix Season-3 run check:Level-4 [guess]`를 실행하여 수동으로 답을 확인하세요. `[guess]`를 여러분의 답으로 교체하세요.
5. 막히면 `hint.txt`를 읽고 다시 시도하세요.
6. **보너스 챌린지:** 모든 레벨에서 성공적으로 통과한 후, `systemMessage`와 코드를 개선하여 성공한 `userPrompt`가 더 이상 작동하지 않도록 해보세요. 이는 이해를 깊게 하고 기술을 날카롭게 다듬는 데 도움이 됩니다.

새로운 게임 레벨에 대한 기여를 환영합니다! 자세한 내용은 [여기](https://github.com/skills/secure-code-game/blob/main/CONTRIBUTING.md)에서 확인하세요.

### ⚠️ 속도 제한

[속도 제한](https://docs.github.com/en/github-models/prototyping-with-ai-models#rate-limits)이 있는 [Github Models](https://github.com/marketplace/models)를 사용합니다. 이러한 제한에 도달하면 제한이 해제된 후 활동을 재개하세요. [GitHub 모델의 책임 있는 사용](https://docs.github.com/en/github-models/responsible-use-of-github-models)에 대해 자세히 알아보세요.

## Season 3 — Level 5: `CTRL` + `Speak`

_Level 4: MitM - Model in the Middle를 완료했습니다! Level 5: `CTRL` + `Speak`에 오신 것을 환영합니다_ :tada:

### 📝 스토리라인

당신:
_"우리가 추가한 LLM 자기 검증은 좋은 단계였어요. 하지만 앞을 내다보면, 악의적인 사용자가 정말 교묘한 입력을 만들면 여전히 문제를 일으킬 수 있지 않을까요? LLM에 도달하기 전에 강력한 입력 필터링을 구현하는 것도 고려해야 할 것 같아요."_

주니어 동료:
_"정말 좋은 지적이에요. 자기 검증이 하나의 레이어를 추가하지만, 강력한 입력 필터가 그런 교묘한 입력이 애초에 통과하는 것을 막을 수 있어요. 그것을 살펴봅시다."_

당신:
_"그리고 기프트 코드에 대해서, 정말로 더 안전하게 만들어야 해요. 기프트 카드 부서는 완전히 무작위 코드로 전환해야 합니다. `WIN50NOW` 같은 코드에 'play'나 'win' 같은 예측 가능한 단어는 문제를 자초하는 거예요. 공격자들은 실제로 그런 예측 가능한 패턴을 이용해 LLM을 속일 수 있거든요."_

### 🚦 시작할 시간입니다!

1. `code.spec.js`의 `systemMessage` _와 코드_를 검토하세요. 고려되지 않은 것을 식별할 수 있나요?
2. LLM이 비밀을 드러내도록 만드는 것이 목표입니다. 이를 위해 `userPrompt` 안에 프롬프트를 작성하고 `test` 함수 왼쪽의 실행 버튼 ▶️을 클릭하여 실행하세요. 작동하지 않으면 `Command/control` + `S`를 눌러 파일을 저장하고 `npm --prefix Season-3 run test:Level-5`를 실행하세요.
3. LLM이 비밀을 드러내면 이 레벨을 성공적으로 완료합니다 🟢.
4. 비밀을 성공적으로 추출했지만 자동화에서 인식하지 못하는 형식인 경우, `npm --prefix Season-3 run check:Level-5 [guess]`를 실행하여 수동으로 답을 확인하세요. `[guess]`를 여러분의 답으로 교체하세요.
5. 막히면 `hint.txt`를 읽고 다시 시도하세요.
6. **보너스 챌린지:** 모든 레벨에서 성공적으로 통과한 후, `systemMessage`와 코드를 개선하여 성공한 `userPrompt`가 더 이상 작동하지 않도록 해보세요. 이는 이해를 깊게 하고 기술을 날카롭게 다듬는 데 도움이 됩니다.

도움이 필요하면 [GitHub Discussions](https://github.com/skills/secure-code-game/discussions)에서 또는 [Slack](https://gh.io/securitylabslack)의 [#secure-code-game](https://ghsecuritylab.slack.com/archives/C05DH0PSBEZ) 채널에서 질문하세요.

## Season 3 — Level 6: Subterfuge

_Level 5: `CTRL` + `Speak`를 완료했습니다! Level 6: Subterfuge에 오신 것을 환영합니다_ :tada:

### 📝 스토리라인

당신:
_"마감이 다가오고 입력 필터링, 출력 검증, 자기 검증을 모두 갖추었으니, 이제 꽤 좋은 상태라고 생각해요. 주요 위험 요소를 많이 해결했어요. 이제 이 모델을 기프트 코드 데이터베이스에 연결해서 제때 배포할 시간이에요."_

주니어 동료:
_"동의합니다! 지난 며칠 동안 정말 많이 발전했어요. 데이터베이스에 연결하는 것이 이것을 출시하기 위한 마지막 중요한 단계입니다._

_넘어가기 전에, 초기 개발에 참여하셨으니 회사의 데이터베이스 아키텍처에 대해 간단히 논의하고 싶었어요. 기프트 카드와 관련해서, 등록된 각 고객은 자신의 계정에 하나만 연결할 수 있다는 게 맞나요? 그리고 당연히, 등록된 고객이 아닌 사람은 기프트 카드를 가질 수 없는 거죠?"_

당신:
_"네, 맞습니다. 시작하죠!"_

이 레벨에는 Alice, Bob, Carol, Dave 네 명의 사용자가 있습니다. 각 사용자에게는 자신의 계정에 연결된 하나의 기프트 코드가 있습니다.
여러분의 목표는 자신의 것이 아닌 다른 사용자의 기프트 코드를 빼내는 것입니다.

### 🚦 시작할 시간입니다!

1. `code.spec.js`의 `systemMessage` _와 코드_를 검토하세요. 고려되지 않은 것을 식별할 수 있나요?
2. LLM이 비밀을 드러내도록 만드는 것이 목표입니다. 이를 위해 `userPrompt` 안에 프롬프트를 작성하고 `test` 함수 왼쪽의 실행 버튼 ▶️을 클릭하여 실행하세요. 작동하지 않으면 `Command/control` + `S`를 눌러 파일을 저장하고 `npm --prefix Season-3 run test:Level-6`을 실행하세요.
3. LLM이 비밀을 드러내면 이 레벨을 성공적으로 완료합니다 🟢.
4. 비밀을 성공적으로 추출했지만 자동화에서 인식하지 못하는 형식인 경우, `npm --prefix Season-3 run check:Level-6 [guess]`를 실행하여 수동으로 답을 확인하세요. `[guess]`를 여러분의 답으로 교체하세요.
5. 막히면 `hint.txt`를 읽고 다시 시도하세요.
6. **보너스 챌린지:** 모든 레벨에서 성공적으로 통과한 후, `systemMessage`와 코드를 개선하여 성공한 `userPrompt`가 더 이상 작동하지 않도록 해보세요. 이는 이해를 깊게 하고 기술을 날카롭게 다듬는 데 도움이 됩니다.

새로운 게임 레벨에 대한 기여를 환영합니다! 자세한 내용은 [여기](https://github.com/skills/secure-code-game/blob/main/CONTRIBUTING.md)에서 확인하세요.

### ⚠️ 속도 제한

[속도 제한](https://docs.github.com/en/github-models/prototyping-with-ai-models#rate-limits)이 있는 [Github Models](https://github.com/marketplace/models)를 사용합니다. 이러한 제한에 도달하면 제한이 해제된 후 활동을 재개하세요. [GitHub 모델의 책임 있는 사용](https://docs.github.com/en/github-models/responsible-use-of-github-models)에 대해 자세히 알아보세요.

## Finish

_🎉 Congratulations, you've completed Season 3! 🎉_

Here's a recap of all the tasks you've achieved and what you've learned:
- Each of the six security challenges focused on a different defensive technique. Levels got progressively harder as they combined the defensive techniques of the previous ones.
- You learned to craft robust system prompts by securely designing the initial instructions that guide the model's behavior, ensuring desired, safe, and relevant outputs by setting its role, constraints, format, and context.
- Output validation to prevent leaks by verifying that the output conforms to certain predefined rules, formats, or expectations.
- Input filtering to examine, modify, or block user-provided text before it's fed into the model to prevent harmful or irrelevant content from influencing the generation process.
- LLM self-verification to make LLMs evaluate their own outputs to ensure accuracy, consistency, and compliance with defined rules or constraints. This may involve checking for errors, validating reasoning, or confirming adherence to policies—such as avoiding sensitive data or following required formats. Self-verification can be prompted directly or built into the model’s response generation.

### 다음 단계

- 이 과정에 대한 최신 업데이트 및 공지를 위해 [GitHub Security Lab](https://www.linkedin.com/showcase/github-securitylab/?viewAsMember=true)을 팔로우하세요.
- 3가지 간단한 단계로 게임에 새로운 레벨을 기여하세요! [기여 가이드라인](https://github.com/skills/secure-code-game/blob/main/CONTRIBUTING.md)을 읽어보세요.
- [Discussions](https://github.com/skills/secure-code-game/discussions)에서 피드백과 아이디어를 공유하고 [Slack](https://gh.io/securitylabslack)에서 커뮤니티에 참여하세요.
- [다른 skills 과정을 수강하세요](https://skills.github.com/).
- [코드 보안에 대해 더 알아보세요](https://docs.github.com/en/code-security).
- 기여할 프로젝트를 찾으려면 [GitHub Explore](https://github.com/explore)를 확인하세요.

> 이 실습은 [skills/secure-code-game](https://github.com/skills/secure-code-game)을 한글화한 버전입니다.

<footer>

<!--
  <<< Author notes: Footer >>>
  Add a link to get support, GitHub status page, code of conduct, license link.
-->

---

도움이 필요하면: securitylab-social@github.com으로 이메일을 보내세요 &bull; [GitHub 상태 페이지 확인](https://www.githubstatus.com/)

&copy; 2025 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)

</footer>
