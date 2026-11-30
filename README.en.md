# humanizer-ko

[한국어](README.md)

An agent skill that removes AI writing tells from **Korean** text while keeping what it says. Works in Claude Code, Claude.ai, Gemini CLI, Codex and any agent that supports skills.

English humanizers miss what gives Korean AI prose away: translationese ("~에 있어서", "~를 통해"), every sentence ending in "~습니다", chains of connectors ("또한", "따라서", "나아가"), and heavy nominalization ("개선의 필요성이 대두되다"). humanizer-ko covers 26 patterns, including these Korean-only ones, and leaves alone what Korean readers expect: the original politeness level, bullet-style endings ("~함", "~임") in reports and official documents, technical terms, and casual chat.

## Example

**Before**

> 고객 이탈률 감소에 있어서 가장 중요한 것은 체계적인 데이터 분석을 통한 선제적 대응 방안의 마련입니다. 분석 결과, 가입 후 첫 30일 이내의 이탈이 전체 이탈의 62%를 차지하는 것으로 나타났습니다. 이는 온보딩 과정의 개선 필요성이 대두되고 있음을 시사하는 것입니다.

**After**

> 이탈한 고객의 62%가 가입 후 30일 안에 떠났습니다. 이탈을 줄이려면 가입 첫 달의 온보딩부터 고쳐야 합니다.

More in [examples/before-after.md](examples/before-after.md).

## Install

**Claude Code**

```text
/plugin marketplace add clicksye/humanizer-ko
/plugin install humanizer-ko@humanizer-ko
```

**Gemini CLI**

```bash
gemini skills install https://github.com/clicksye/humanizer-ko.git --path skills
```

**Codex and other agents**

```bash
npx skills add clicksye/humanizer-ko --global --agent '*'
```

**Claude.ai / Claude desktop app:** download the repository as a ZIP and upload it as a skill in Settings.

Or copy `skills/humanizer-ko/SKILL.md` into your agent's skill folder.

## Usage

Paste Korean text and ask "AI 티 빼줘" ("remove the AI feel"), "번역투 고쳐줘" ("fix the translationese"), or "humanize this". Give a file path to edit prose in place; code, paths and links are left untouched.

## Credits and license

Rewritten for Korean from the method and pattern groups of [blader/humanizer](https://github.com/blader/humanizer) (MIT), which draws on Wikipedia's ["Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

MIT License
