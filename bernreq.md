# Open Questions on the Bernoulli Factory Problem

[**Peter Occil**](mailto:poccil14@gmail.com)

<a id=Background></a>

## Background

Suppose there is a coin that shows heads with an unknown probability, $\lambda$. The goal is to use that coin (and possibly also a fair coin) to build a "new" coin that shows heads with a probability that depends on $\lambda$, call it $f(\lambda)$, where $f$ is a known function. This is the _Bernoulli factory problem_, and it can be solved for a function $f(\lambda)$ only if it's continuous. (For example, flipping the coin twice and taking heads only if exactly one coin shows heads, the probability $2\lambda(1-\lambda)$ can be simulated.)

This page contains several questions about the [**Bernoulli factory**](https://peteroupc.github.io/bernoulli.html) problem.  Answers to them will greatly improve my pages on this site about Bernoulli factories.  If you can answer any of them, post an issue in the [**GitHub issues page**](https://github.com/peteroupc/peteroupc.github.io/issues).  If you have found any new results on these questions, they should be published (online or otherwise) rather than communicated in private to me.

> **Note:** The Bernoulli factory problem is a special case of a more general mathematical problem that I call "[**The Sampling Problem**](https://peteroupc.github.io/sampling.html)".

<a id=Contents></a>

## Contents

- [**Background**](#Background)
- [**Contents**](#Contents)
- [**Polynomials that approach a Bernoulli factory function "fast"**](#Polynomials_that_approach_a_Bernoulli_factory_function_fast)
    - [**Main Question**](#Main_Question)
    - [**Solving the Bernoulli factory problem with polynomials**](#Solving_the_Bernoulli_factory_problem_with_polynomials)
    - [**A Matter of Efficiency**](#A_Matter_of_Efficiency)
    - [**A Conjecture on Polynomial Approximation**](#A_Conjecture_on_Polynomial_Approximation)
    - [**Strategies**](#Strategies)
- [**Other Questions**](#Other_Questions)
- [**Notes**](#Notes)

<a id=Polynomials_that_approach_a_Bernoulli_factory_function_fast></a>

## Polynomials that approach a Bernoulli factory function "fast"

This question involves solving the Bernoulli factory problem with polynomials.[^1]

In this question, a polynomial $P(x)$ is written in _Bernstein form of degree $n$_ if it is written as&mdash;

$$P(x)=\sum_{k=0}^n a_k {n \choose k} x^k (1-x)^{n-k},$$

where the real numbers $a_0, ..., a_n$ are the polynomial's _Bernstein coefficients_.

The degree-$n$ _Bernstein polynomial_ of an arbitrary function $f(x)$ has Bernstein coefficients $a_k = f(k/n)$.  In general, this Bernstein polynomial differs from $f$ even if $f$ is a polynomial.

<a id=Main_Question></a>

### Main Question

Suppose $f:[0,1]\to [0,1]$ is continuous and belongs to a large class of functions (for example, the $k$-th derivative, $k\ge 0$, is continuous, Lipschitz continuous, concave, strictly increasing, or bounded variation, or $f$ is real analytic).

1. (_Exact Bernoulli factory_): Compute the Bernstein coefficients of a sequence of polynomials ($g_n$) of degree 2, 4, 8, ..., $2^i$, ... that converge to $f$ from below and satisfy: $(g_{2n}-g_{n})$ is a polynomial with nonnegative Bernstein coefficients once it's rewritten to a polynomial in Bernstein form of degree exactly $2n$. Assume $0\lt f(\lambda)\lt 1$ or a piecewise polynomial can come between $f$ or $1-f$ and the x-axis.
2. (_Approximate Bernoulli factory_): Given $\epsilon > 0$, compute the Bernstein coefficients of a polynomial or rational function (of some degree $n$) that is within $\epsilon$ of $f$.[^2]
3. (_Series expansion of simple functions_): Find a nonnegative random variable $X$ and a series $f(\lambda)=\sum_{a\ge 0}\gamma_a(\lambda)$ such that $\gamma_a(\lambda)/\mathbb{P}(X=a)$ (letting 0/0 equal 0) is a polynomial or rational function with rational Bernstein coefficients lying in $[0, 1]$.[^3]  Do the same for a function that is within $\epsilon$ of $f$, rather than $f$.

The convergence rate must be $O(1/n^{r/2})$ if the class has only functions with Lipschitz-continuous $(r-1)$-th derivative.  (Emphasis is given to cases where $r\ge 3$, but cases where $r<3$ may also be of interest if the results are significantly better or more practical than those given in "[**Supplemental Notes for Bernoulli Factories**](https://peteroupc.github.io/bernsupp.html)" or my other pages on Bernoulli factories.)  The method may not introduce transcendental or trigonometric functions (as with Chebyshev interpolants).

<a id=Solving_the_Bernoulli_factory_problem_with_polynomials></a>

### Solving the Bernoulli factory problem with polynomials

An [**algorithm**](https://peteroupc.github.io/bernoulli.html#General_Factory_Functions) (Łatuszyński et al. 2009/2011)[^4] simulates a function that admits a Bernoulli factory $f(\lambda)$ via two sequences of polynomials that converge from above and below to that function. Roughly speaking, the algorithm works as follows:

1. Generate U, a uniform random variate in $[0, 1]$.
2. Flip the input coin (with a probability of heads of $\lambda$), then build an upper and lower bound for $f(\lambda)$, based on the outcomes of the flips so far. In this case, these bounds come from two degree-$n$ polynomials that approach $f$ as $n$ gets large, where $n$ is the number of coin flips so far in the algorithm.
3. If U is less than or equal to the lower bound, return 1. If U is greater than the upper bound, return 0. Otherwise, go to step 2.

The result of the algorithm is 1 with probability _exactly_ equal to $f(\lambda)$, or 0 otherwise.

However, the algorithm requires the polynomial sequences to meet certain requirements, one of which is:

_For $f(\lambda)$ there must be a sequence of polynomials_ ($g_n$) _in Bernstein form of degree 1, 2, 3, ... that converge to $f$ from below and satisfy:_ $(g_{n+1}-g_{n})$ _is a polynomial with nonnegative Bernstein coefficients once it's rewritten to a polynomial in Bernstein form of degree exactly $n+1$ (Nacu and Peres (2005)[^5]; Holtz et al. (2011)[^6]).[^7]  For $f(\lambda)=1-f(\lambda)$ there must likewise be a sequence of this kind._

<a id=A_Matter_of_Efficiency></a>

### A Matter of Efficiency

However, ordinary Bernstein polynomials converge to a function at the rate $\Omega(1/n)$ unless the function is linear, a result known since Voronovskaya (1932)[^8] and a rate that will lead to an **infinite expected number of coin flips in general**.  (See also my [**supplemental notes**](https://peteroupc.github.io/bernsupp.html).)

But Lorentz (1963)[^9] showed that if the function is positive and has a continuous $k$-th derivative, there are polynomials with nonnegative Bernstein coefficients that converge at the rate $O(1/n^{k/2})$ (and thus can enable a **finite expected number of coin flips** if the function is "smooth" enough; for example, if the function's second or higher-order derivative is Lipschitz continuous).

Thus, researchers have studied alternatives to Bernstein polynomials that improve the convergence rate for "smoother" functions.  See Holtz et al. (2011)[^6], Sevy (1991)[^10], Waldron (2009)[^11], Costabile et al. (2005)[^12], Han (2003)[^13], Khosravian-Arab et al. (2018)[^14], and references therein; see also Micchelli (1973)[^15], Güntürk and Li (2021a)[^16], (2021b)[^17], Draganov (2024)[^18], and Tachev (2022)[^19].

These alternative polynomials usually come with results where the error bound is the desired $O(1/n^{k/2})$, but most of those results (with the notable exception of Sevy) have hidden constants with no upper bounds given, making them unimplementable (that is, it can't be known beforehand whether a given polynomial will come close to the target function within a user-specified error tolerance).

<a id=A_Conjecture_on_Polynomial_Approximation></a>

### A Conjecture on Polynomial Approximation

The following is a [**conjecture**](https://peteroupc.github.io/bernsupp.html#A_Conjecture_on_Polynomial_Approximation) that could help reduce this problem to the problem of finding explicit error bounds when approximating a function by polynomials.

Let $f(\lambda):[0,1]\to(0,1)$ have a continuous $r$-th derivative, where $r\ge 1$, let $M=\max \lbrace\vert f^{(r)}(\lambda)\vert : 0\le i\le r, 0\le\lambda\le 1\rbrace$, let $B_n$ be the degree-$n$ Bernstein operator, and let $(W_{n}(g; \lambda))_n$ be a sequence of operators that map a continuous function $g$ on $[0, 1]$ to a bounded function on $[0, 1]$ and converge uniformly to $f$.

On the following statement:

> If there is $D>0$ such that $\vert f(\lambda)-B_n(W_n(f; \lambda); \lambda)\vert \le DM/n^{r/2}$ for each integer $n\ge 1$ and each $0\le \lambda\le 1$, then there is $C_1>0$ depending only on $r$ and $\lgroup W_n\rgroup_n$ such that the inequality $\sum_{i=0}^n \left( W_{2n}\left(f; \frac{k}{2n}\right) - W_n\left(f; \frac{i}{n}\right)\right)\sigma_{n,k,i}$ $\ge -C_1 M/n^{r/2}$ holds true for each integer $n\ge 1$ and whenever $0\le k\le 2n$, where $\sigma_{n,k,i} = {n\choose i}{n\choose {k-i}}/{2n \choose k}$. Call the latter inequality (PB).[^20]  When $C_1$ exists, find a good upper bound for it.

I suspected there was a counterexample with $f=1/2$, namely the sequence $B_n(W_n(f; \lambda); \lambda)=\frac{(T_n(1-2\lambda)+1)\varphi_n}{2 \mu_n} + 1/2$, where $\varphi_n$ is a decreasing sequence of positive numbers that tends slowly enough to 0, $\mu_n$ is the maximum Bernstein coefficient (in absolute value) of the degree-$n$ polynomial $(T_n(1-2\lambda)+1)/2$, and $T_n(x)$ is the Chebyshev polynomial of the first kind of degree $n$. $W_n$ maps to a piecewise linear function that connects the Bernstein coefficients of $B_n(W_n(\lambda))$.  On October 14, 2026, a reader sent me a proof of this counterexample with $\varphi_n = 1/(4\cdot\ln(n+2))$ and the assumption that $n$ is a power of 2.  The proof suggests the statement remains false even if $W_n$ is known to converge at the rate $O(1/n^s)$ for some $s\lt r/2$.

On November 28, 2026, Zachary L. Perkinson sent to me a short proof of another counterexample, where again $f=1/2$ and $n$ is a power of 2, with $W_n$ converging at the rate $O(1/n^{1/2})$, namely $W_n(f)(\lambda)$ is&mdash;

- $f(\lambda)-2f(0)\lambda(1-\lambda)\cos(\pi\lambda n)/n^{1/2}$ if $n=4^j$ for some positive integer $j$, and
- $f(\lambda)$ otherwise.

Thus, the statement is false (with or without the power-of-two assumptions) even if $W_n$ is known to converge at the rate $O(1/n^{1/2})$.  But the statement may remain true under certain additional assumptions on $f$, $W_n$, and/or $B_n(W_n)$; for example, the assumption that $f$ is nonlinear (the counterexamples so far assume $f$ is linear), or assumptions on the convergence rate of $W_n$ and $B_n(W_n)$.  Thus, it is of interest to characterize the sequences $(W_n)_n$ such that the statement is true, as well as upper bounds for $C_1$ (either generally or in specific cases).

> **Notes:**
>
> 1. If $W_n(f)$ is a linear operator, the left-hand side of $(PB)$ can be treated as a linear operator, too, after a change of variables from $k$ to $2n\lambda$, with $0\le\lambda\le 1$.  Call the new operator $L_n(f)$.  The goal is then to find an upper bound for $L_n$ that is $O(1/n^{r/2})$. See the [**example given in "Notes on Approximation Theory"**](https://peteroupc.github.io/approxtheory.html#Example).
>
> 2. For every $s\ge 2$, if the sequence $(W_n)$ is such that $B_n(W_n(f))$ preserves all polynomials of degree $s$ or less, then $B_n(W_n(f))$ must be nonlinear, nonpositive, or equal to $f$ (Gavrea and Ivan 2018[^21], Păltănea 2004[^22]), so that, for example, $(W_n)$ cannot be a sequence of linear positive operators (Finta 2013)[^23].
>

<a id=Strategies></a>

### Strategies

The following are some strategies for answering these questions:

- Verify my proofs for the results on error bounds for certain polynomials in "[**Results Used in Approximations By Polynomials**](https://peteroupc.github.io/bernapprox.html#Results_Used_in_Approximations_by_Polynomials)", including:
    - Iterated Boolean sums (linear combinations of iterates) of Bernstein polynomials ($B_n(W_n) = f-(f-B_n(f))^k$:[^24] Propositions B10C and B10D.
    - Linear combinations of Bernstein polynomials (see Costabile et al. (2005)[^12]): Proposition B10.
- For the _Lorentz operator_ studied in Holtz et al. (2011)[^6], find the hidden constants $\theta_\alpha$, $s$, and $D$ as well as those in Lemmas 15, 17 to 22, 24, and 25 in that paper.
- Find operators or functions of the following kinds and find explicit bounds, with no hidden constants, on the approximation error:
    - Operators that produce a degree-$n$ polynomial in Bernstein form, or a ratio of two such polynomials, such that&mdash;
        - the operator preserves polynomials at a higher degree than linear functions, or
        - $O(n^2)$ sample points are required.
    - Operators that produce polynomials from samples at _rational_ values of a function $f$ that cluster at a quadratic rate toward the endpoints (Adcock et al. 2019)[^25] \(for example, values that converge to Chebyshev points $\cos(j\pi/n)$ with increasing $n$, or to Legendre points).  See also 7, 8, and 12 of Trefethen, [**_Approximation Theory and Approximation Practice_**](https://www.chebfun.org/ATAP/), 2013.
- Find a principled way to compute an approximation of $f:[0,1]\to [0,1]$ using functions of the form $g(h(\lambda))$, where $g$ is a polynomial in Bernstein form with coefficients lying in $[0, 1]$, and $h$ is also such a polynomial or $h$ otherwise admits a simple Bernoulli factory algorithm (examples include $h=\exp(-\lambda)$ or $\sin(\lambda)$), and find explicit bounds, with no hidden constants, on the error of this approximation.

<a id=Other_Questions></a>

## Other Questions

- Let $f(\lambda):[0,1]\to [0,1]$ be writable as $f(\lambda)=\sum_{n\ge 0} a_n \lambda^n,$ where $a_n\ge 0$ is rational, $a_n$ is nonzero infinitely often, and $f(1)$ is irrational.  Then what are simple criteria to determine whether there is $0\lt p\lt 1$ such that $0\le a_n\le p(1-p)^n$ and, if so, to find such $p$?  Obviously, if $(a_n)$ is nowhere increasing then $1\gt p\ge a_0$.
- For each $r>0$, characterize the functions $f(\lambda)$ that admit a Bernoulli factory where the expected number of coin flips, raised to the power of $r$, is finite.[^26]
- [**Multiple-output Bernoulli factories**](https://mathoverflow.net/questions/412772/from-biased-coins-to-biased-coins-as-efficiently-as-possible): **Let** $f(\lambda):[a, b] \to (0, 1)$ **be continuous, where** $0\lt a$, $a\lt b$, $b\lt 1$.  Define the entropy bound as $h(f(\lambda))/h(\lambda),$ where $h(x)=-x \ln(x)-(1-x) \ln(1-x)$ is related to the Shannon entropy function. Then there is an algorithm that tosses heads with probability $f(\lambda)$ given a coin that shows heads with probability $\lambda$ and no other source of randomness (Keane and O'Brien 1994)[^27].

    But, **is there an algorithm for $f$ that produces multiple independent outputs rather than one and has an expected number of coin flips per output that is arbitrarily close to the entropy bound, uniformly for every $\lambda$ in $f$'s domain**? Call such an algorithm an _optimal factory_.  (See Nacu and Peres (2005, Question 1)[^5].)  And, does the answer change if the algorithm has access to a fair coin in addition to the biased coin?

    So far, constants as well as $\lambda$ and $1-\lambda$ do admit an optimal factory (see same work), and, as Yuval Peres (Jun. 24, 2021) told me, there is an efficient multiple-output algorithm for $f(\lambda) = \lambda/2$.  But are there others?  See an [**appendix in one of my articles**](https://peteroupc.github.io/bernsupp.html#Multiple_Output_Bernoulli_Factory) for more information on my progress on the problem.

- [**Pushdown automata and algebraic functions**](https://cstheory.stackexchange.com/questions/50853/from-coin-flips-to-algebraic-functions-via-pushdown-automata): A _pushdown automaton_ is a finite state machine with an unbounded stack, driven by a biased coin with an unknown probability of heads, $\lambda$. Its stack starts with a single symbol.  On each step, the machine flips the coin, then, based on the coin flip, the current state, and the top stack symbol, it moves to a new state (or keeps it unchanged) and replaces the top stack symbol with zero or more symbols. When the stack is empty, the machine stops and returns either 0 or 1 depending on the state it ends up at.

    Let $f(\lambda)$ be continuous and map the open interval (0, 1) to itself. Mossel and Peres (2005)[^28] showed that a pushdown automaton can output 1 with probability $f(\lambda)$ only if $f$ is _algebraic over the rational numbers_ (there is a nonzero polynomial $P(x, y)$ in two variables and whose coefficients are rational numbers, such that $P(x, f(x)) = 0$ for every $x$ in the domain of $f$).  See an [**appendix in one of my articles**](https://peteroupc.github.io/bernsupp.html#Pushdown_Automata_and_Algebraic_Functions) for more information on my progress on the problem.

    Prove or disprove:

    1. If $f$ is algebraic over rational numbers it can be simulated by a pushdown automaton.
    2. min($\lambda$, $1-\lambda$) and $\lambda^{1/p}$, for every prime $p\ge 3$, can be simulated by a pushdown automaton.
    3. Given that $f$ is algebraic over rational numbers, it can be simulated by a pushdown automaton if and only if its "critical exponent" is a dyadic number greater than $-1$ or has the form $-1-1/2^k$ for some integer $k\ge 1$.[^29]
- [**Coin-flipping degree**](https://mathoverflow.net/questions/448538/bounds-on-the-coin-flipping-degree): Let $p(\lambda)$ be a polynomial that maps $[0, 1]$ to itself and satisfies $0\lt p(\lambda)\lt 1$ whenever $0\lt\lambda\lt 1$.  Then its _coin-flipping degree_ (Wästlund 1999)[^30] is the smallest value of $n$ such that $p$'s _Bernstein_ coefficients of degree $n$ lie in $[0, 1]$.  Given that a polynomial's degree is $m$ and its "standard" coefficients are integers, what are upper bounds (or even exact maximums) on its coin-flipping degree?
- [**Simple simulation algorithms**](https://stats.stackexchange.com/questions/541402/what-are-relatively-simple-simulations-that-succeed-with-an-irrational-probabili): References are sought to papers and books that describe irrational constants in the interval (0, 1) or Bernoulli factory functions (continuous functions mapping (0,1) to itself) in any of the following ways.  Ideally they should involve only rational numbers and should not compute _p_-adic digit expansions.
    - Simulation experiments that succeed with an irrational probability.
    - Simple [**continued fraction**](https://peteroupc.github.io/bernoulli.html#Continued_Fractions) expansions of irrational constants.
    - Functions written as infinite power series with rational coefficients (see "[**Certain Power Series**](https://peteroupc.github.io/bernoulli.html#Certain_Power_Series)").
    - Irrational numbers written as series expansions with rational coefficients (see "[**Certain Converging Series**](https://peteroupc.github.io/bernoulli.html#Certain_Converging_Series)").
    - Functions whose integral is an irrational number.
    - Closed shapes inside the unit square whose area is an irrational number.  (Includes algorithms that tell whether a box lies inside, outside, or partly inside or outside the shape.)    [**Example.**](https://peteroupc.github.io/bernoulli.html#pi___4)
    - Generate a uniform (_x_, _y_) point inside a closed shape, then return 1 with probability _x_.  For what shapes is the expected value of _x_ an irrational number?  [**Example.**](https://peteroupc.github.io/bernoulli.html#4_3___pi)
- Given integer _m_&ge;0, rational number 0&lt;_k_&lt;exp(1) (and especially $k=1$ or $k=2$), and unknown heads probability 0&le;_&lambda;_&le;1, find a [**Bernoulli factory**](https://peteroupc.github.io/bernoulli.html) for&mdash;

    $$f(\lambda)=\exp(-(\exp(m+\lambda)-(k(m+\lambda)))) = \frac{\exp(-\exp(m+\lambda))}{\exp(-(k(m+\lambda)))},\tag{PD}$$

    that, as much as possible, avoids calculating $h(\lambda) = \exp(m+\lambda)-k(m+\lambda)$, and especially avoids floating-point operations; in this sense, the more implicitly the Bernoulli factory works with irrational or transcendental functions, the better.  The right-hand side of (PD) can be implemented by [**ExpMinus**](https://peteroupc.github.io/bernoulli.html#ExpMinus_exp_minus__z) and division Bernoulli factories, but is inefficient and heavyweight due to the need to calculate $\epsilon$ for the division factory.  In addition there is a Bernoulli factory that first calculates $h(\lambda)$ and $floor(h(\lambda))$ using constructive reals and then runs **ExpMinus**, but this is likewise far from lightweight.

On the statement:

> Given that $f:[0,1]\to (0,1]$ is convex, the polynomials $(g_n) = (B_n(f) - \max\lbrace\text{abs}(B_n(f)(\lambda)-f(\lambda))) : 0\le\lambda\le 1\rbrace$ (where $n$ is a positive integer power of 2) are in Bernstein form of degree $n$, converge to $f$ from below, and satisfy: $(g_{2n}-g_{n})$ is a polynomial with nonnegative Bernstein coefficients once it's rewritten to a polynomial in Bernstein form of degree exactly $2n$. The same is true for the polynomials $(g_n) = (B_n(f) - \text{abs}(B_n(f)(1/2)-f(1/2)))$, if $f$ is also symmetric about 1/2.

...Jessica Taylor on November 3, 2026 let me know of a counterexample involving $1/2 + (x-1/2)^2$, and Ma and Zhang (2026)[^31] extended this counterexample to a broader family of functions.

Prove or disprove:

- Let $f:D\to [0,1]$, where $D\subseteq [0,1]$.  The following conditions are _necessary_ for $f$ to be [**_strongly simulable_**](https://www.reddit.com/r/probabilitytheory/comments/1v37hc8) (see definition later):

    1. $f$ is constant on its domain, or is continuous and polynomially bounded on its domain (_polynomially bounded_ means, both $f$ and $1-f$ are not less than min($x^n$, $(1-x)^n$) for some integer $n$ (Keane and O'Brien 1994)[^27]), and
    2. $f(0)$ is 0 or 1 if 0 is in $f$'s domain and $f(1)$ is 0 or 1 whenever 1 is in $f$'s domain, and
    3. if $f(0) = 0$ or $f(1) = 0$ or both, then there is a polynomial $g(x):[0,1]\to [0,1]$ with computable coefficients, such that $g(0) = f(0)$ and $g(1) = f(1)$ whenever 0 or 1, respectively, is in the domain of $f$, and such that $g(x)\gt f(x)$ for every $x$ in the domain of $f$, except at 0 and 1, and
    4. if $f(0) = 1$ or $f(1) = 1$ or both, then there is a polynomial $h(x):[0,1]\to [0,1]$ with computable coefficients, such that $h(0) = f(0)$ and $h(1) = f(1)$ whenever 0 or 1, respectively, is in the domain of $f$, and such that $h(x)\lt f(x)$ for every $x$ in the domain of f, except at 0 and 1.

    _Strongly simulable_ means that an algorithm exists to toss heads with probability $f(\lambda)$ using the coin and no other sources of randomness, and the algorithm terminates with probability 1 (that is, almost surely, or the event of terminating has Lebesgue measure 1), where $f$ is a known function and $\lambda$ is known to be in $D$ but otherwise unknown.

    It's possible that the conditions given are not necessary, and weaker conditions hold; for example: "0 is not in the domain of $f$, or $f$ can be extended to a Lipschitz-continuous function on $[0, \epsilon)$ for some $\epsilon>0$".  A tricky example of such a function is $f(x)=(\sin(1/x)/4+1/2)\cdot(1-(1-x)^n)$ for $n\ge 1$ ($f(0)=0$), which is strongly simulable at 0 and is Lipschitz at, say, $[0, 0.01]$.  ($(1-x)^n$ is the probability of the biased coin showing zero $n$ times in a row.)  Keane and O'Brien already showed strong simulability when $D$ contains neither 0 nor 1.

<a id=Notes></a>

## Notes

[^1]: See also the following questions on _Mathematics Stack Exchange_ and _MathOverflow_: [**Converging polynomials**](https://math.stackexchange.com/questions/3904732/what-are-ways-to-compute-polynomials-that-converge-from-above-and-below-to-a-con), [**Error bounds**](https://mathoverflow.net/questions/442057/explicit-and-fast-error-bounds-for-approximating-continuous-functions), [**A conjecture**](https://mathoverflow.net/questions/427595/a-conjecture-on-consistent-monotone-sequences-of-polynomials-in-bernstein-form).

[^2]: As discussed later, the Bernstein polynomials solve this question for functions no "smoother" than arbitrary functions in $C^2[0, 1]$, but their convergence rate is $O(1/n)$ in general.  For some of these functions, there may be rational-function approximations or more practical methods with a faster convergence rate.  By contrast, results for functions "smoother" than $C^2$ are hard to find.

[^3]: An example of $X$ is $\mathbb{P}(X=a) = p (1-p)^a$ where $0 < p < 1$ is a known rational.  This question's requirements imply that $\sum_{a\ge 0}\max_\lambda \text{abs}(\gamma_a(\lambda)) \le 1$.  The proof of Keane and O'Brien (1994) produces a convex combination of polynomials with 0 and 1 as Bernstein coefficients, but the combination is difficult to construct (it requires finding maximums, for example) and so this proof does not appropriately answer this question.

[^4]: Łatuszyński, K., Kosmidis, I., Papaspiliopoulos, O., Roberts, G.O., "[**Simulating events of unknown probabilities via reverse time martingales**](https://arxiv.org/abs/0907.4018v2)", arXiv:0907.4018v2 [stat.CO], 2009/2011; Random Struct. Alg., 38: 441-452 (2011). [**https://doi.org/10.1002/rsa.20333**](https://doi.org/10.1002/rsa.20333)

[^5]: Nacu, Şerban, and Yuval Peres. "[**Fast simulation of new coins from old**](https://doi.org/10.1214/105051604000000549)", The Annals of Applied Probability 15, no. 1A (2005): 93-115.

[^6]: Holtz, O., Nazarov, F. & Peres, Y. New Coins from Old, Smoothly. Constr Approx 33, 331–363 (2011). [**https://doi.org/10.1007/s00365-010-9108-5**](https://doi.org/10.1007/s00365-010-9108-5)

[^7]: The condition on nonnegative Bernstein coefficients ensures that not only the polynomials "increase" to $f(\lambda)$, but also their Bernstein coefficients.  This condition is equivalent in practice to the following statement (Nacu & Peres 2005). For every integer $n\ge 1$ that's a power of 2, $a(2n, k)\ge\mathbb{E}[a(n, X_{n,k})]= \left(\sum_{i=0}^k a(n,i) {n\choose i}{n\choose {k-i}}/{2n\choose k}\right)$, where $a(n,k)$ is the degree-$n$ polynomial's $k$-th Bernstein coefficient, where $0\le k\le 2n$ is an integer, and where $X_{n,k}$ is a hypergeometric($2n$, $k$, $n$) random variable.  A hypergeometric($2n$, $k$, $n$) random variable is the number of "good" balls out of $k$ balls taken uniformly at random, all at once, from a bag containing $2n$ balls, $n$ of which are "good".

[^8]: [**E. Voronovskaya, "Détermination de la forme asymptotique d'approximation des fonctions par les polynômes de M. Bernstein"**](https://scholar.google.com/scholar?q=E.+Voronovskaya,+Détermination+de+la+forme+asymptotique+dapproximation+des+fonctions+par+les+polynômes+de+M.+Bernstein), 1932.

[^9]: Lorentz, G.G. The degree of approximation by polynomials with positive coefficients. Math. Ann. 151, 239–251 (1963). [**https://doi.org/10.1007/BF01398235**](https://doi.org/10.1007/BF01398235)

[^10]: Sevy, J., “Acceleration of convergence of sequences of simultaneous approximants”, dissertation, Drexel University, 1991. [**https://doi.org/10.17918/00010296**](https://doi.org/10.17918/00010296)

[^11]: Waldron, S., "[**Increasing the polynomial reproduction of a quasi-interpolation operator**](https://www.sciencedirect.com/science/article/pii/S0021904508001640)", Journal of Approximation Theory 161 (2009). [**https://doi.org/10.1016/j.jat.2008.08.011**](https://doi.org/10.1016/j.jat.2008.08.011)

[^12]: Costabile, F., Gualtieri, M.I., Serra, S., “Asymptotic expansion and extrapolation for Bernstein polynomials with applications”, BIT 36 (1996). [**https://doi.org/10.1007/BF01733787**](https://doi.org/10.1007/BF01733787)

[^13]: Han, Xuli. “Multi-node higher order expansions of a function.” Journal of Approximation Theory 124.2 (2003): 242-253. [**https://doi.org/10.1016/j.jat.2003.08.001**](https://doi.org/10.1016/j.jat.2003.08.001)

[^14]: Khosravian-Arab, H., Dehghan, M. & Eslahchi, M.R. A new approach to improve the order of approximation of the Bernstein operators: theory and applications. _Numerical Algorithms_ 77, 111–150 (2018). [**https://doi.org/10.1007/s11075-017-0307-z**](https://doi.org/10.1007/s11075-017-0307-z).

[^15]: Micchelli, Charles. "[**The saturation class and iterates of the Bernstein polynomials**](https://www.sciencedirect.com/science/article/pii/0021904573900282)", Journal of Approximation Theory 8, no. 1 (1973): 1-18. [**https://doi.org/10.1016/0021-9045%2873%2990028-2**](https://doi.org/10.1016/0021-9045%2873%2990028-2)

[^16]: Güntürk, C. Sinan, and Weilin Li. "[**Approximation with one-bit polynomials in Bernstein form**](https://arxiv.org/pdf/2112.09183)", arXiv:2112.09183 (2021); Constr Approx 57, 601–630 (2023). [**https://doi.org/10.1007/s00365-022-09608-y**](https://doi.org/10.1007/s00365-022-09608-y)

[^17]: Güntürk, C. Sinan, and Weilin Li. "[**Approximation of functions with one-bit neural networks**](https://arxiv.org/abs/2112.09181)", arXiv:2112.09181 (2021).

[^18]: Draganov, B.R., "[**Simultaneous approximation by the Bernstein operator**](https://www.fmi.uni-sofia.bg/sites/default/files/dissertation_work_doctor_of_science/dissdsci_borislavdraganov.pdf)", dissertation, Sofia University "St. Kliment Ohridski", 2024.

[^19]: Tachev, Gancho. "[**Linear combinations of two Bernstein polynomials**](https://doi.org/10.3934/mfc.2022061)", _Mathematical Foundations of Computing_, 2022.

[^20]: If the inequality holds, then there is $C_0>0$ such that the polynomials $(g_n)$ in Bernstein form of degree 2, 4, 8, ..., $2^i$, ..., defined as $g_n=B_n(W_n(f; \lambda); \lambda) - C_0 M/n^{r/2}$, converge from below to $f$ and satisfy: $(g_{2n}-g_{n})$ is a polynomial with nonnegative Bernstein coefficients once it's rewritten to a polynomial in Bernstein form of degree exactly $2n$; see Nacu and Peres (2005)[^5]. $\sigma_{n,k,i}$ is the probability that a hypergeometric($2n$, $k$, $n$) random variable equals $i$.

[^21]: Ioan Gavrea, Mircea Ivan, "A note on the fixed points of positive linear operators", Journal of Approximation Theory (227), 2018, [**https://doi.org/10.1016/j.jat.2017.12.001.**](https://doi.org/10.1016/j.jat.2017.12.001).

[^22]: Păltănea, R., _Approximation Theory Using Positive Linear Operators_, Birkhäuser, 2004. [**https://doi.org/10.1007/978-1-4612-2058-9**](https://doi.org/10.1007/978-1-4612-2058-9)

[^23]: Finta Z., "Bernstein type operators having 1 and $x^j$ as fixed points", Cent. Eur. J. Math., 11 (2013), pp. 2257-2261. [**https://doi.org/10.2478/s11533-013-0310-0**](https://doi.org/10.2478/s11533-013-0310-0)

[^24]: If $W_n(f; 0)=f(0)$ and $W_n(f; 1)=f(1)$ for every $n$, then the inequality is automatically true when $k=0$ and $k=2n$, so that the statement has to be checked only for $0\lt k\lt 2n$.  If, in addition, $W_n$ is symmetric about 1/2, so that $W_n(f; \lambda)=W_n(f; 1-\lambda)$ whenever $0\le \lambda\le 1$, then the statement has to be checked only for $0\lt k\le n$ (since the values $\sigma_{n,k,i} = {n\choose i}{n\choose {k-i}}/{2n \choose k}$ are symmetric in that they satisfy $\sigma_{n,k,i}=\sigma_{n,k,k-i}$).<br>Special cases for this question are if $W_n = 2 f - B_n(f)$ and $r$ is 3 or 4, or $W_n = B_n(B_n(f))+3(f-B_n(f))$ and $r$ is 5 or 6; these cases correspond to the iterated Boolean sum of Bernstein polynomials: $B_n(W_n)=f-(f-B_n(f))^k$ (where the $^k$ indicates $k$-fold nesting).

[^25]: Adcock, B., Platte, R.B., Shadrin, A., “Optimal sampling rates for approximating analytic functions from pointwise samples", IMA Journal of Numerical Analysis 39(3), July 2019. [**https://doi.org/10.1093/imanum/dry024**](https://doi.org/10.1093/imanum/dry024)

[^26]: Two papers, both of which appear to involve significant help of artificial-intelligence tools, claim results on this question: "[**Finite moments of the number of tosses in Bernoulli factories: The Besov condition is sufficient but not necessary**](https://github.com/paatai/nazarov-problems/blob/main/paper/factory-moments/main.pdf)", curated by P. Ivanisvili, Dec. 8, 2026; "[**Finite moments of nonadaptive Bernoulli factories: an exact approximation criterion**](https://github.com/LUOLINGc325/EDGE-Public/blob/main/papers/nonadaptive-bernoulli-moment-characterization/paper.en.md), Nov. 25, 2026.

[^27]: Keane, M. S., and O'Brien, G. L., "A Bernoulli factory", _ACM Transactions on Modeling and Computer Simulation_ 4(2), 1994. [**https://doi.org/10.1145/175007.175019**](https://doi.org/10.1145/175007.175019)

[^28]: Mossel, Elchanan, and Yuval Peres. New coins from old: computing with unknown bias. Combinatorica, 25(6), pp.707-724, 2005. With an appendix by Christopher Hillar. [**https://doi.org/10.1007/s00493-005-0043-1**](https://doi.org/10.1007/s00493-005-0043-1)

[^29]: On pushdown automata: Etessami and Yannakakis ("Recursive Markov chains, stochastic grammars, and monotone systems of nonlinear equations", _Journal of the ACM_ 56(1), pp.1-66, 2009) showed that pushdown automata with rational probabilities are equivalent to recursive Markov chains (with rational transition probabilities), and that for every recursive Markov chain, the system of polynomial equations has nonnegative coefficients. But this paper doesn't deal with the case of recursive Markov chains where the transition probabilities cannot just be rational, but can also be $\lambda$ and $1-\lambda$ where $\lambda$ is an unknown rational or irrational probability of heads.  Also, Banderier and Drmota ("Formulae and asymptotics for coefficients of algebraic functions", _Combinatorics, Probability and Computing_ 24(1), pp.1-53., 2014, [**https://doi.org/10.1017/S0963548314000728**](https://doi.org/10.1017/S0963548314000728)) showed the asymptotic behavior of power series solutions $f(\lambda)$ of a polynomial system, where both the series and the system have nonnegative real coefficients. Notably, functions of the form $\lambda^{1/p}$ where $p\ge 3$ is not a power of 2, are not possible solutions, because their so-called "critical exponent" is not dyadic. But the result seems not to apply to _piecewise_ power series such as $\min(\lambda,1-\lambda)$, which are likewise algebraic functions.

[^30]: Wästlund, J., "[**Functions arising by coin flipping**](https://www.math.chalmers.se/~wastlund/coinFlip.pdf)", 1999.

[^31]: Haobo Ma, Wenlin Zhang (2026). Sharp corrections for Occil's Bernstein question: beyond Taylor's counterexample. Mathesis, version 2. [**https://doi.org/10.5281/zenodo.24663756**](https://doi.org/10.5281/zenodo.24663756)
