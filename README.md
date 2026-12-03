# iOS App Design

A Codex skill for designing and reviewing SwiftUI and UIKit flows against Apple’s Human Interface Guidelines. Use it with a screenshot, mockup, source code, or running app. Findings include the user impact, supporting guideline, proposed fix, and what still needs testing.

## Install

Run from your project root:

```sh
mkdir -p .agents/skills
git clone --depth 1 --branch v0.1.0 https://github.com/irgordon/ios-design-skill.git .agents/skills/ios-app-design
```

## Use in Codex

> $ios-app-design Review this checkout screen for Dynamic Type and VoiceOver. Suggest SwiftUI fixes and identify which findings need a device test.

Adapted from Peilin Wu’s [Apple Design Skill](https://github.com/dickwu/apple-design-skill/tree/ab027f02f51572fcf494cbc182dd26b888a1d2bd). [MIT license](LICENSE)
