# Open Design Skill — an AI game-design pipeline you can point at your own game

> One production VFX spec. Three AI design systems. Blind-judged, playable results.
>
> 一句话：把「设计」当成可验收的工程交付，而不是一句 prompt。

This repo documents (and will open-source the skills behind) the AI design pipeline I use to build my
gothic-Egyptian action roguelike **[Bone Halls / 冥骨魂殿](https://bonehalls.com)** solo: design handoff
contracts → generated **interactive standalone labs** → scripted acceptance gates → anonymous blind scoring →
engine takeover into Phaser 4.1.

![Real game battlefield reference](images/real-game-reference.png)
*The real game — every design request ships with real gameplay states like this, plus "neighbor skills you
must NOT look like" references.*

## The experiment: same spec, three design systems

The skill under design: **Voodoo Vial (巫毒魂瓶)** — a cursed bottle that bounces between enemies (stun +
curse mark per hop), books all damage during a 5s curse window, then pays it out in one **settlement burst**.

The exact same production handoff zip (approved mechanics tables, visual-orthogonality rules, real mobile
gameplay screenshots, performance budget contracts, timing beats) was given, unmodified, to:

| System | Playable artifact | Blind score |
| --- | --- | --- |
| Open Design × GPT-5.6-sol | **[play it](https://artifact.cafe/a/2pcxiumquv)** | **91 / 100** |
| Open Design × Kimi K3 | **[play it](https://artifact.cafe/a/q5mo9j3mm2)** | 82 / 100 |
| Claude Design | **[play it](https://artifact.cafe/a/54b9lvjsge)** | 61 / 100¹ |

One generation round each, no peeking. Judged by GPT-5.6-sol (high reasoning) on anonymized, shuffled,
equal-timestamp keyframes extracted from **driven screen recordings** — never stills alone.

¹ *Fair-play caveat: Claude Design scored a perfect 12/12 on exposed engineering specs (parameter tables,
layer contracts, engine integration map) and remains the richest spec artifact; it lost on the frame-evidence
readability of its settlement moment.*

### The labs (not pictures — instruments)

Each artifact is a self-contained HTML lab: per-beat triggers, 100/80/50/30/0% density degradation, dual
floor readability, tunable parameters, and a scriptable `window.DARKBONE_VFX_LAB` API so the acceptance
harness can drive and record it.

| Open Design × GPT-5.6-sol | Open Design × Kimi K3 | Claude Design |
| --- | --- | --- |
| ![SOL stage](images/stage-sol.png) | ![K3 stage](images/stage-k3.png) | ![CD stage](images/stage-cd.png) |

### The money shot: settlement burst

The spec's hardest line: *"the settlement burst must be the strongest visual event on the page."*

| GPT-5.6-sol (13/16) | Kimi K3 (16/16 — best in field) | Claude Design (3/16) |
| --- | --- | --- |
| ![SOL settlement](images/settlement-sol.png) | ![K3 settlement](images/settlement-k3.png) | ![CD settlement](images/settlement-cd.png) |

K3 won this sub-score in **both** independent blind rounds — matching my own blinded preference.

### Published for review

All three are live on [artifact.cafe](https://artifact.cafe) — comment on any element, no account needed:

![SOL lab published](images/lab-sol-on-artifact-cafe.png)

## The pipeline

```text
handoff zip                     generation                     acceptance                    takeover
─────────────                   ──────────                     ──────────                    ────────
real gameplay screenshots   →   interactive standalone     →   Playwright drives the     →   deep source read
approved mechanics tables       HTML lab with scriptable       lab API: per-beat videos,     ±5% fidelity gate
visual-orthogonality rules      review API                     density/floor matrices        on-device video
performance budget contract                                    anonymous blind scoring       Phaser 4.1 port
timing beats                                                   (motion judged on video)
```

The single biggest lesson had nothing to do with models: when I lazily hand-wrote a thinner brief (no
orthogonality table), two engines **independently** reinvented an already-shipped skill's teal visual
identity. With the real handoff, all three stayed orthogonal. **Input engineering quality > model choice.
Generation is cheap — acceptance is the bottleneck.**

## What's coming in this repo

The generalized, game-agnostic version of the three skills that run this pipeline:

- `design-handoff` — package standard: mechanics tables, orthogonality rules, proof screenshots, budget
  contracts, the DESIGN.md aspiration cover
- `design-concept` — craft-doc templates (visual language + exemplar), generation kickoff, scripted
  acceptance gates (the lab API convention, driven-video evidence, blind-review protocol)
- `design-takeover` — completeness audit, source-level analysis, fidelity gates, engine port checklist

Current versions are hard-wired to my game's style and toolchain; generalization is in progress. Star/watch
if you want them.

---

### 中文速览

我在业余一个人做一款哥特埃及题材的动作 roguelike（[bonehalls.com](https://bonehalls.com)），美术/特效/UI
全部走 AI 流水线。这个 repo 记录这套流水线，并将开源背后的 skill（泛化中）。上面的实验：同一份生产级设计
handoff（机制表 + 视觉正交规则 + 真机截图 + 性能契约）原封不动喂给三个 AI 设计系统，各一轮生成，匿名乱序
后用驱动录像做盲评——三份产物都可以直接点开玩。最大的教训与模型无关：**输入的工程质量 > 模型差异；
生成不是瓶颈，验收才是。**
