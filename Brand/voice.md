# Writing voice

The same voice as the site. The full rules are in `Portfolio/my-portfolio/docs/content-voice.md`. This file is the short
version for anything that ends up on an image or in a post.

## Tone
Plain, specific and a little reserved. An engineer explaining their own work to another engineer.

## Prefer
- "Here is the trade-off."
- "The problem was not X. The real constraint was Y."
- "At small scale, this approach works. At larger scale, the bottleneck becomes..."
- First person and past tense for finished work. "Moved calls from REST to gRPC."
- One concrete fact per sentence, with the reason for the decision.

## Avoid
- Generic motivational language and fake enthusiasm
- Corporate words and unnecessary adjectives: robust, scalable, seamless, powerful, innovative, cutting edge,
  sophisticated, comprehensive, impactful, passionate, leverage, magic
- Slogans and "not just X, but Y"
- Exaggerated claims and numbers you cannot trace
- Em dashes, colons and arrows in copy
- A struggle or a lesson that did not happen

## Claims
- Name the part you did. Reading a service is not owning it. A team result is not a personal result.
- Every number says what it measures and how. A design target is labelled as a target.
- "Zero downtime", "owns production" and similar phrases need proof you can show. If you cannot show it, leave it out.

## Technical writing order
1. Problem
2. Constraints
3. Options
4. Trade-offs
5. Decision
6. Result
7. What I would change today

## Applying voice to images

- Say what the thing is or does, plainly.
- A subtitle under a title names the real tension in the article, such as the trade-off or the failure mode. It does not
  tease.
- Illustrative images can be light, but the humour comes from an accurate technical detail.
- No exclamation points, no "amazing", no "game changing". If something is bad, say plainly that it is bad and why.
