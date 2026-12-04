# Rhythm landing page: CRO to-do (offline list)
File: `site/index.html`. Preview: open it from disk. Tally form and Dodo checkout won't work offline.
Work from the top. Do one change at a time, reload, check mobile width (~375px).

Rule: NO fake claims. No "thousands of users", testimonials, "clinically proven" (see landing/copy.md "Claims NOT used").

## P1: highest impact

1. **Hero headline is vague.** "Less overwhelm. More starts." says no concrete outcome.
   Try copy.md options: A "Start the task you've been avoiding in under two minutes" (needs the claim to be true, so soften it to "in a few minutes" if unsure) or B "Tell Rhythm the task. It hands you a first step small enough to start."
   Keep the old line as a small subtitle or drop it.

2. **Hero CTA asks for money before the product is explained.** $14.99 pre-order is the primary button, free waitlist is a tiny link.
   Ideas: make the waitlist a real secondary button (outlined, not a text link); or keep one CTA but make the hero say plainly what it is: "Founding spot, 20 only".
   Pick one primary action. Don't show two filled buttons.

3. **Offer is hidden behind an anchor, and the price shows before any value.**
   Move a short "what's inside" list above the offer. copy.md has the feature list (brain dump, timer, MCII plan, mindfulness pauses, body doubling, reflections). Pick the 3 strongest.

4. **Trust gap for a pre-order of unreleased software.** Add near the button:
   - who makes it (copy.md: "Hisham and Vishag" is marked NEED: confirm whether names go public; decide first)
   - one line: "Full refund any time before launch, email us" next to the button, not only lower down.
   - Dodo checkout = secure card payment line.

5. **No launch date.** Page says "no date yet". Even a target window ("aiming for early 2027") reduces anxiety. Only write one you can keep. If no date, say what happens if it slips (auto-refund is already in Refunds; surface it in the offer box).

## P2: clarity and copy

6. Problem section: three feelings but no "so what". Add one line bridging to the solution ("Rhythm makes the first step tiny").
7. How it works step 3 is long. Split: "Timer" and "Body doubling" as separate steps, or add a one-line explanation of body doubling for people who don't know the term.
8. Add a product visual. Only mascot images (m1, m3) exist. If there's an app screenshot or mockup, use it in How it works. m2.jpg and m4.jpg in img/ are unused: check them.
9. FAQ additions: "Which phones/platforms?" (copy.md: iPhone first, NEED confirm), "Who makes this?", "What if Rhythm doesn't launch?" (answer: full refund, already stated in Refunds).
10. "Founding offer" box: show "20 spots" as a number the reader can trust. Don't fake a live counter. Only show "X left" if it's updated by hand and true.
11. Price anchor: "$24.99 regular" is shown in small grey text. Strike it through or put it next to the price.
12. Sentence rhythm: avoid "X, not Y" reveals and long comma tails (house copy rule).

## P3: polish and technical

13. Meta description is long and talks about "still being built". Use copy.md Meta, trimmed to ~155 chars.
14. Add Open Graph tags (og:title, og:description, og:image) so shared links look good. Use img/m1.jpg or a new 1200x630 image.
15. Add a favicon.
16. Images: m3.jpg is 1017x1176 but displays at 340px. Resize/compress to ~700px wide (check file size with `ls -la img`).
17. Tally iframe has min-height 680px, which is a big empty block on mobile before it loads. Consider fewer fields in the Tally form itself.
18. Click events (`data-evt`) go nowhere. No analytics installed. When online, add Plausible or similar so you can see visits vs clicks. Success metric stays Dodo payments.
19. Accessibility: check contrast of `--mut` grey on `--bg`; keep tap targets >= 44px (already done).

## Not now (needs wifi or decisions)
- Test checkout end to end (online).
- Push to GitHub Pages: `cd site && git push` publishes to rhythmadhd.com. Do it only when online and after reviewing.
- Decisions to make by yourself: names public? launch date? iPhone/Android wording? refund after launch (14 days) vs Dodo rules.

## Workflow on the train
1. `cd ~/indie/rhythm/site && cp index.html index.before-cro.html` (backup).
2. Edit `index.html`, reload in browser.
3. `git add index.html && git commit -m "CRO: <what changed>"`. Don't push.
