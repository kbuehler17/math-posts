# Math experiments with o1 pro

🎄 🎅  The holidays have started a bit early.  I was delighted to see OpenAI’s release of o1 and o1 pro (and the promise of o3 mini and o3).

I have anted up for the new subscription and have been testing out o1 and o1 pro.

See my first few mathematical experiments (estimating the number of primes in different intervals with increasing precision, explaining Andrew Wiles’ successful proof of Fermat’s Last Theorem and earlier attempts) in the comments below.


One early observation: the output from o1 pro mode is lengthy enough to allow for a fair bit of complexity (see for example the explanation of the path to proving Fermat’s Last Theorem, which I needed 9 comments and replies to capture).

It also allows for a helpful dialogue.  For example, I asked it to walk through the early FLT proofs, pre-Kummer, for specific exponents, and it shared the proofs for exponents 3, 4, 5 and 7.  I asked “what about 6”, and it kindly explained that “The case n = 6 is actually simpler once one knows the result for n=3. … If there were a nontrivial integer solution to x^6 + y^6 = z^6, then we could write this as (x^2)^3 + (y^2)^3 = (z^2)^3. … In other words, the impossibility of solutions for n=6  follows immediately from the impossibility of solutions for n=3.”  

I then asked, a bit imprecisely, “So this is true of any multiple of 2, 3, 5 or 7?”  It replied carefully, “Yes, once FLT has been proven for an exponent (like 3, 4, 5, or 7), it is indeed proven for any multiple of that exponent. This reasoning does not apply to n=2, since the theorem is not true there.”  It felt like a discussion with a patient professor.


Next up: there is a recent paper on lattice theory (“Lattice-valued bottleneck duality”, by Robert Ghrist, Julian Gould and Miguel Lopez, which “reformulates certain classical combinatorial duality theorems in the context of order lattices”).  Notably, it uses multiple LLMs including o1-mini to help prove key results and documents the contributions of those LLMs.  As the authors put it, “Each theorem statement, proof, and application in this paper was jointly developed between authors and AI assistants.”  I’d like to get o1 pro mode to read the paper and to elaborate on the o1-mini proof of Theorem 3 — the main theorem in that paper, from which all others are derived.  Stay tuned. 


After that?  My Stuyvesant High School classmate and math team captain Noam Elkies (now a math professor at Harvard) together with Zev Klagsbrun identified an elliptic curve over the rational numbers with a rank of at least 29, surpassing the previous record of 28 set by Elkies in 2006.  Perhaps o1 pro mode can help explain their work and its significance.


Let me know if you have any other requests and the results of your own experiments.


#technology #ai #innovation

![The original holiday illustration about o1 pro mode](../assets/2024-12-05-math-experiments-with-o1-pro-01.png)

[Original LinkedIn post](https://www.linkedin.com/posts/kevinbuehler_technology-ai-innovation-activity-7270591460201140224-Kk15) · December 5, 2024.
