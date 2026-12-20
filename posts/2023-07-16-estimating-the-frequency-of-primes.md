# Estimating the frequency of prime numbers

Interested in the behavior of prime numbers and curious about how well we can estimate their distribution?  Have you ever tested how close the estimates of the Prime Number Theorem and the Logarithmic Integral function come to the actual number of primes?  

🐍 Code Interpreter for Python has been rolled out as a plugin (beta) to ChatGPT Plus users.  It is a game-changer for computational tasks such as this.  GPT-4 with Code Interpreter did an excellent job charting the actual and estimated number of primes in 25 intervals of 1,000 integers each. 

The chart below shows that up to 25,000, the PNT approximation x/ln(x) is about 10% too low and Li(x) is about 1% too high.  Mathematicians in the late 19th century believed Li(x), the first or principal term of the Reimann J-function, would always be an overestimate of the actual number of primes, but that is only true up to a certain point.   

The latest research indicates that the first number for which Li(x) underestimates the number of primes is approximately 1.39716 x 10^316.  Beyond that point, there are an infinite number of 'crossover' points where Li(x) shifts from underestimating to overestimating the number of primes, and vice versa, as shown by John Littlewood in 1914.  

The difference between Li(x) and the number of primes up to a given magnitude x is deeply connected to the non-trivial zeros of the Reimann zeta function and the Reimann Hypothesis (which states that all such non-trivial zeros have real part 1/2).

After a few human & AI chat iterations which produced the chart below, I asked GPT-4 to write a clean prompt for me that would reproduce that chart:

“Write a Python program that estimates the number of prime numbers in certain intervals using two different methods: the Prime Number Theorem (PNT) and the Logarithmic Integral (Li).

The program should:

1.  Create a table that lists the number of prime numbers in each of the following intervals: (2, 1000), (1001, 2000), ..., (24001, 25000).

2.  Calculate estimates of the number of primes in each interval using both the PNT and the Li. For the PNT, use the approximation x/ln(x) where x is the upper limit of the interval. For the Li, use the logarithmic integral function Li(x).

3. Add the PNT and Li estimates to the table as additional columns.

4. Generate a bar and line chart from the table. The chart should have bars representing the actual number of primes in each interval, a red line … representing the PNT estimate, and a blue line … representing the Li estimate.

Please ensure the chart includes a title, axis labels, and a legend. The x-axis labels (representing the intervals) should be rotated for readability.”

Overall, the math, coding, charting and prompting capabilities of GPT-4 with Code Interpreter have left me deeply impressed.

[Post from three years ago, circa late 2023].


#technology #mathematics #ai #innovation

![Prime counts by interval versus the prime number theorem and logarithmic integral estimates](../assets/2023-07-16-estimating-the-frequency-of-primes-01.png)

[Original LinkedIn post](https://www.linkedin.com/posts/kevinbuehler_technology-mathematics-ai-activity-7086439646439641090-zb4q) · July 16, 2023.
