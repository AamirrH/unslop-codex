# unslop

This fork adapts [Damir Sokolovsky’s original Unslop skill](https://github.com/heydamir/unslop) for Codex. Damir ([@heydamir](https://x.com/heydamir)) started the [Unslopping series](https://x.com/heydamir/status/2115063463063998736) on X.

![A vibecoded dashboard unslopping itself, frame by frame](skills/unslop/references/refs/story-dashboard-frames.webp)

unslop is a skill for Claude Code, Codex and Google Antigravity that turns vibecoded, AI-looking UI into a designed interface with its own character. It finds the slop first, the purple gradients, glows, emoji labels, shouty copy and uneven spacing, then sets a direction from your product and fixes the screen pass by pass like a designer doing a redline review. It works in whatever your screen is built with, like Next.js, React, Vue, Svelte, Tailwind or plain HTML and CSS, on dashboards, apps and landing pages, and even on a live site when all you have is a link.

## Install

### Codex

Send this prompt in Codex to install the standalone skill from this fork.

```text
$skill-installer install https://github.com/AamirrH/unslop-codex/tree/main/skills/unslop
```

For a manual install, clone `https://github.com/AamirrH/unslop-codex.git` and copy the entire `skills/unslop` folder, including its scripts and references. Run the copy command from the root of the project you want to work on and set the source path to your clone. For every project, use the commented destination line instead.

**Bash**

```bash
unslop_source='/path/to/unslop-codex/skills/unslop'
unslop_target='.agents/skills'
# unslop_target="$HOME/.agents/skills"
mkdir -p "$unslop_target"
cp -R "$unslop_source" "$unslop_target/"
```

**PowerShell**

```powershell
$unslopSource = 'C:\src\unslop-codex\skills\unslop'
$unslopTarget = '.agents\skills'
# $unslopTarget = Join-Path $HOME '.agents\skills'
New-Item -ItemType Directory -Force -Path $unslopTarget | Out-Null
Copy-Item -LiteralPath $unslopSource -Destination $unslopTarget -Recurse
```

Restart Codex if Unslop does not appear in the skill picker. In the CLI, `/skills` lists available skills.

### Claude Code

For Claude Code, install it as a plugin. Run this in a terminal to get it in every project:

```bash
claude plugin install unslop --marketplace heydamir/unslop
```

On an older Claude Code without `--marketplace`, the same in two steps:

```bash
claude plugin marketplace add heydamir/unslop
claude plugin install unslop@heydamir
```

To get it in a single project only, run the install from that project's root folder, the one you start Claude Code in, and add `--scope local`. To turn it on for everyone who works in the project, add `--scope project` instead and commit `.claude/settings.json`. Each teammate then runs this once in their own copy of the project:

```bash
claude plugin marketplace add heydamir/unslop
claude plugin install unslop@heydamir --scope project
```

Then start a new Claude Code session, or run `/reload-plugins` in one that is already open.

To update, run `claude plugin update unslop@heydamir`, or turn on auto-update for the heydamir marketplace under Marketplaces in `/plugin`.

If you copied unslop into `~/.claude/skills/` or a project's `.claude/skills/` before, delete that copy, or `/unslop` keeps running it instead of the plugin.

### Google Antigravity

For Google Antigravity, copy the skill into your skills folder.

```bash
git clone https://github.com/heydamir/unslop
mkdir -p ~/.gemini/config/skills && cp -r unslop/skills/unslop ~/.gemini/config/skills/
```

For a single project, copy it into `.agents/skills/` inside that project instead.

### Optional preview tools

Install Node.js, Playwright, and Chromium to run the snapshot or story scripts. Install Playwright from the project where you run the skill.

```bash
npm install -D playwright
npx playwright install chromium
```

Story videos also require `ffmpeg` on your `PATH`. Playwright uses its bundled browser unless a supported system browser is detected or you set `CHROME_PATH` to a Chromium executable in the shell. See [.env.example](.env.example) for the optional override. The scripts read the shell environment directly.

## Use

In Codex, type `$unslop` with what you want, or describe the UI polish in your own words. In Claude Code, use `/unslop` or `/unslop:unslop` if another skill has that name.

```text
$unslop this dashboard
$unslop the hero of https://example.com
$unslop my landing page and make a story video
```

Unslop shares the audit and design direction and waits for your feedback. Add “go ahead with the edits” to approve the changes in the same turn. If the screen is already good, the skill suggests a few small refinements.

## What it does

- **Audit.** Lists every sign of slop with where it lives.
- **Direction.** Character, world, the one or two moments that carry the color, and a signature detail, all taken from your product.
- **Passes.** Spacing, color, icons, copy, type, layout, details, visuals and motion, in that order.
- **Visuals.** Uses an available image tool when a hero needs a scene or object and asks before spending credits. Existing product imagery or a coded preview can carry the design when generation is unavailable.
- **Story video.** A square video under 10 seconds of your screen unslopping itself, ready to post. It needs Playwright and ffmpeg.

Try it on the sample screens in [examples](examples).

## Hire the unslopper

Would rather have a designer do it? Damir unslops one key screen in 3 days, built in your stack, at [heydamir.design/unslop](https://heydamir.design/unslop).

## License

[CC BY 4.0](LICENSE). Credit Damir Sokolovsky ([@heydamir](https://x.com/heydamir)) and link to the [original Unslop repository](https://github.com/heydamir/unslop) when sharing or adapting the skill.
