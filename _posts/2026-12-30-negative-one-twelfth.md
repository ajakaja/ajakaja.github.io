---
layout: article
title: "-1/12"
math: true
aside: true
footnotes: true
---

A few months ago I published [Exact Divergent Series]({% post_url 2026-08-17-divergent-series %}) which exposited on my (nascent, unpublished, handwavey) philosophy of finitism and how it applies to the case of divergent series summation techniques, which have irritated me since I first learned about them in college (around the time of that one Numberphile video). Among other things it included an explanation of the infamous $$1+2+3+4+\cdots = -1/12$$ result which I have not seen anywhere else.

I liked my derivation and am curious what others think of it. However, the rest of the article was quite... long-winded... and I do not really expect anyone to want to read all my meandering thoughts just to get to the derivation at the end. So, for ease of reading, I've decided to post a shorter version of the same argument.

Note: I poked around with some LLMs and I cannot find any record of anyone else making this argument, which is a bit odd because it was not all that hard to find. I don't really feel like doing further research so I'll just leave it like this: if this is known it's apparently rare enough that none of the other popular articles are citing it, in which case, we can regard this as an attempt at popularization. If it's not known, then, great, I found a cool argument that makes the $$-1/12$$ result somewhat more satisfactory, even to such a curmudgeony finitist as myself (or at least exposes the root of the problem a bit more). Regardless, I hope it's interesting.

<!--more-->

------

# 1

The naive argument for the $$-1/12$$ result is via a sequence of slightly-illegal divergent sum manipulations:

$$
\begin{aligned}
T - 4T &= 1 + 2 + 3 + 4 + 5 + 6 + \cdots \\ 
&\;\;\;\,- 4(1 \;\;\;+ \;\;\; 2 \;\;\;+\;\;\; 3 +\cdots) \\
-3 T&= 1 - 2 + 3 -4 + 5 -6 + \cdots \\
&\\
(-3T) + (-3T) &= 1 - 2 + 3 -4 + 5 -6 + \cdots  \\
& \;\;\;\;\;\;\,+ 1 - 2 + 3 -4 + 5 - \cdots \\
-6T &= 1 - 1 + 1 - 1 + 1 - 1 + \cdots \\  
&\\
(-6T) + (-6T) &= 1 - 1 + 1 - 1 + 1 - 1 + \cdots \\
&\;\;\;\;\;\;\,+1 - 1 + 1 - 1 + 1 - \cdots \\
-12T &= 1 \\
&\\
T &\? - \frac{1}{12}
\end{aligned}
$$

Which also implies that $$1-1+1-1+\cdots \? 1/2$$ and $$1-2+3-4+\cdots \? 1/4$$ along the way.

A more satisfactory version comes from tracking how many terms are in each series, as follows. 

Write 

$$T_N = 1 + 2 + 3 + 4 + \cdots + N = \sum_{n=1}^N n$$

for the partial sums of $$T$$ up to $$N$$ terms, and 

$$
\begin{aligned}
R_N &= 1 - 2 + 3 -4 + 5 -6 + \cdots \pm N \\
\end{aligned}
$$

for the partial sums of $$R = -3T = 1 - 2 + 3 - 4 + \cdots$$. A closed form for these $$R_N$$ is

$$R_N = \frac{1}{4} - (-1)^N \frac{2N+1}{4}$$

Note how it has as its "constant" term the $$1-2+3-4+\cdots=1/4$$ value from above. 

Using these partial sums makes the dubious manipulations of divergent series into perfectly valid manipulations of finite ones. The first manipulation in the naive proof converts into a recurrence relation for $$T_N$$ in terms of $$R_N$$:

$$
\begin{aligned}
T_N - 4T_{\floor{N/2}} &= 1 + 2 + 3 + 4 + 5 + 6 + \cdots \\ 
&\;\;\;\,- 4(1 \;\;\;+ \;\;\; 2 \;\;\;+\;\;\; 3 +\cdots) \\
&= 1 - 2 + 3 -4 + 5 -6 + \cdots \\
&= R_N
\end{aligned}
$$

Using this we can write out $$T_N$$ as a series in $$R_k$$s for various $$k$$:

$$
\begin{aligned}
T_N &= R_N + 4T_{\floor{N/2}} \\[0.5em]
&= R_N + 4 [R_{\floor{N/2}} + 4 T_{\floor{\floor{N/2}/2}}] \\[0.5em]
&= R_N + 4 [R_{\floor{N/2}} + 4 [R_{\floor{\floor{N/2}/2}} + 4 T_{\floor{\floor{\floor{N/2}/2}/2}}]] \\[0.5em]
&= R_N + 4 [R_{\floor{N/2}} + 4 [R_{\floor{\floor{N/2}/2}} + 4 [R_{\floor{\floor{\floor{N/2}/2}/2}} + \cdots]]] \\[0.5em]
&= R_N + 4 R_{\floor{N/2}} + 4^2 R_{\floor{N/2^2}} + 4^3 R_{\floor{N/2^3}} + \cdots \\[0.5em]
&= \sum_{k=0}^{\floor{\log_2 N}} 4^k R_{\floor{N / 2^k}}
\end{aligned}
$$

Where the $$\floor{N / 2^k}$$ effectively chops off binary digits of $$N$$ one at a time. Actually I prefer to write this by borrowing the [right shift](https://en.wikipedia.org/wiki/Logical_shift) notation from programming, which moves all the binary digits of a number over by one and drops the lowest digit---e.g. $$5 \gg 1 = 101_2 \gg 1 = 10_2 = 2$$. It is a bit weird to use this notation in pure mathematics, but imo it makes things a bit easier to read:

$$
\begin{aligned}
T_N &= R_N + 4 R_{N \gg 1} + 4^2 R_{N \gg 2} + 4^3 R_{N \gg 3} + \cdots \\
&= \sum_{k=0}^{\floor{\log_2 N}} 4^k R_{N \gg k}
\end{aligned}
$$


So $$T_N$$ can be written as a series in $$R_{N \gg k}$$ for a bunch of values of $$k$$. The number of terms is always equal to the number of binary digits in $$N$$, and the final value in the series is always a multiple of $$R_1 = 1$$. This occurs when $$k = \floor{\log_2 N}$$, whereupon $$R_{N \gg k} = 1$$ because the highest-order nonzero bit of a binary number is (of course) always $$1$$. 

Example: if $$N = 7 = 111_2$$, then $$k=\floor{\log_2 7} = 2$$, $$R_{7 \gg 2} = R_1 = 1$$, and the series is

$$T_7 = R_7 + 4 R_3 + 4^2 R_1$$

that is,

$$28 = 4 + 4(2) + 4^2(1)$$

or if you want it written out completely,

$$
\begin{aligned}
1 + 2 + 3 + 4 + 5 + 6 + 7 &= (1-2+3-4+5-6+7) + 4 (1-2+3) + 4^2 (1)
\end{aligned}
$$


Next we plug in the closed form for $$R_N$$:

$$R_N = \frac{1}{4} - (-1)^N \frac{2N+1}{4}$$

For whatever reason this splits into a constant term, $$1/4$$ and an "oscillating term" that switches signs at every $$N$$ (and grows linearly in $$N$$). For no particular reason, let's split these two parts apart and hide the oscillating part inside a placeholder symbol $$\text{osc}(N)$$:

$$R_N = \frac{1}{4} + \text{osc}(N)$$

Now write the recursion out again:

$$T_N = \sum_{k=0}^{\floor{\log_2 N}} 4^k R_{N \gg k} = \sum_{k=0}^{\floor{\log_2 N}}  4^k \frac{1}{4} + \sum_{k=0}^{\floor{\log_2 N}} 4^k \text{osc}(N \gg k)$$

The second term is the sum of a bunch of oscillating terms, which we are apparently supposed to ignore as well, so let's just wrap the whole thing up as $$\text{osc}$$ again even though it does not, strictly-speaking, oscillate once you add them up (actually it is roughly proportional to $$N^2$$). Meanwhile the first term is a simple geometric sum, which is solved by substituting in $$\sum_0^M 4^k = \nfrac{(1-4^{M+1})}{(1-4)}$$ for $$M = \floor{\log_2 N}$$:

$$
\begin{aligned}
T_N &= \frac{1}{4} \frac{(1-4^{\floor{\log_2 N} + 1})}{(1-4)} + \text{osc} \\
&= \boxed{-\frac{1}{12} + \frac{1}{12} 4^{\floor{\log_2 N}+1} + \text{osc}}
\end{aligned}
$$

And now if you just decide for some reason to ignore the $$N$$-dependent parts entirely (perhaps because you are pretending like your partial sums go to infinity and so the $$N$$-dependencies are somehow meaningless to you?) you are left with

$$\boxed{T_N \? -\frac{1}{12}} $$

Yay.

------

# 2

So there you have it: the "constant" part of $$T_N = 1 + 2 + 3 + \cdots + N$$, if you ignore the $$N$$-dependent parts in a certain way, is $$-1/12$$. It seems to be the case that $$T_N$$ wants to be understood as a sum of these $$R_{N \gg k}$$ factors. Basically, it contains within it another sum of $$(\floor{\log_2 N} + 1)$$ terms which work out to the finite part of $$-1/12$$.

I like this argument because it doesn't involve any funny business: no analytic continuations, smoothed sums, divergent-sum-manipulations, Riemann-Zeta functions, etc. Just normal math, plus a totally-unjustified step of arbitrarily dropping all the $$N$$-dependent terms at the end. At least this way you can clearly see that you did it and think about what it might mean!

So... what does it mean? 

Alas, I'm not really sure.

It should be clear that the dubious divergent series manipulations recover this value by basically sneakily erasing all the $$N$$-dependencies at various points, no different from taking $$S = 1 - 1 + 1 - 1 \cdots = \frac{1}{2} - (-1)^N \frac{1}{2}$$, adding it to itself $$S+S \? 1$$, then deducing that $$S=1/2$$. 

In that sense $$-1/12$$ seems to be something like the 'DC component' of $$T_N$$: for whatever reason Nature wants us to write out this function $$N \ra T_N$$ as the sum of a constant term, a term which is $$\propto N^2$$ (ish), and then a bunch of terms which grow at various speeds and have a factor $$(-1)^{N \gg k}$$ for various values of $$k$$ (which act sort of like the discrete version of the $$e^{ikx}$$ terms in a Fourier series?). Why this is better than $$T_N = N(N+1)/2$$, I'm not sure, but apparently it is.[^walsh]

[^walsh]: The LLM informs me that this is a thing, actually: the Fourier-like expansion of discrete functions in their binary digits is done with what's called [Walsh functions](https://en.wikipedia.org/wiki/Walsh_function). Who knew?

Strangely, however, the final $$\text{osc}$$ term, if you work it out, actually contains a $$+\frac{1}{12}$$ term as well---for $$N$$ a power of two it has the value $$N^2/6 + N/2+ 1/12$$. So I have no idea why Nature prefers the $$-1/12$$ argument. Maybe it has something to do with the "smoothed sum" argument mentioned on the [Wiki](https://en.wikipedia.org/wiki/1_%2B_2_%2B_3_%2B_4_%2B_%E2%8B%AF) which shows that the $$y$$-intercept of the smoothed sum is at $$-1/12$$? I don't know.

Anyway, granted, none of this is very satisfactory as an explanation. The main benefit of this approach to me is just that at least it de-obfuscates the situation slightly. Analytic continuation and Zeta-function related arguments seem to me to just muddle things up without getting at the _essence_ of why the $$-1/12$$ is there. At least this way we can see exactly what the trick is, even if we still cannot explain why it is the trick to use. At least this way I can start thinking about what the meaning of those oscillating terms is. Maybe the reason that $$1+2+3+4+\ldots = -1/12$$ shows up in, like, the Casimir vacuum force calculation in quantum mechanics has something to do with how all the oscillating terms end up being averaged over such that they cancel out? Or something like that? No idea. But it's better than trying to figure out what the physical meaning of analytic continuation is, as far as I am concerned!

That's all I'm going to say for now. I do hope to eventually investigate the _meaning_ of these sorts of results in as much detail as I can muster. But I have to find some sort of explanation that strikes me as satisfactorily meaningful, first, and I don't have it yet, so for now that's purely aspirational.

