# Open Design Skill — an AI game-design pipeline you can point at your own game

> One production VFX spec. One shipped Claude Design baseline. Two open-pipeline challengers, blind-judged.
> All three playable below.
>
> 一句话：把「设计」当成可验收的工程交付，而不是一句 prompt。

This repo contains the **actual skills** (see [`skills/`](skills/)) behind the AI design pipeline I use to
build my gothic-Egyptian action roguelike **[Bone Halls / 冥骨魂殿](https://bonehalls.com)** solo: design
handoff contracts → generated **interactive standalone labs** → scripted acceptance gates → anonymous blind
scoring → engine takeover into Phaser 4.1.

![Real game battlefield reference](images/real-game-reference.png)
*The real game — every design request ships with real gameplay states like this, plus "neighbor skills you
must NOT look like" references.*

## The experiment

The skill under design: **Voodoo Vial (巫毒魂瓶)** — a cursed bottle that bounces between enemies (stun +
curse mark per hop), books all damage during a 5s curse window, then pays it out in one **settlement burst**.

My production baseline for this skill is a **Claude Design** standalone — it shipped, passed every fidelity
gate, and got ported into the game. The question: can an open pipeline (the local
[Open Design](https://github.com/nexu-io/open-design) orchestration shell + a frontier model) reach that bar
from the **exact same production handoff zip**, unmodified, in one generation round?

| Artifact | Role | Playable |
| --- | --- | --- |
| Claude Design | production baseline (shipped) | **[play it](https://artifact.cafe/a/54b9lvjsge)** |
| Open Design × GPT-5.6-sol | challenger — blind score **91/100** | **[play it](https://artifact.cafe/a/2pcxiumquv)** |
| Open Design × Kimi K3 | challenger — blind score **82/100** | **[play it](https://artifact.cafe/a/q5mo9j3mm2)** |

The two challengers were scored blind (anonymized, shuffled, equal-timestamp keyframes from driven screen
recordings, judged by GPT-5.6-sol at high reasoning). The baseline isn't given a total on purpose: our own
protocol says **motion-heavy work must be judged on driven video, never sparse frames** — and sparse frames
demonstrably under-sample the baseline's brief per-enemy burst moments. Where dimensions could be compared
fairly, each system had clear wins:

- **Claude Design** — engineering-spec depth champion: exposed parameter tables, layer contracts, Phaser
  integration map scored a perfect 12/12; still the richest artifact to port from.
- **GPT-5.6-sol** — best overall balance: beat grammar readability, visual orthogonality, dual-floor
  readability, true layer-dropping density degradation.
- **Kimi K3** — best single moment: its four-target synchronized settlement burst won the "money shot"
  sub-score in **both** independent blind rounds, matching my own blinded preference.

### The labs (not pictures — instruments)

Each artifact is a self-contained HTML lab: per-beat triggers, 100/80/50/30/0% density degradation, dual
floor readability, tunable parameters, and a scriptable `window.DARKBONE_VFX_LAB` API so the acceptance
harness can drive and record it.

| Open Design × GPT-5.6-sol | Open Design × Kimi K3 | Claude Design (baseline) |
| --- | --- | --- |
| ![SOL stage](images/stage-sol.png) | ![K3 stage](images/stage-k3.png) | ![CD stage](images/stage-cd.png) |

### The money shot: settlement burst

The spec's hardest line: *"the settlement burst must be the strongest visual event on the page."*
K3's take (below) won this sub-score in both blind rounds:

![K3 settlement](images/settlement-k3.png)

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

Two lessons that mattered more than model choice:

1. When I lazily hand-wrote a thinner brief (no orthogonality table), two engines **independently**
   reinvented an already-shipped skill's teal visual identity. With the real handoff, all three stayed
   orthogonal. **Input engineering quality > model choice.**
2. Stills-based judging systematically under-scores mature motion work — we codified "motion is judged on
   driven video with per-candidate parity" as a hard review rule after measuring it.

**Generation is cheap — acceptance is the bottleneck.**

## The skills (in this repo now)

[`skills/`](skills/) contains the working reference implementation, extracted as-is from my game's repo:

- [`open-design-game-ui-handoff`](skills/open-design-game-ui-handoff/) — package standard (mechanics tables,
  orthogonality rules, proof screenshots, budget contracts, the DESIGN.md aspiration cover), UI preservation
  contracts, and the canonical [VFX handoff recipe](skills/open-design-game-ui-handoff/references/vfx-handoff-recipe.md)
- [`open-design-game-ui-concept`](skills/open-design-game-ui-concept/) — craft docs (visual language +
  exemplar), generation control for the Open Design shell, scripted acceptance capture gates
- [`open-design-game-ui-takeover`](skills/open-design-game-ui-takeover/) — completeness audit,
  source-level analysis, fidelity gates, engine port checklist

**Status: reference implementation.** They are hard-wired to my game (palette tokens, surface names,
contract profiles, repo-internal doc links) and to my toolchain (Open Design desktop app, Phaser 4.1).
Generalization into game-agnostic templates is in progress — star/watch if you want that. The structure,
gates, and workflow transfer today; the constants don't yet.

---

### 中文速览

我在业余一个人做一款哥特埃及题材的动作 roguelike（[bonehalls.com](https://bonehalls.com)），美术/特效/UI
全部走 AI 流水线。这个 repo 放了流水线背后的 skill 参考实现（`skills/`，仍绑定我自己的游戏风格，泛化中）。
上面的实验：同一份生产级设计 handoff 原封不动喂给三个 AI 设计系统——Claude Design 是已上线的生产基准
（工程规格外露拿了满分），两个开放管线挑战者盲评 91 / 82，各有单项胜场（K3 的结算爆发两轮盲评都是全场
最佳）。最大的教训与模型无关：**输入的工程质量 > 模型差异；生成不是瓶颈，验收才是。**

---

## License

This project is licensed under **MITNC-1.0 (MIT + NO CLAUDE)**. See [LICENSE](LICENSE).

本项目采用 **MITNC-1.0（MIT + NO CLAUDE）** 许可，详见 [LICENSE](LICENSE)。
