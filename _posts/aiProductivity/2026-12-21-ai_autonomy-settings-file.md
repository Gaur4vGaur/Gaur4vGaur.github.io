---
title: "Your AI Agent's Autonomy Is Set by a Settings File Nobody Reviewed"
description: "Coding agents decide what runs without asking from a config file, and most teams never review it. That file is an access control decision, so it belongs in code review."
tags: ["gen-ai", "ai-agents", "developer-productivity", "software-engineering"]
category: ["ai"]
date: 2026-12-21
permalink: "2026/ai/ai-agent-autonomy-settings-file/"
image:
  path: /assets/blog_assets/img/ai/2026-12-21-ai_autonomy-settings-file/coverImage.png
  width: 800
  height: 500
---

Every time I log into X (Twitter) or LinkedIn, I get the vibe that everything is changing fast. The tools have changed a tremendous amount, and I am exploring these new ways of working. Ask your team who decided the coding agent can run `curl`, or who let it read files outside the repo. You'll probably get a long pause. Someone might say they clicked "allow" once, a while back.

That pause is the whole post, really. How much freedom your coding agent has doesn't come from the model. It comes from a settings file, one allowed action at a time, and I'd bet nobody on your team has ever reviewed it.

## How approvals ended up in a config file

It has been a wild couple of years. A new LLM has been released almost every month. When I first started with AI coding tools, there was nothing to approve. Copilot's autocomplete suggested a line. I pressed tab or ignored it, and that was all. The model never touched my terminal or my filesystem, so there was no decision to make.

Then agent modes arrived in Cursor and VS Code in 2025, and the model could edit files and run commands. The default was to ask before each action. Sensible default, and exhausting within a day. I started writing config files to pre-approve whole categories, because clicking "allow" forty times an hour isn't engineering. I didn't think of it as a design decision at the time. Looking back, that file was probably the most important thing I wrote in that whole period, and I wrote it without realising I was setting an autonomy boundary. Working through this entire period has felt very messy. This chaos has impacted how I work every day.

Andrej Karpathy gave this idea a name in his June 2025 talk at Y Combinator's AI Startup School. He argued that every product should have an [autonomy slider](https://latent.space/p/s3/){:target="_blank"}, running from tab completion through inline edits to an agent working across the whole repo. He framed it as something the user moves in the moment. Most teams don't work that way. Someone sets the slider once, in a file, and it applies to everything after.

Feng, McDonald and Zhang's [Levels of Autonomy for AI Agents](https://arxiv.org/abs/2506.12469){:target="_blank"} goes further. It defines five levels by the role the human plays: operator, collaborator, consultant, approver and observer. Their claim is that an agent's autonomy "can be treated as a deliberate design decision". I agree with that. But notice the wording: *can be* treated as one. Most teams don't treat it as anything. Getting there requires adapting to this changing landscape pretty much on a monthly basis.

## The rubber stamp is the real failure mode

I was reading [Anthropic's research post](https://www.anthropic.com/research/claude-code-auto-mode){:target="_blank"} where they published the numbers to quantify it. The team says manual approval prompts "sit in the middle, and in practice users accept 93% of them anyway." I learnt a new term from that research: *approval fatigue*, "where people stop paying close attention to what they're approving."

So the vendor is telling you the approval step is mostly reflex. The same write-up lays out the two ways out. A sandbox is "safe but high-maintenance: each new capability needs configuring." Skipping permissions is "zero-maintenance but offers no protection." Teams end up in the middle with an allowlist, and that middle is where the risk sits.

I got there myself. I was using Claude Code to look into a production issue in our application that I got during the ELS period. It kept asking permission to read files and run commands. I kept pressing "Yes" and didn't stop to check what I was agreeing to. Only later did I realise the permission wasn't limited to the Java files I was actually working on. I only wanted it to check the files that appeared in the Splunk logs. However, Claude could now reach YAML configuration files, which were stored in a separate repository, holding environment-specific settings. It was trying to work out the flow based on my prompt.

I noticed it when I was reading logs that Claude prints out. I suddenly paused to wonder why Claude was looking into something irrelevant. My first reaction was that it was burning my tokens and context, and only after a few moments did I realise it was also a security issue. Nothing bad happened. But I had widened the assistant's access to save a few clicks, and I only found out afterwards. I narrowed down my permissions to what it should be.

## The settings file is an access policy

I argue to look at the file differently. It reads like a personal preference, but it answers the same question an IAM policy answers: which actions can run without a human in the loop? That makes it an access policy, and it should get the review an access policy gets. AI makes the many meta lessons we have accumulated over the years even more valuable.

A team must own the file. Claude Code reads a project settings file that normally gets committed to the repository, plus a personal local file, `.claude/settings.local.json`. The committed file can go through pull request review. The local one is where approvals pile up: each "Yes, and don't ask again" adds an allow rule, and git ignores the file, so it never shows up in a diff. The simplest way to see what it allows is `/permissions`, which lists each rule with the settings file it came from. On Windows, that file sits in the folder you started Claude Code from, so check there, not only at the repository root.

If one line lets an agent push to a shared branch, whoever approves that line should know what it allows. A diff that widens what the agent can do deserves the same scrutiny as a change to a firewall rule.

Then the default. Keep the allowlist short and explicit. Anything not on it should ask, and anything sensitive should be refused outright.

I am old schools about this. Reviewing the committed file isn't the same as knowing what the agent can do. The effective policy also includes your local settings and any managed settings your organization deploys. You want to test it: put a dummy config file in a sibling directory, add a deny rule that covers it, and check the read is refused. Also check that a fixture inside the repo still reads without a prompt. That turns the YAML incident into a check you can rerun whenever the settings change, without touching real config.

## Reversibility is the test I use

When I review one of these files, I try to pause on each action to check: can the agent undo it, can the team undo it, or can it not be undone at all?

Reading code, running tests and editing files on a local branch can run without fuss. If the agent makes a mess there, I can easily clean it up. Anything that leaves the machine or touches shared state is different. `curl`, package installs, resetting a branch or pushing one: these should ask every time, because cleaning them up costs real effort. Then there are the things that should be denied by default. SSH keys, cloud credential files, system folders, anything that changes access controls or deploys to an environment. Nobody should approve those mid-task on autopilot. I would like a team discussion if any of those are set to auto-approve, with a wiki page that gives a clear explanation and the risks involved.

Every project is different and a lot of it also depends on the maturity of your platform, so your list will differ from mine. The principle shouldn't. The less reversible the action, the less it should depend on a reflex.

## Read the diff anyway

For anything goal-driven, I review the plan first and the diff afterwards, the same way I'd review a junior engineer's pull request. The agent may have asked for ten approvals, and I may have clicked through all ten without reading. That doesn't remove the need for review. The diff ships under the team's name, so somebody has to read it.

Autonomy is a decision, and right now most teams make it in a file that nobody reads. Find that file in your repo today. Check who last changed it, and look at what it lets the agent run without asking.
