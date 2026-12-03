# iOS App Design

A community Codex skill for designing and reviewing native iPhone screens in SwiftUI and UIKit. It uses Apple’s Human Interface Guidelines to evaluate navigation, interaction, accessibility, and visual design. Each measurable finding records what the available evidence supports.

## Install in a project

From the root of the project where you use Codex, run the following commands to install the tagged release.

```sh
mkdir -p .agents/skills
git clone --depth 1 --branch v0.1.0 https://github.com/irgordon/ios-design-skill.git .agents/skills/ios-app-design
```

Open that project in Codex and invoke the skill by name.

> $ios-app-design Review the checkout screen in the attached screenshot. Identify anything that could prevent someone from placing an order, cite the relevant guideline, and suggest a SwiftUI fix.

For example, a screenshot showing a clipped button label can establish a **FAIL** for label visibility in that state. The spoken label stays **UNKNOWN** until someone inspects the implemented control. For independent verification, supply the relevant source, a running app, or test evidence.

## Credits and license

Adapted from Peilin Wu’s Apple Design Skill. The skill links to a pinned upstream revision and to Apple’s own documentation. Apple retains the rights to its referenced materials. [Upstream source](https://github.com/dickwu/apple-design-skill/tree/ab027f02f51572fcf494cbc182dd26b888a1d2bd) · [MIT license](LICENSE)
