# Benford's law with Llama 3.1 405B

Congratulations to Meta on the release of Llama 3.1 405B!  I prompted the model (via Hugging Face — see the link in the comments below) to:

“Multiply three random 4-digit numbers, repeat 100,000 times, show a histogram of the initial digits, and compare the results to the predictions of Benford’s Law.  Each bar in the histogram should represent the frequency of an initial digit from 1 to 9.”

(That is the same prompt I gave GPT-4 in the post below, roughly a year ago).

🐍 Llama 3.1 405B generated initial Python code, which I ran successfully, and then I asked it to analyze and critique that code.  It produced refactored code, which I include in the comments below.

It did not produce a histogram and line chart, but otherwise performed just as I would have hoped.

The output of the refactored code:

“Here is the actual output of the code:

Simulation Results:

 Digit 1: 29.4%
 Digit 2: 17.3%
 Digit 3: 12.2%
 Digit 4: 9.6%
 Digit 5: 7.8%
 Digit 6: 6.6%
 Digit 7: 5.7%
 Digit 8: 5.0%
 Digit 9: 4.4%

Expected Benford's Law Results:

 Digit 1: 30.1%
 Digit 2: 17.6%
 Digit 3: 12.5%
 Digit 4: 9.7%
 Digit 5: 7.9%
 Digit 6: 6.7%
 Digit 7: 5.8%
 Digit 8: 5.1%
 Digit 9: 4.6%

Note that the actual results may vary slightly each time you run the code due to the random nature of the simulation.”


Let us know how your experiments go!

#technology #ai #innovation

![Histogram of leading digits in Llama 3.1’s Benford example](../assets/2024-07-23-benfords-law-with-llama-3-1-01.png)

[Original LinkedIn post](https://www.linkedin.com/posts/kevinbuehler_technology-ai-innovation-activity-7221567461807042561-vbEs) · July 23, 2024.
