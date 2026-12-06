---
title: "The Dead Sea Effect in the Age of Agents"
date: 2026-12-06
image: https://codepi.xyz/assets/img/the-dead-sea-effect-in-the-age-of-agents.jpg
comments: false
---

The Dead Sea takes in fresh water from the Jordan River and loses it only one way: evaporation. The water leaves and the salt stays. Over thousands of years the salt has built up until almost nothing can live in it.

In 2008 Bruce F. Webster used that image to describe something he kept seeing in large IT organizations. He called it **the Dead Sea effect**: talent flows in, the best people evaporate, and the organization slowly fills with what's left.

I reread the post this week, and it holds up better now than it did when it was written. Agents write most of the code now. Teams are getting much smaller. A growing number of companies have stopped hiring people who only write code. They want builders who can pick a product worth making, build it with agents, get it to customers, and learn from what comes back. That shift should make the Dead Sea effect disappear. I think it makes it stronger.

## The original argument

Webster's claim was simple. You'd expect a company's engineers to be about as good as the people it hires. In his experience they weren't, because people don't leave at random.

> "The more talented and effective IT engineers are the ones most likely to leave — to evaporate, if you will."

The best engineers leave first for two reasons. They have the **least tolerance** for the everyday stupidities of a large organization, and they have the **most options** elsewhere. What stays behind is what Webster called the **residue**. These people are grateful for the job, ask little of management, and would struggle to find work somewhere else. Over time they become the only people who understand the critical old systems, and they take on the work nobody else wants. That makes them very hard to let go.

Then the loop closes. A weaker shop has a harder time hiring and keeping good people, so it gets weaker still. Eventually the only strong people it can attract are juniors, and they leave as soon as they figure out where they are.

<figure class="dg-figure">
<style>
.dg-figure { margin: var(--s-5, 48px) 0; }
.dg-figure .dg-scroll { overflow-x: auto; }
.dg-figure svg { display: block; width: 100%; min-width: 600px; height: auto; }
.dg-figure figcaption { margin-top: var(--s-3, 16px); font-family: var(--font-sans); font-size: 0.8125rem; line-height: 1.5; color: var(--text-muted); }
.dg-ds .ds-box { fill: var(--bg-elev, #f2f0eb); stroke: var(--text-faint, #a3a3a3); stroke-width: 1; }
.dg-ds .ds-box.is-key { stroke: var(--accent, #b8472a); stroke-width: 1.5; }
.dg-ds .ds-name { fill: var(--text, #1a1a1a); font: 600 14px var(--font-sans); text-anchor: middle; }
.dg-ds .ds-name.is-key { fill: var(--accent, #b8472a); }
.dg-ds .ds-sub { fill: var(--text-muted, #6b6b6b); font: 400 11.5px var(--font-sans); text-anchor: middle; }
.dg-ds .ds-edge { fill: none; stroke: var(--text-muted, #6b6b6b); stroke-width: 1.25; }
.dg-ds .ds-label { fill: var(--text-muted, #6b6b6b); font: 400 11.5px var(--font-sans); }
.dg-ds .ds-label.is-mid { text-anchor: middle; }
.dg-ds .ds-note { fill: var(--accent, #b8472a); font: 400 12px var(--font-sans); text-anchor: middle; }
.dg-ds .ds-head { fill: var(--text-muted, #6b6b6b); }
</style>
<div class="dg-scroll">
<svg class="dg-ds" viewBox="0 0 760 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="ds-loop-title ds-loop-desc">
<title id="ds-loop-title">The Dead Sea effect as a loop</title>
<desc id="ds-loop-desc">Talent is hired in. The best leave first because they have the most options and the least patience. The residue entrenches on critical systems. The shop gets worse, which weakens the next round of hiring. Agents widen the exit because going solo is now realistic.</desc>
<defs>
<marker id="ds-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ds-head" d="M0 0 L10 5 L0 10 z"/></marker>
</defs>
<!-- Top row. -->
<rect class="ds-box" x="40" y="40" width="200" height="60" rx="6"/>
<text class="ds-name" x="140" y="66">Talent flows in</text><text class="ds-sub" x="140" y="84">hired from the market</text>
<rect class="ds-box is-key" x="520" y="40" width="200" height="60" rx="6"/>
<text class="ds-name is-key" x="620" y="66">The best evaporate</text><text class="ds-sub" x="620" y="84">most options, least patience</text>
<!-- Bottom row. -->
<rect class="ds-box" x="520" y="200" width="200" height="60" rx="6"/>
<text class="ds-name" x="620" y="226">The residue entrenches</text><text class="ds-sub" x="620" y="244">owns what nobody else will touch</text>
<rect class="ds-box" x="40" y="200" width="200" height="60" rx="6"/>
<text class="ds-name" x="140" y="226">The shop gets worse</text><text class="ds-sub" x="140" y="244">harder to hire and keep</text>
<!-- Loop, clockwise. -->
<line class="ds-edge" x1="240" y1="70" x2="518" y2="70" marker-end="url(#ds-arrow)"/>
<text class="ds-label is-mid" x="379" y="60">time passes</text>
<line class="ds-edge" x1="620" y1="100" x2="620" y2="198" marker-end="url(#ds-arrow)"/>
<text class="ds-label" x="628" y="153">what's left</text>
<line class="ds-edge" x1="520" y1="230" x2="242" y2="230" marker-end="url(#ds-arrow)"/>
<text class="ds-label is-mid" x="381" y="220">the bar drops</text>
<line class="ds-edge" x1="140" y1="200" x2="140" y2="102" marker-end="url(#ds-arrow)"/>
<text class="ds-label" x="148" y="153">weaker inflow</text>
<!-- The 2026 twist. -->
<text class="ds-note" x="380" y="140">2026: agents make going solo realistic,</text>
<text class="ds-note" x="380" y="158">so the exit for the best gets wider</text>
</svg>
</div>
<figcaption>Webster's loop has no brake. Every time around, the people with the most options are the first to leave.</figcaption>
</figure>

Webster was careful to separate this from the **Peter Principle**, where people get promoted until they reach a job they can't do. That's about who rises. The Dead Sea effect is about who leaves. In practice the two feed each other. In many companies the only way to get a raise is to become a manager, so a strong engineer has two choices. They can move up and become a mediocre manager, or stay technical, stop growing, and leave. Either way the team loses its best engineer.

<figure class="dg-figure">
<style>
.dg-figure { margin: var(--s-5, 48px) 0; }
.dg-figure .dg-scroll { overflow-x: auto; }
.dg-figure svg { display: block; width: 100%; min-width: 600px; height: auto; }
.dg-figure figcaption { margin-top: var(--s-3, 16px); font-family: var(--font-sans); font-size: 0.8125rem; line-height: 1.5; color: var(--text-muted); }
.dgx .box { fill: var(--bg-elev, #f2f0eb); stroke: var(--text-faint, #a3a3a3); stroke-width: 1; }
.dgx .box.key { fill: color-mix(in srgb, var(--accent, #b8472a) 9%, var(--bg, #fbfaf7)); stroke: var(--accent, #b8472a); stroke-width: 1.5; }
.dgx .box.gap { fill: none; stroke: var(--text-muted, #6b6b6b); stroke-dasharray: 4 3; }
.dgx .nm { fill: var(--text, #1a1a1a); font: 600 16px var(--font-sans); text-anchor: middle; }
.dgx .nm.key { fill: var(--accent, #b8472a); }
.dgx .sb { fill: var(--text-muted, #6b6b6b); font: 400 12px var(--font-sans); text-anchor: middle; }
.dgx .edge { fill: none; stroke: var(--text-muted, #6b6b6b); stroke-width: 1.25; }
.dgx .edge.key { stroke: var(--accent, #b8472a); stroke-width: 1.5; }
.dgx .axis { fill: none; stroke: var(--text, #1a1a1a); stroke-width: 1; }
.dgx .mask { fill: var(--bg, #fbfaf7); }
.dgx .lb { fill: var(--text-muted, #6b6b6b); font: 400 12px var(--font-sans); }
.dgx .lb.key { fill: var(--accent, #b8472a); }
.dgx .mid { text-anchor: middle; }
.dgx .end { text-anchor: end; }
.dgx .ax { fill: var(--text, #1a1a1a); font: 400 12px var(--font-mono); letter-spacing: 0.16em; }
.dgx .tag { fill: var(--text-muted, #6b6b6b); font: 400 12px var(--font-mono); letter-spacing: 0.12em; }
.dgx .tag.key { fill: var(--accent, #b8472a); }
.dgx .it { fill: var(--text, #1a1a1a); font: 600 12px var(--font-sans); }
.dgx .it.key { fill: var(--accent, #b8472a); }
.dgx .dot { fill: var(--text, #1a1a1a); }
.dgx .dot.key { fill: var(--accent, #b8472a); }
.dgx .head { fill: var(--text-muted, #6b6b6b); }
.dgx .head.key { fill: var(--accent, #b8472a); }
.dgx .head.ink { fill: var(--text, #1a1a1a); }
</style>
<div class="dg-scroll">
<svg class="dgx" viewBox="0 0 760 452" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="dg-exits-en-title dg-exits-en-desc"><title id="dg-exits-en-title">Two exits, and a third</title><desc id="dg-exits-en-desc">A strong engineer who wants to grow faces a choice. Management turns them into a weak manager, the Peter Principle. Staying technical with no track stalls their pay until they leave, the Dead Sea effect. A builder track lets them grow without managing, so they stay.</desc><defs><marker id="dg-exits-en-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="head" d="M0 0 L10 5 L0 10 z"/></marker><marker id="dg-exits-en-k" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="head key" d="M0 0 L10 5 L0 10 z"/></marker><marker id="dg-exits-en-i" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="head ink" d="M0 0 L10 5 L0 10 z"/></marker></defs><path class="edge" d="M380 80 V118" marker-end="url(#dg-exits-en-a)"/><path class="edge" d="M260 176 H148 Q140 176 140 184 V266" marker-end="url(#dg-exits-en-a)"/><path class="edge" d="M500 176 H612 Q620 176 620 184 V266" marker-end="url(#dg-exits-en-a)"/><path class="edge key" d="M380 232 V266" marker-end="url(#dg-exits-en-k)"/><path class="edge" d="M140 324 V370" marker-end="url(#dg-exits-en-a)"/><path class="edge key" d="M380 324 V370" marker-end="url(#dg-exits-en-k)"/><path class="edge" d="M620 324 V370" marker-end="url(#dg-exits-en-a)"/><rect class="mask" x="160" y="152" width="80" height="16" rx="2"/><text class="lb mid" x="200" y="164">management</text><rect class="mask" x="526" y="152" width="68" height="16" rx="2"/><text class="lb mid" x="560" y="164">no track</text><rect class="mask" x="388" y="242" width="100" height="16" rx="2"/><text class="lb key" x="392" y="254">builder track</text><rect class="box " x="280" y="24" width="200" height="56" rx="28"/><text class="nm " x="380" y="50">Strong engineer</text><text class="sb" x="380" y="68">wants to grow</text><path class="box" d="M380 120 L500 176 L380 232 L260 176 Z"/><text class="nm" x="380" y="182">Which way up?</text><rect class="box " x="40" y="268" width="200" height="56" rx="6"/><text class="nm " x="140" y="294">Becomes a manager</text><text class="sb" x="140" y="312">a different job entirely</text><rect class="box key" x="280" y="268" width="200" height="56" rx="6"/><text class="nm key" x="380" y="294">Builder track</text><text class="sb" x="380" y="312">grows without managing</text><rect class="box " x="520" y="268" width="200" height="56" rx="6"/><text class="nm " x="620" y="294">Stays technical</text><text class="sb" x="620" y="312">pay and title stall</text><rect class="box " x="40" y="372" width="200" height="56" rx="28"/><text class="nm " x="140" y="398">Weak manager</text><text class="sb" x="140" y="416">Peter Principle</text><rect class="box key" x="280" y="372" width="200" height="56" rx="28"/><text class="nm key" x="380" y="398">Stays and grows</text><text class="sb" x="380" y="416">the team keeps its best</text><rect class="box " x="520" y="372" width="200" height="56" rx="28"/><text class="nm " x="620" y="398">Leaves</text><text class="sb" x="620" y="416">Dead Sea effect</text></svg>
</div>
<figcaption>Without a technical track, both usual paths cost the team its best engineer. The third branch is the one Webster proposed in 2008.</figcaption>
</figure>

## The causes he named

Webster put most of the blame on leadership, and he named four habits:

- **The "interchangeable code monkey" mindset.** Treating engineers as identical parts, when in software one strong person can outproduce several average ones and one weak person can create months of cleanup.
- **Empire-building.** Managers measure their status by headcount, so teams grow past what the work needs. In an earlier article, Webster and Ruby Raley wrote that firms "often have too many IT engineers rather than too few."
- **Hero culture.** The person who stays up all night to rescue a late project gets the praise. The person whose project never needed rescuing gets nothing.
- **Broken hiring.** CVs get filtered by keywords, and interviewers can't tell a strong candidate from a weak one.

That earlier article was *The Longest Yard*, published in Cutter IT Journal in 2006, two years before the Dead Sea post. It proposed running an IT organization like an American football team. The head coach builds the roster and decides who stays. The quarterback is the chief architect who keeps the design coherent. Specialist coaches are senior mentors. There's a written playbook and a salary cap on team size. And the defense, QA, gets the same resources as the offense. They went as far as saying many IT shops would improve by *"doubling their QA staff and halving their development staff."*

## What changed: code got cheap

Eighteen years later, the inflow side of Webster's sea looks very different.

- **AI-native companies run on very small teams.** Cursor is the example everyone cites: a few hundred people and around $2B in annualized revenue by early 2026. A 2026 working paper by Kim and Koning (INSEAD and Harvard Business School) found that AI-native startups are about half a seniority level flatter than their peers.
- **Big companies made it policy.** Shopify's CEO told teams in 2025 that before asking for headcount, they had to show why AI couldn't do the job. Duolingo said it would weigh whether AI could do the work when hiring, including for contractors.
- **The product trio is collapsing into one role.** Some companies run with few or no dedicated PMs; Linear and PostHog are the names usually cited. Atlassian experimented with squads where PMs and designers worked as "AI builders" with no separate titles.

I feel this in my own side projects. Agents write almost all of the code now. My hours go into deciding what's worth making, judging whether the output is good, and getting it in front of people. I [wrote before](https://codepi.xyz/posts/code-got-cheap-understanding-didnt/) that code got cheap but understanding didn't. The same is true of judgment.

So the industry is shedding engineers who only wrote code and keeping builders who can run the whole loop. On paper, that should break the Dead Sea effect. If code monkeys are gone, the "code monkey mindset" has nothing left to act on.

## Why the effect gets stronger

**Small teams magnify every person.** On a team of 50, one weak engineer gets diluted. On a team of five, they're a fifth of your capacity.

**The best builders have the widest exit in history.** In 2008 a great engineer who quit needed another employer. In 2026, someone who can find a product, build it with agents, and sell it can simply start their own company. That's the exact skill set companies are now selecting for. **The people you kept after the cuts are precisely the ones who need you least.**

**The residue has a new shape.** It's no longer the person nobody else could replace on a COBOL system. It's the person who can operate agents competently but can't tell you which product is worth building. They ship a lot, and nobody can quite say what any of it is for.

**Morale is the new attrition risk.** When Duolingo announced its AI-first policy, the backlash was loud enough that the CEO posted a clarification three weeks later. Inside any company that has just been through cuts, the people most likely to read "AI-first" as "you're next" and start interviewing are the ones with options.

The old diseases didn't go away. They changed names:

| 2008 | 2026 |
|---|---|
| Interchangeable code monkeys | Interchangeable agent operators: "anyone with Claude can do it," when the gap in judgment is bigger than the gap in coding ever was |
| Hero culture | Rewarding the flashy demo and the viral launch over the product that sells steadily and rarely comes back |
| Empire-building | Measuring by SKU count, concept count, or agents running in parallel instead of margin per product line |
| Broken hiring | Interviewing for algorithms when the job is product judgment |
| Peter Principle | Pulling the best builder up to manage other builders, when their value is in building |

## Hardware is the stress test

AI made software and concepts almost free. It didn't make molds, components, inventory, certification, shipping, or returns any cheaper. That's why AI hardware makes the clearest case study.

- **Rabbit R1** had a striking design and around 100,000 preorders, then shipped to harsh reviews. Hype got the orders, but it couldn't keep the customers.
- **Humane's AI Pin** was a general-purpose device with a polished demo and terrible reviews. In February 2025 HP bought the company's assets for $116M, and the Pin was shut down. That's hero culture at the scale of a whole product.
- **Friend**, the AI pendant, had a team of about eight engineers juggling manufacturing and web development at the same time, and it shipped late. A seven-figure subway ad campaign in New York got it attention, and most of that attention was hostile.
- **Plaud** is the clearest success. It makes a note-taking recorder that does one thing: capture a conversation, transcribe it, and summarize it.

<figure class="dg-figure">
<style>
.dg-figure { margin: var(--s-5, 48px) 0; }
.dg-figure .dg-scroll { overflow-x: auto; }
.dg-figure svg { display: block; width: 100%; min-width: 600px; height: auto; }
.dg-figure figcaption { margin-top: var(--s-3, 16px); font-family: var(--font-sans); font-size: 0.8125rem; line-height: 1.5; color: var(--text-muted); }
.dgx .box { fill: var(--bg-elev, #f2f0eb); stroke: var(--text-faint, #a3a3a3); stroke-width: 1; }
.dgx .box.key { fill: color-mix(in srgb, var(--accent, #b8472a) 9%, var(--bg, #fbfaf7)); stroke: var(--accent, #b8472a); stroke-width: 1.5; }
.dgx .box.gap { fill: none; stroke: var(--text-muted, #6b6b6b); stroke-dasharray: 4 3; }
.dgx .nm { fill: var(--text, #1a1a1a); font: 600 16px var(--font-sans); text-anchor: middle; }
.dgx .nm.key { fill: var(--accent, #b8472a); }
.dgx .sb { fill: var(--text-muted, #6b6b6b); font: 400 12px var(--font-sans); text-anchor: middle; }
.dgx .edge { fill: none; stroke: var(--text-muted, #6b6b6b); stroke-width: 1.25; }
.dgx .edge.key { stroke: var(--accent, #b8472a); stroke-width: 1.5; }
.dgx .axis { fill: none; stroke: var(--text, #1a1a1a); stroke-width: 1; }
.dgx .mask { fill: var(--bg, #fbfaf7); }
.dgx .lb { fill: var(--text-muted, #6b6b6b); font: 400 12px var(--font-sans); }
.dgx .lb.key { fill: var(--accent, #b8472a); }
.dgx .mid { text-anchor: middle; }
.dgx .end { text-anchor: end; }
.dgx .ax { fill: var(--text, #1a1a1a); font: 400 12px var(--font-mono); letter-spacing: 0.16em; }
.dgx .tag { fill: var(--text-muted, #6b6b6b); font: 400 12px var(--font-mono); letter-spacing: 0.12em; }
.dgx .tag.key { fill: var(--accent, #b8472a); }
.dgx .it { fill: var(--text, #1a1a1a); font: 600 12px var(--font-sans); }
.dgx .it.key { fill: var(--accent, #b8472a); }
.dgx .dot { fill: var(--text, #1a1a1a); }
.dgx .dot.key { fill: var(--accent, #b8472a); }
.dgx .head { fill: var(--text-muted, #6b6b6b); }
.dgx .head.key { fill: var(--accent, #b8472a); }
.dgx .head.ink { fill: var(--text, #1a1a1a); }
</style>
<div class="dg-scroll">
<svg class="dgx" viewBox="0 0 760 420" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="dg-hw-en-title dg-hw-en-desc"><title id="dg-hw-en-title">AI hardware: narrow and product-led wins</title><desc id="dg-hw-en-desc">Four AI hardware products placed by how general-purpose they are and whether they were led by product or by hype. Plaud is narrow and product-led and sells; Friend, Rabbit R1 and Humane AI Pin sit on the hype-led side, with Humane the most general and shut down.</desc><defs><marker id="dg-hw-en-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="head" d="M0 0 L10 5 L0 10 z"/></marker><marker id="dg-hw-en-k" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="head key" d="M0 0 L10 5 L0 10 z"/></marker><marker id="dg-hw-en-i" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="head ink" d="M0 0 L10 5 L0 10 z"/></marker></defs><path class="axis" d="M60 220 H680" marker-end="url(#dg-hw-en-i)"/><path class="axis" d="M380 412 V36" marker-end="url(#dg-hw-en-i)"/><text class="ax end" x="680" y="204">GENERAL</text><text class="ax mid" x="380" y="20">PRODUCT</text><text class="tag key end" x="364" y="56">WHERE BUYERS ARE</text><text class="tag end" x="364" y="396">HYPE-LED</text><circle class="dot key" cx="136" cy="96" r="5"/><text class="it key" x="148" y="100">Plaud</text><text class="lb" x="148" y="116">one job, sells</text><circle class="dot " cx="184" cy="300" r="5"/><text class="it " x="196" y="304">Friend</text><text class="lb" x="196" y="320">late, ad backlash</text><circle class="dot " cx="456" cy="280" r="5"/><text class="it " x="468" y="284">Rabbit R1</text><text class="lb" x="468" y="300">~100k preorders, harsh reviews</text><circle class="dot " cx="632" cy="352" r="5"/><text class="it  end" x="620" y="356">Humane AI Pin</text><text class="lb end" x="620" y="372">shut down in 2025</text></svg>
</div>
<figcaption>Positions are editorial judgment from the coverage, not data. Up means led by the product, down means led by hype; right means more general-purpose.</figcaption>
</figure>

The pattern across the coverage is consistent. **Narrow devices that solve one real pain find buyers. General-purpose AI gadgets mostly don't.** For a small team, the lesson from Friend matters just as much: a handful of builders doing everything can get spread too thin.

Hardware also brings back Webster's point about defense. A software bug costs a patch. A hardware defect that ships costs a recall. In a builder team, QA is not overhead.

## The builder's job

Strip away the titles and the job that's left has five parts, and agents cover only one of them well.

- **Choosing what to build.** This is the hardest part and the one that compounds most. A builder who picks one narrow, real pain beats one who ships ten general ideas fast. Building faster with agents doesn't help if the direction is wrong; you just reach the wrong place sooner.
- **Building with agents.** This part is absorbed fastest. It still needs skill, but the skill is in specifying, reviewing, and testing, not in typing.
- **Judging the output.** Knowing when a render looks cheap, when a prototype will break in a customer's hands, when a feature is clever but unwanted. Agents can help score things. They can't own the call.
- **Distribution and feedback.** Working with whoever sells the product, reading what the community says, and turning complaints into the next version. I've [argued before](https://codepi.xyz/posts/build-it-and-they-will-come-is-a-lie/) that distribution is a second product, not a side effect of the first.
- **Owning what already shipped.** Updates, fixes, support. It's the least glamorous part of the job and the one most likely to be dropped.

The skills that compound are the first, third and fourth. Those are the ones to grow, and to pay for.

<figure class="dg-figure">
<style>
.dg-figure { margin: var(--s-5, 48px) 0; }
.dg-figure .dg-scroll { overflow-x: auto; }
.dg-figure svg { display: block; width: 100%; min-width: 600px; height: auto; }
.dg-figure figcaption { margin-top: var(--s-3, 16px); font-family: var(--font-sans); font-size: 0.8125rem; line-height: 1.5; color: var(--text-muted); }
.dgx .box { fill: var(--bg-elev, #f2f0eb); stroke: var(--text-faint, #a3a3a3); stroke-width: 1; }
.dgx .box.key { fill: color-mix(in srgb, var(--accent, #b8472a) 9%, var(--bg, #fbfaf7)); stroke: var(--accent, #b8472a); stroke-width: 1.5; }
.dgx .box.gap { fill: none; stroke: var(--text-muted, #6b6b6b); stroke-dasharray: 4 3; }
.dgx .nm { fill: var(--text, #1a1a1a); font: 600 16px var(--font-sans); text-anchor: middle; }
.dgx .nm.key { fill: var(--accent, #b8472a); }
.dgx .sb { fill: var(--text-muted, #6b6b6b); font: 400 12px var(--font-sans); text-anchor: middle; }
.dgx .edge { fill: none; stroke: var(--text-muted, #6b6b6b); stroke-width: 1.25; }
.dgx .edge.key { stroke: var(--accent, #b8472a); stroke-width: 1.5; }
.dgx .axis { fill: none; stroke: var(--text, #1a1a1a); stroke-width: 1; }
.dgx .mask { fill: var(--bg, #fbfaf7); }
.dgx .lb { fill: var(--text-muted, #6b6b6b); font: 400 12px var(--font-sans); }
.dgx .lb.key { fill: var(--accent, #b8472a); }
.dgx .mid { text-anchor: middle; }
.dgx .end { text-anchor: end; }
.dgx .ax { fill: var(--text, #1a1a1a); font: 400 12px var(--font-mono); letter-spacing: 0.16em; }
.dgx .tag { fill: var(--text-muted, #6b6b6b); font: 400 12px var(--font-mono); letter-spacing: 0.12em; }
.dgx .tag.key { fill: var(--accent, #b8472a); }
.dgx .it { fill: var(--text, #1a1a1a); font: 600 12px var(--font-sans); }
.dgx .it.key { fill: var(--accent, #b8472a); }
.dgx .dot { fill: var(--text, #1a1a1a); }
.dgx .dot.key { fill: var(--accent, #b8472a); }
.dgx .head { fill: var(--text-muted, #6b6b6b); }
.dgx .head.key { fill: var(--accent, #b8472a); }
.dgx .head.ink { fill: var(--text, #1a1a1a); }
</style>
<div class="dg-scroll">
<svg class="dgx" viewBox="0 0 760 420" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="dg-quad-en-title dg-quad-en-desc"><title id="dg-quad-en-title">The builder&#x27;s job on two axes</title><desc id="dg-quad-en-desc">Five parts of the builder&#x27;s job placed by how much agents absorb them and how much they compound. Choosing what to build, judging output and distribution compound and resist automation; building with agents is absorbed fastest; owning what shipped compounds little but cannot be dropped.</desc><defs><marker id="dg-quad-en-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="head" d="M0 0 L10 5 L0 10 z"/></marker><marker id="dg-quad-en-k" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="head key" d="M0 0 L10 5 L0 10 z"/></marker><marker id="dg-quad-en-i" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="head ink" d="M0 0 L10 5 L0 10 z"/></marker></defs><path class="axis" d="M60 220 H680" marker-end="url(#dg-quad-en-i)"/><path class="axis" d="M380 412 V36" marker-end="url(#dg-quad-en-i)"/><text class="ax end" x="680" y="204">AUTOMATED</text><text class="ax mid" x="380" y="20">COMPOUNDS</text><text class="tag key end" x="364" y="56">GROW THIS</text><text class="tag" x="396" y="396">HAND TO AGENTS</text><text class="tag end" x="364" y="396">DON&#x27;T DROP IT</text><circle class="dot key" cx="104" cy="72" r="5"/><text class="it key" x="116" y="76">Choosing what to build</text><circle class="dot " cx="224" cy="124" r="5"/><text class="it " x="236" y="128">Judging the output</text><circle class="dot " cx="128" cy="176" r="5"/><text class="it " x="140" y="180">Distribution + feedback</text><circle class="dot " cx="128" cy="300" r="5"/><text class="it " x="140" y="304">Owning what shipped</text><circle class="dot " cx="512" cy="316" r="5"/><text class="it " x="524" y="320">Building with agents</text></svg>
</div>
<figcaption>Placement is my judgment, not a measurement. The top-left corner is where to spend your learning, and where a company should spend its pay.</figcaption>
</figure>

## The sports team, updated

If I were mapping *The Longest Yard* onto a small builder team today, it would look like this:

- **Head coach:** the person who decides which product lines get investment and has the nerve to kill the ones that don't sell.
- **Quarterback:** someone who owns the shared platform (the board, the firmware, the AI stack, the manufacturing process) so each builder isn't starting from zero.
- **Defense:** real validation before anything is produced in volume, treated with the same respect as building.
- **Salary cap:** few people, all of them strong. Pay builders on the results of their own product line, so the best ones don't have to leave to capture the value they create.
- **A builder ladder:** a way to grow in pay and standing without becoming a manager. Webster proposed a parallel technical track in a 2008 follow-up post. Many companies now call it an IC track.
- **Someone owns maintenance.** Firmware updates, spare parts, support for customers who already bought. If only new launches get rewarded, maintenance falls to whoever nobody is watching, and that's how the residue starts.

<figure class="dg-figure">
<style>
.dg-figure { margin: var(--s-5, 48px) 0; }
.dg-figure .dg-scroll { overflow-x: auto; }
.dg-figure svg { display: block; width: 100%; min-width: 600px; height: auto; }
.dg-figure figcaption { margin-top: var(--s-3, 16px); font-family: var(--font-sans); font-size: 0.8125rem; line-height: 1.5; color: var(--text-muted); }
.dgx .box { fill: var(--bg-elev, #f2f0eb); stroke: var(--text-faint, #a3a3a3); stroke-width: 1; }
.dgx .box.key { fill: color-mix(in srgb, var(--accent, #b8472a) 9%, var(--bg, #fbfaf7)); stroke: var(--accent, #b8472a); stroke-width: 1.5; }
.dgx .box.gap { fill: none; stroke: var(--text-muted, #6b6b6b); stroke-dasharray: 4 3; }
.dgx .nm { fill: var(--text, #1a1a1a); font: 600 16px var(--font-sans); text-anchor: middle; }
.dgx .nm.key { fill: var(--accent, #b8472a); }
.dgx .sb { fill: var(--text-muted, #6b6b6b); font: 400 12px var(--font-sans); text-anchor: middle; }
.dgx .edge { fill: none; stroke: var(--text-muted, #6b6b6b); stroke-width: 1.25; }
.dgx .edge.key { stroke: var(--accent, #b8472a); stroke-width: 1.5; }
.dgx .axis { fill: none; stroke: var(--text, #1a1a1a); stroke-width: 1; }
.dgx .mask { fill: var(--bg, #fbfaf7); }
.dgx .lb { fill: var(--text-muted, #6b6b6b); font: 400 12px var(--font-sans); }
.dgx .lb.key { fill: var(--accent, #b8472a); }
.dgx .mid { text-anchor: middle; }
.dgx .end { text-anchor: end; }
.dgx .ax { fill: var(--text, #1a1a1a); font: 400 12px var(--font-mono); letter-spacing: 0.16em; }
.dgx .tag { fill: var(--text-muted, #6b6b6b); font: 400 12px var(--font-mono); letter-spacing: 0.12em; }
.dgx .tag.key { fill: var(--accent, #b8472a); }
.dgx .it { fill: var(--text, #1a1a1a); font: 600 12px var(--font-sans); }
.dgx .it.key { fill: var(--accent, #b8472a); }
.dgx .dot { fill: var(--text, #1a1a1a); }
.dgx .dot.key { fill: var(--accent, #b8472a); }
.dgx .head { fill: var(--text-muted, #6b6b6b); }
.dgx .head.key { fill: var(--accent, #b8472a); }
.dgx .head.ink { fill: var(--text, #1a1a1a); }
</style>
<div class="dg-scroll">
<svg class="dgx" viewBox="0 0 760 340" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="dg-org-en-title dg-org-en-desc"><title id="dg-org-en-title">The sports team, updated for a builder team</title><desc id="dg-org-en-desc">Org chart of a small builder team: a head coach over a quarterback who owns the shared platform, a builders pod with one builder per product line, a QA defense, and a maintenance owner that is often missing. The front office, marketing, trades orders and feedback with the product lines.</desc><defs><marker id="dg-org-en-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="head" d="M0 0 L10 5 L0 10 z"/></marker><marker id="dg-org-en-k" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="head key" d="M0 0 L10 5 L0 10 z"/></marker><marker id="dg-org-en-i" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="head ink" d="M0 0 L10 5 L0 10 z"/></marker></defs><path class="edge" d="M380 80 V112"/><path class="edge" d="M104 112 H656"/><path class="edge" d="M104 112 V138" marker-end="url(#dg-org-en-a)"/><path class="edge" d="M288 112 V138" marker-end="url(#dg-org-en-a)"/><path class="edge" d="M472 112 V138" marker-end="url(#dg-org-en-a)"/><path class="edge" d="M656 112 V138" marker-end="url(#dg-org-en-a)"/><path class="edge" d="M288 196 V228"/><path class="edge" d="M160 228 H416"/><path class="edge" d="M160 228 V258" marker-end="url(#dg-org-en-a)"/><path class="edge" d="M288 228 V258" marker-end="url(#dg-org-en-a)"/><path class="edge" d="M416 228 V258" marker-end="url(#dg-org-en-a)"/><path class="edge" d="M474 288 H558" marker-start="url(#dg-org-en-a)" marker-end="url(#dg-org-en-a)"/><rect class="mask" x="482" y="264" width="68" height="16" rx="2"/><text class="lb mid" x="516" y="276">feedback</text><rect class="box key" x="280" y="24" width="200" height="56" rx="6"/><text class="nm key" x="380" y="50">Head coach</text><text class="sb" x="380" y="68">funds lines, kills losers</text><rect class="box " x="24" y="140" width="160" height="56" rx="6"/><text class="nm " x="104" y="166">Quarterback</text><text class="sb" x="104" y="184">shared platform</text><rect class="box " x="208" y="140" width="160" height="56" rx="6"/><text class="nm " x="288" y="166">Builders</text><text class="sb" x="288" y="184">one per product line</text><rect class="box " x="392" y="140" width="160" height="56" rx="6"/><text class="nm " x="472" y="166">Defense</text><text class="sb" x="472" y="184">QA before volume</text><rect class="box gap" x="576" y="140" width="160" height="56" rx="6"/><text class="nm gap" x="656" y="166">Maintenance</text><text class="sb" x="656" y="184">often missing</text><rect class="box " x="104" y="260" width="112" height="56" rx="6"/><text class="nm " x="160" y="286">Line A</text><text class="sb" x="160" y="304">builder</text><rect class="box " x="232" y="260" width="112" height="56" rx="6"/><text class="nm " x="288" y="286">Line B</text><text class="sb" x="288" y="304">builder</text><rect class="box " x="360" y="260" width="112" height="56" rx="6"/><text class="nm " x="416" y="286">Line C</text><text class="sb" x="416" y="304">builder</text><rect class="box " x="560" y="260" width="176" height="56" rx="6"/><text class="nm " x="648" y="286">Front office</text><text class="sb" x="648" y="304">marketing</text></svg>
</div>
<figcaption>Dashed means the role most teams forget. If nobody owns what already shipped, it drifts to whoever no one is watching, and that&#x27;s how the residue starts.</figcaption>
</figure>

## Read it with a clear head

Webster's evidence was his own experience as a consultant, not data. He also said the effect is common in large companies and government but "certainly not universal," and that not everyone who stays is weak. Plenty of good people stay for good reasons.

The 2026 numbers are shakier than the headlines suggest. Revenue-per-employee figures often divide a current run rate by a LinkedIn headcount, and the two are rarely measured at the same time. One 2026 analysis even found that, at every company size, AI companies currently generate *less* revenue per employee than their non-AI peers. Most of the "builder replaces the PM" evidence is opinion pieces and individual posts, not org data. The Atlassian detail I like best comes to me secondhand, through a podcast recap: one PM in that experiment said, roughly, that throughput wasn't the problem, direction was.

And the hardware examples suffer from survivorship bias in both directions. We remember the spectacular failures and the clean success, not the hundreds of devices in between.

## The usable takeaway

> Agents made code abundant. They made judgment scarcer. The people who can choose the right product are exactly the people with the easiest path out the door.

If you lead a team, ask the question Webster asked, updated for 2026. Not "can we hire good builders?" but **"why would our best builder stay, when they could do this alone?"** If the honest answer is inertia, you're already evaporating.

If you're the builder, it works the other way. The skills worth growing are the ones agents don't cover: choosing what to build, judging whether it's good, and getting it to the people who need it.

The salt was never the problem. The problem is a sea that only loses water one way.

*Sources: [The Wetware Crisis: the Dead Sea effect](https://brucefwebster.com/2008/04/11/the-wetware-crisis-the-dead-sea-effect/) and [Some thoughts on "Up or Out"](https://brucefwebster.com/2008/04/29/some-thoughts-on-up-or-out/) by Bruce F. Webster · [Shopify's AI memo](https://www.shopify.com/careers/candidate-guide/ai-usage) · [AI-Native Firms](https://www.insead.edu/faculty-research/publications/working-papers/ai-native-firms) by Kim & Koning · [AI-native startups test leaner scaling models](https://newsweek.com/ai-native-startups-test-leaner-scaling-models-12620336) · [Duolingo and Shopify go AI-first](https://www.inquirer.com/business/ai-artificial-intelligence-work-jobs-duolingo-shopify-20250705.html) · [How AI turns software engineers into product engineers](https://www.atlassian.com/blog/artificial-intelligence/how-ai-turns-software-engineers-into-product-engineers) · [Atlassian AI builder squads recap](https://digg.com/ai/9762moxr) · [The great AI gadget debacle of 2024](https://www.fastcompany.com/91231902/the-great-ai-gadget-debacle-of-2024) · [Humane's AI Pin is dead as HP buys its assets](https://techcrunch.com/2025/02/18/humanes-ai-pin-is-dead-as-hp-buys-startups-assets-for-116m) · [Friend delays flagship wearable](https://www.emarketer.com/content/friend-delays-flagship-wearable--shifts-focus-away-web-chatbots) · [Plaud's new AI agent wearable](https://androidauthority.com/plaud-new-ai-agent-wearable-3678336)*
