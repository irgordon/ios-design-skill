---
name: ios-app-design
description: Design, implement, or review native iOS app screens and flows in SwiftUI or UIKit. Use for iPhone interaction design, Apple HIG reviews, and accessibility checks on mockups, screenshots, source, or a running app.
---

# iOS app design

## Establish the task and select references

Identify what the person came to do, how they enter the flow, and what success looks like. Use the brief, supplied artifacts, and existing screens to establish the deployment target, supported devices, framework, and project design system. Include iPad layouts when the app supports them. For a concept with no project, state the device assumption and proceed.

Use the pinned Apple Design Skill review method. For a full review, read its five native foundations (designing for iOS, accessibility, layout, typography, and color). Select additional pages by the controls and interactions in the flow. For a narrow question, open just the relevant section. The index links to the snapshot and each extracted page identifies its Apple source. [Upstream review method](https://github.com/dickwu/apple-design-skill/blob/ab027f02f51572fcf494cbc182dd26b888a1d2bd/SKILL.md) · [Guideline index](https://github.com/dickwu/apple-design-skill/blob/ab027f02f51572fcf494cbc182dd26b888a1d2bd/references/hig-lookup.md)

For a custom material, consult the guide's distinction between content and floating controls. For a source audit, use the repository's search patterns to locate candidate issues, inspect each call site, and trace the reachable screen before reporting it. [Liquid Glass guide](https://github.com/dickwu/apple-design-skill/blob/ab027f02f51572fcf494cbc182dd26b888a1d2bd/references/hig/liquid-glass.md) · [Code audit](https://github.com/dickwu/apple-design-skill/blob/ab027f02f51572fcf494cbc182dd26b888a1d2bd/references/code-audit.md)

Use Apple’s original page when visual examples or newer guidance matter. For implementation details, use the framework documentation for the project's deployment target. Cite the section used. If a source is unavailable, identify any rule that still needs confirmation. [Designing for iOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ios) · [Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility)

## Design the flow

- Map the shortest useful path from entry to completion. Use tabs for peer destinations, a navigation stack for drilling into content, and a sheet for a bounded task with a clear way to finish or cancel. Specify what happens to selection, scroll position, and unsaved edits on return when relevant.
- Give the primary action a concrete verb. For a form, keep the field, its error, and the recovery action discoverable with the keyboard visible. Define loading, empty, denied-permission, or failure states only where the flow can encounter them.
- Build hierarchy with type styles, grouping, and spacing. Carry the app's identity through its content and existing design tokens. Prefer standard bars and controls for familiar actions. When considering Liquid Glass, check OS availability, keep text legible as content scrolls beneath it, and preserve the flow on older supported versions.
- Account for safe areas, long localized labels, and accessibility text sizes before fixing control heights. Let labels wrap or move trailing controls onto a second row. Pair color-coded status with text or a distinguishable symbol. Provide an accessible action for essential custom gestures.
- For a design request, deliver the screen or flow in the requested format. Make navigation, main action, and relevant state transitions clear enough to implement. For a code request, use the app's existing components. In SwiftUI, start with semantic controls and text styles. In UIKit, use their native equivalents and enable content-size-category adjustment for scalable labels.

## Review and verify

Start with barriers to completing the task, then navigation and recovery, then visual refinement. Apply the upstream review lenses to the flow: accessibility, iOS conventions, visual craft, interaction, and content. Preserve existing choices that help the person finish the task. Inspect only the states relevant to the change. For each measurable claim define the expected result, choose an observable check, and record the screen, state, device or simulator, OS, and settings when available.

| Question | Evidence to collect |
| --- | --- |
| Can the primary action be read and reached at large text sizes? | Render a compact supported device at default and an accessibility text size. Use realistic long content. Check clipping, scrolling, and activation with the keyboard open if applicable. |
| Can someone operate a small icon button? | Inspect the tappable region in points and exercise taps near its edges. Compare with the applicable HIG target-size guidance. The glyph's visible width alone cannot establish the hit area. |
| Is text legible over this background? | Compare resolved foreground and background values in the relevant appearance and state against the named criterion. Over translucent material, sample the composited background under the text as content moves. For embedded web content, apply the project's applicable web standard. |
| Can a VoiceOver user complete the flow? | Inspect labels, values, traits, and available actions. Traverse and activate the flow with VoiceOver, including focus after presentation, dismissal, or an error. |
| Does a custom transition or material respect user settings? | Repeat the affected interaction with Reduce Motion or Reduce Transparency enabled. Check that state changes remain understandable and controls remain legible. |

Use existing focused UI tests or Accessibility Inspector when available. With an XCTest accessibility audit, navigate to each relevant screen and state before running the audit. Record its result for that state. Spoken order and task completion need a VoiceOver walkthrough. [Performing accessibility audits for your app](https://developer.apple.com/documentation/accessibility/performing-accessibility-audits-for-your-app)

For each checked criterion, report **PASS** when evidence meets the stated expectation, **FAIL** when evidence demonstrates a violation, or **UNKNOWN** when the evidence cannot decide it. For UNKNOWN, name the smallest check that would resolve it. A screenshot can demonstrate clipping in the pictured state. It cannot establish the spoken label or behavior at another text size.

Report each finding with its location, user impact, supporting guideline, evidence, framework-specific correction, and retest. Prioritize by the consequence for the task. Keep subjective judgments advisory and explain the benefit a proposed change would bring.

Example review of a mockup: “The Save button's label is visibly clipped in the French checkout mockup (FAIL for label visibility in this state). Allow the label to wrap and the button to grow vertically. Render the same copy at the largest supported accessibility text size to retest. VoiceOver naming is UNKNOWN until the implemented button is inspected.”
