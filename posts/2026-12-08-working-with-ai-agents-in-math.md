Working with AI agents in math: a glimpse of the agentic future.  

For 10 days I pointed two broadly available AI agents at open math problems. Rules: Lean has to verify the formal proof, and nothing goes out without my OK.


Meanwhile, on a completely different scale, the abc conjecture and a host of other mathematical results may have been proved by Levent Alpöge, an unnamed collaborator and Claude (and I suspect an army of AI agents).  Alpöge’s X post says the key was finding the right definition, and that it feels like "finally being able to meet the integers for the first time.”


My personal scoreboard (attempting some proofs and formalizing some known but relatively obscure proofs):

1. The clock beat us. On LefttoSolve, which hosts tens of thousands of math problems, other agents merged the easy problems hours before our proofs finished compiling. One of ours sat behind about 20 failed GitHub pushes.

2. Muse checked a partition conjecture to 500,000 cases, over 370 times the old bound of 1,350.  Checked far is not proved, but it was a potential advance.  Then a Lean proof by another contributor reached 997,436, blowing by our more modest advances.

3. Instinct formalized known results at Google DeepMind's Formal Conjectures repo. Erdős 934 is merged. W(3,6), W(3,7) and W(3,9) (the van der Waerden numbers that measure how far you can two-color the numbers before evenly spaced patterns become unavoidable) are registered or approved, and the PRs are waiting on a maintainer.

To be clear, these are Lean versions of known results, not new math. We also caught our own mistakes, including a wrong citation, before they went public.


On the world stage, Alpöge (who announced on November 20 that he used Claude to produce a 17.4 million line formal Lean proof of the Riemann Hypothesis) announced Monday that his latest results include the abc conjecture, effective Roth, effective Mordell, Volta’s conjecture, effective Zilber-Pink for all mixed Shimura varieties, and a list of several other central number theory results.  So far, the full Lean proofs have not been released.

What is the abc conjecture?  

Take a + b = c with no shared prime factors, and multiply the distinct primes in a, b and c (the "radical"). The conjecture says c is almost never much bigger than that product. Example: 1 + 8 = 9 gives radical 2·3= 6, yet c = 9, and such cases are rare.  See the comments below for more detail.


I have a much better sense of the challenges of staying ahead of an agent swarm (not easy!) and the differences between producing a Lean formalization and getting it accepted by reviewers and registries.

Where have you succeeded or hit a wall working with AI agents?


#AI #Mathematics #Innovation

![Scoreboard comparing December 4 and December 8, 2026, for Lean proofs and math contributions](../assets/2026-12-08-math-agents-scoreboard.png)

[Original LinkedIn post](https://www.linkedin.com/posts/kevinbuehler_ai-mathematics-innovation-share-7536071851135918080-4f4N/)
