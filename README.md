> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/tech-debt-receipt)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/tech-debt-receipt/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🧾 tech-debt-receipt

**Every TODO, FIXME, hack and lint suppression, aged with git blame and printed as a receipt, plus a payoff plan. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/tech-debt-receipt)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/tech-debt-receipt?style=social)](https://github.com/milad-ahmd/tech-debt-receipt)
![Category](https://img.shields.io/badge/category-Fun%20%26%20Viral-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/tech-debt-receipt/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- tech-debt-receipt
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/tech-debt-receipt /tmp/tech-debt-receipt
mkdir -p ~/.claude/skills && cp -r /tmp/tech-debt-receipt/skills/tech-debt-receipt ~/.claude/skills/
```

**Per project:** copy `skills/tech-debt-receipt` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/tech-debt-receipt/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Print our tech debt as a receipt
Which TODOs and eslint-disables should we fix first?
```

The full workflow, rules and output format are in [`SKILL.md`](skills/tech-debt-receipt/SKILL.md).

## 🔎 Sample output

`debt_receipt.py` is plain Python 3 with no dependencies and only reads the repo. Real output on a small demo repo:

```text
$ python3 debt_receipt.py

==========================================
            TECH DEBT RECEIPT
           debt-demo @ 8b1b3aa
       2026-11-27  4 files scanned
------------------------------------------
1x FIXME                            $75.44
   src/billing.py:2  aged 5y 9m
1x SUPPRESS eslint-disable          $17.85
   src/api.ts:3  aged 3y 5m
1x TODO                             $13.39
   src/api.ts:1  aged 3y 5m
1x SUPPRESS noqa                    $11.45
   src/bank.py:1  aged 1y 10m
1x HACK                             $22.89
   src/bank.py:2  aged 1y 10m
   ticket #412
1x XXX                               $7.05
   src/cache.py:1  aged 25d
------------------------------------------
FIXME      x1                       $75.44
SUPPRESS   x2                       $29.30
HACK       x1                       $22.89
TODO       x1                       $13.39
XXX        x1                        $7.05
------------------------------------------
SUBTOTAL                           $148.07
TICKET DISCOUNT (1 tracked)        -$11.44
TOTAL DEBT                         $136.63
------------------------------------------
oldest: billing.py (5y 9m)
contributors: 1 (names hidden)
price = base x (1 + age in years)
      x (1 + commits in 180d / 10, max 3)
      x 2 if a blanket suppression
      x 0.5 if it links a ticket
base: FIXME/HACK 8, XXX 6, TEMPORARY 5,
      DEPRECATED 4, TODO 3, SUPPRESS 2-6
------------------------------------------
      THANK YOU FOR SHOPPING AT GIT
   NO REFUNDS. INTEREST ACCRUES DAILY.

         ||| ||| || ||| | || ||
==========================================

PAY THESE FIRST
 1. src/billing.py:2  FIXME  $75.44
    why: 5y 9m old; file changed 4 times in 180 days; no ticket
    do:  fix it, or file a ticket and link it in the comment
…
```

`--svg receipt.svg` prints the same receipt as an image, `--json` gives every item, and `--fail-over 500` fails CI when total debt passes a budget. Authors stay hidden unless you pass `--show-authors`.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
