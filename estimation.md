# Randomized Estimation Algorithms

[**Peter Occil**](mailto:poccil14@gmail.com)

<a id=Introduction></a>

## Introduction

Suppose there is an endless stream of numbers, each generated at random and independently from each other, and as many numbers can be sampled from the stream as desired.  These numbers are called _random variates_.  This page presents general-purpose algorithms for estimating the mean value (“long-run average”) of those variates, or estimating the mean value of a function of those numbers.  The estimates are either _unbiased_ (the average of multiple estimates tends to the ideal mean value as more estimates are averaged), or they come close to the ideal value with a user-specified error tolerance.

The algorithms are described to make them easy to implement by programmers.

Not yet covered are the following algorithms:

- Unbiased mean estimation algorithms that take a sequence of estimators that get better and better at estimating the desired mean (for example, estimators that average an increasing number of sample points).  See, for example, Vihola (2018\)[^1].

<a id=About_This_Document></a>

### About This Document

**This is an open-source document; for an updated version, see the** [**source code**](https://github.com/peteroupc/peteroupc.github.io/raw/master/estimation.md) **or its** [**rendering on GitHub**](https://github.com/peteroupc/peteroupc.github.io/blob/master/estimation.md)**.  You can send comments on this document on the** [**GitHub issues page**](https://github.com/peteroupc/peteroupc.github.io/issues)**.

My audience for this article is **computer programmers with mathematics knowledge, but little or no familiarity with calculus**.

I encourage readers to implement any of the algorithms given in this page, and report their implementation experiences.  In particular, [**I seek comments on the following aspects**](https://github.com/peteroupc/peteroupc.github.io/issues/18):

- Are the algorithms in this article easy to implement? Is each algorithm written so that someone could write code for that algorithm after reading the article?
- Does this article have errors that should be corrected?
- Are there ways to make this article more useful to the target audience?

Comments on other aspects of this document are welcome.

<a id=Concepts></a>

## Concepts

The following concepts are used in this document.

The _closed unit interval_ (written as \[0, 1\]) means the set consisting of 0, 1, and every real number in between.

Each algorithm takes a stream of independent random variates (numbers).  These variates follow a _probability distribution_ or simply _distribution_, or a rule that says which kinds of numbers have greater probability of occurring than others.  A distribution has the following properties.

- The _expectation_, _expected value_, or _mean_ is the “long-run average” value of the distribution.  It is expressed as **E**\[_X_\], where _X_ is a number taken from the stream.  If **E**\[_X_\] exists, then with probability 1, the average of the first _n_ sampled items taken from the stream approaches the expected value as _n_ gets large (as a result of the _law of large numbers_).
- An _n<sup>th</sup> moment_ is the expected value of _X_<sup>_n_</sup>.
- An _n<sup>th</sup> central moment (about the mean)_ is the expected value of (_X_ &minus; _&mu;_)<sup>_n_</sup>, where _&mu;_ is the distribution's mean.  The 2nd central moment is called _variance_.
- An _n<sup>th</sup> absolute central moment_ is the expected value of abs(_X_ &minus; _&mu;_)<sup>_n_</sup>, where _&mu;_ is the distribution's mean.  This is the same as the central moment when _n_ is even.

Some distributions don't have an _n_<sup>th</sup> moment for a particular _n_.  This usually means the _n_<sup>th</sup> power of the stream's numbers varies so wildly that it can't be estimated accurately.  If a distribution has an _n_<sup>th</sup> moment, it also has a _k_<sup>th</sup> moment for every integer _k_ greater than 0 and less than _n_.

The _relative error_ of an estimation algorithm is abs(_est_/_trueval_) &minus; 1, where _est_ is the estimate and _trueval_ is the ideal expected value.

<a id=A_Relative_Error_Algorithm_for_a_Bernoulli_Stream></a>

## A Relative-Error Algorithm for a Bernoulli Stream

The following algorithm from Huber (2017\)[^2] estimates the probability that a stream of random zeros and ones produces the number 1.  The algorithm's relative error is independent of that probability, however, and the algorithm produces _unbiased_ estimates.  Specifically, the stream of numbers has the following properties:

- The stream produces only zeros and ones (that is, the stream follows the **Bernoulli distribution**).
- The stream of numbers can't take on the value 0 with probability 1.
- The stream's mean (expected value) is unknown.

The algorithm, also known as _Gamma Bernoulli Approximation Scheme_, has the following parameters:

- _&epsilon;_, _&delta;_: Both parameters must be greater than 0, and _&epsilon;_ must be 3/4 or less, and _&delta;_ must be less than 1.

With this algorithm, the relative error will be no greater than _&epsilon;_ with probability 1 &minus; _&delta;_ or greater.  However, the estimate can be higher than 1 with probability greater than 0.

The algorithm, called **Algorithm A** in this document, follows.

1. Calculate the minimum number of samples _k_.  There are two suggestions.  The simpler one is _k_ = ceil(&minus;6 &times; ln(2/_&delta;_)/(_&epsilon;_<sup>2</sup> &times; (4 &times; _&epsilon;_&minus;3))).  A more complicated one is the smallest integer _k_ such that gammainc(_k_,(_k_&minus;1)/(1+_&epsilon;_)) + (1 &minus; gammainc(_k_,(_k_&minus;1)/(1&minus;_&epsilon;_))) &le; _&delta;_, where gammainc is the regularized lower incomplete gamma function.
2. Take samples from the stream until _k_ 1's are taken this way.  Let _r_ be the total number of samples taken this way.
3. Generate _g_, a gamma random variate with shape parameter _r_ and scale 1, then return (_k_&minus;1)/_g_.

> **Notes**:
>
> 1. As noted in Huber 2017, if we have a stream of random variates that take on values in the closed unit interval, but have unknown mean, we can transform each number by&mdash;
>
>    1. generating _u_, a uniform random variate between 0 and 1, then
>    2. changing that number to 1 if _u_ is less than that number, or 0 otherwise,
>
>    and we can use the new stream of zeros and ones in the algorithm to get an unbiased estimate of the unknown mean.
> 2. As can be seen in Feng et al. (2016\)[^3], the following is equivalent to steps 2 and 3 of _Algorithm A_: "Let G be 0. Do this _k_ times: 'Flip a coin until it shows heads, let _r_ be the number of flips (including the last), generate a gamma random variate with shape parameter _r_ and scale 1, and add that variate to G.' The estimated probability of heads is then (_k_&minus;1)/G.", and the following is likewise equivalent if the stream of random variates follows a (zero-truncated) "geometric" distribution with unknown mean: "Let G be 0. Do this _k_ times: 'Take a sample from the stream, call it _r_, generate a gamma random variate with shape parameter _r_ and scale 1, and add that variate to G.' The estimated mean is then (_k_&minus;1)/G." (This is with the understanding that the geometric distribution is defined differently in different academic works.)  The geometric algorithm produces unbiased estimates just like _Algorithm A_.
> 3. The generation of a gamma random variate and the division by that variate can cause numerical errors in practice, such as rounding and cancellations, unless care is taken.
> 4. Huber proposes another algorithm that claims to be faster when the mean is bounded away from zero; see (Huber 2022)[^4].

<a id=A_Relative_Error_Algorithm_for_a_Bounded_Stream></a>

## A Relative-Error Algorithm for a Bounded Stream

The following algorithm comes from Huber and Jones (2019\)[^5]; see also Huber (2017\)[^6].  It estimates the expected value of a stream of random variates with the following properties:

- The numbers in the stream lie in the closed unit interval.
- The stream of numbers can't take on the value 0 with probability 1.
- The stream's mean (expected value) is unknown.

The algorithm has the following parameters:

- _&epsilon;_, _&delta;_: Both parameters must be greater than 0, and _&epsilon;_ must be 1/8 or less, and _&delta;_ must be less than 1.

With this algorithm, the relative error will be no greater than _&epsilon;_ with probability 1 &minus; _&delta;_ or greater.  However, the estimate has a nonzero probability of being higher than 1.

This algorithm is not guaranteed to produce unbiased estimates.

The algorithm, called **Algorithm B** in this document, follows.

1. Set _k_ to ceil(2 &times; ln(6/_&delta;_)/_&epsilon;_<sup>2/3</sup>).
2. Set _b_ to 0 and _n_ to 0.
3. (Stage 1: Modified gamma Bernoulli approximation scheme.) While _b_ is less than _k_:
    1. Add 1 to _n_.
    2. Take a sample from the stream, call it _s_.
    3. With probability _s_ (for example, if a newly generated uniform random variate between 0 and 1 is less than _s_), add 1 to _b_.
4. Set _gb_ to _k_ + 2, then generate a gamma random variate with shape parameter _n_ and scale 1, then divide _gb_ by that variate.
5. (Find the sample size for the next stage.) Set _c1_ to 2 &times; ln(3/_&delta;_).
6. Generate a Poisson random variate with mean _c1_/(_&epsilon;_ &times; _gb_), call it _n_.
7. Run the standard deviation subalgorithm (given later) _n_ times.  Set _A_ to the number of 1's returned by that subalgorithm this way.
8. Set _csquared_ to (_A_ / _c1_ + 1 / 2 + sqrt(_A_ / _c1_ + 1 / 4)) * (1 + _&epsilon;_<sup>1 / 3</sup>)<sup>2</sup> &times; _&epsilon;_/_gb_.
9. Set _n_ to ceil((2 &times; ln(6/_&delta;_)/_&epsilon;_<sup>2</sup>)/(1&minus;_&epsilon;_<sup>1/3</sup>)), or an integer greater than this.
10. (Stage 2: Light-tailed sample average.)  Set _e0_ to _&epsilon;_<sup>1/3</sup>.
11. Set _mu0_ to _gb_/(1&minus;_e0_<sup>2</sup>).
12. Set _alpha_ to _&epsilon;_/(_csquared_ &times; _mu0_).
13. Set _w_ to _n_ &times; _mu0_.
14. Do the following _n_ times:
    1. Get a sample from the stream, call it _g_.  Set _s_ to _alpha_ &times; (_g_&minus;_mu0_).
    2. If _s_&ge;0, add ln(1+_s_+_s_ &times; _s_/2)/_alpha_ to _w_.  Otherwise, subtract ln(1&minus;_s_+_s_ &times; _s_/2)/_alpha_ from _w_.
15. Return _w_/_n_.

The standard deviation subalgorithm follows.

1. Generate 1 or 0 with equal probability.  If 1 was generated this way, return 0.
2. Get two samples from the stream, call them _x_ and _y_.
3. Generate _u_, a uniform random variate between 0 and 1.
4. If _u_ is less than (_x_&minus;_y_)<sup>2</sup>, return 1.  Otherwise, return 0.

> **Notes:**
>
> 1. As noted in Huber and Jones, if the stream of random variates takes on values in the interval [0, _m_], where _m_ is a known number, we can divide the stream's numbers by _m_ before using them in _Algorithm B_, and the algorithm will still work.
> 2. While this algorithm is exact in theory (assuming computers can store real numbers of any precision), practical implementations of it can cause numerical errors, such as rounding and cancellations, unless care is taken.

<a id=An_Absolute_Error_Adaptive_Algorithm></a>

## An Absolute-Error Adaptive Algorithm

The following algorithm comes from Kunsch et al. (2019\)[^7].  It estimates the mean of a stream of random variates with the following properties:

- The distribution of numbers in the stream has a finite _q_<sup>th</sup> absolute central moment and _p_<sup>th</sup> absolute central moment
- The exact _q_<sup>th</sup> absolute central moment and _p_<sup>th</sup> absolute central moment need not be known in advance.
- The _q_<sup>th</sup> absolute central moment's _q_<sup>th</sup> root divided by the _p_<sup>th</sup> absolute central moment's _p_<sup>th</sup> root is no more than $\kappa$, where $\kappa$ is 1 or greater. (The _q_<sup>th</sup> absolute central moment's _q_<sup>th</sup> root is also known as _standard deviation_ if _q_ = 2, and _mean absolute deviation_ if _q_ = 1; similarly for _p_.)

The algorithm works by first estimating the _p_<sup>th</sup> absolute central moment of the stream, then using the estimate to determine a sample size for the next step, which actually estimates the stream's mean.

This algorithm is not guaranteed to produce unbiased estimates.

The algorithm has the following parameters:

- _&epsilon;_, _&delta;_: Both parameters must be greater than 0, and _&delta;_ must be less than 1.  The algorithm will return an estimate within _&epsilon;_ of the ideal expected value with probability 1 &minus; _&delta;_ or greater, and the estimate will not go beyond the bounds of the stream's numbers.  The algorithm is not guaranteed to maintain a finite mean squared error or expected error in its estimates.
- _p_: The degree of the _p_<sup>th</sup> absolute central moment that the algorithm will estimate to determine the mean.
- _q_: The degree of the _q_<sup>th</sup> absolute central moment  _q_ must be greater than _p_.
- $\kappa$: Maximum value allowed for the following value: the _q_<sup>th</sup> absolute central moment's  _q_<sup>th</sup> root divided by the _p_<sup>th</sup> absolute central moment's _p_<sup>th</sup> root.  (If _p_ = 2 and _q_ = 4, this is the maximum value allowed for the kurtosis's 4th root (Hickernell et al. 2012\)[^8] [^9].) $\kappa$ may not be less than 1.

Both _p_ and _q_ must be 1 or greater and are usually integers.

For example:

- With parameters _p_ = 2, _q_ = 4, _&epsilon;_ = 1/10, _&delta;_ = 1/16, $\kappa$ = 1.1, the algorithm assumes the stream's numbers are distributed so that the kurtosis's 4th root, that is, the 4th absolute central moment's 4th root (_q_=4) divided by the standard deviation (_p_=2), is no more than 1.1 (or alternatively, the kurtosis is no more than 1.1<sup>4</sup> = 1.4641), and will return an estimate that's within 1/10 of the ideal mean with probability at least (1 &minus; 1/16) or 15/16.
- With parameters _p_ = 1, _q_ = 2, _&epsilon;_ = 1/10, _&delta;_ = 1/16, $\kappa$ = 2, the algorithm assumes the stream's numbers are distributed so that the standard deviation (_q_=2) divided by the mean deviation (_p_=1) is no more than 2, and will return an estimate that's within 1/10 of the ideal mean with probability at least (1 &minus; 1/16) or 15/16.

The algorithm, called **Algorithm C** in this document, follows.

1. If $\kappa$ is 1:
    1. Set _n_ to ceil(ln(1/_&delta;_)/ln(2))+1 (or an integer greater than this).
    2. Get _n_ samples from the stream and return (_mn_ + _mx_)/2, where _mx_ is the highest sample and _mn_ is the lowest.
2. Set _k_ to ceil((2*ln(1/_&delta;_))/ln(4/3)).  If _k_ is even[^10], add 1 to _k_.
3. Set _kp_ to _k_.
4. Set $\kappa$ to $\kappa$<sup>(_p_ &times; _q_/(_q_&minus;_p_))</sup>.
5. If _q_ is 2 or less:
    - Set _m_ to ceil(3 &times; $\kappa$ &times; 48<sup>1/(_q_&minus;1)</sup>) (or an integer greater than this); set _s_ to 1+1/(_q_&minus;1); set _h_ to 16<sup>1/(_q_&minus;1)</sup> &times; $\kappa$/_&epsilon;_<sup>_s_</sup>.
6. If _q_ is greater than 2:
    - Set _m_ to ceil(144 &times; $\kappa$); set _s_ to 2; set _h_ to 16 &times; $\kappa$/_&epsilon;_<sup>_s_</sup>.
7. (Stage 1: Estimate _p_<sup>th</sup> absolute central moment to determine number of samples for stage 2.)  Create _k_ many blocks.  For each block:
    1. Get _m_ samples from the stream.
    2. Add the samples and divide by _m_ to get this block's sample mean, _mean_.
    3. Calculate the estimate of the _p_<sup>th</sup> absolute central moment for this block, which is: ((_block_\[0\] &minus; _mean_)<sup>_p_</sup> + _block_\[1\] &minus; _mean_)<sup>_p_</sup> + ... + _block_\[_k_&minus;1\] &minus; _mean_)<sup>_p_</sup>)/_m_, where _block_\[_i_\] is the sample at position _i_ of the block (positions start at 0).
8. (Find the median of the _p_<sup>th</sup> absolute central moment estimates.)  Sort the estimates calculated by step 7 in ascending order, and set _median_ to the value in the middle of the sorted list (at position floor(_k_/2) with positions starting at 0); this works because _k_ is odd.
9. (Calculate sample size for the next stage.)  Set _mp_ to max(1, ceil(_h_ &times;  _median_<sup>_s_</sup>)), or an integer greater than this.
10. (Stage 2: Estimate of the sample mean.) Create _kp_ many blocks.  For each block:
    1. Get _mp_ samples from the stream.
    2. Add the samples and divide by _mp_ to get this block's sample mean.
11. (Find the median of the sample means.  It can be shown that this is an unbiased estimate of the mean when _kp_ is 1 or 2, but not one for any _kp_ > 2.)  Sort the sample means from step 10 in ascending order, and return the value in the middle of the sorted list (at position floor(_kp_/2) with positions starting at 0); this works because _kp_ is odd.

> **Notes:**
>
> 1. The interval $[\hat{\mu} - \epsilon, \hat{\mu} + \epsilon]$ is also known as a _confidence interval_ for the mean, with _confidence level_ at least 1 &minus; _&delta;_ (where $\hat{\mu}$ is an estimate of the mean returned by _Algorithm C_).
> 2. If the stream of random variates meets the condition for _Algorithm C_ for a given _q_, _p_, and $\kappa$, then it still meets that condition when those variates are multiplied by a constant, when a constant is added to them, or both.
> 3. Theorem 3.4 of Kunsch et al. (2019\)[^7] shows that there is no mean estimation algorithm that&mdash;
>      - produces an estimate within a user-specified error tolerance with probability greater than a user-specified value, and
>      - works for all streams whose distribution is known only to have finite moments (the moments are bounded but the bounds are unknown).
> 4. There is also a mean estimation algorithm for very high dimensions, which works if the stream of multidimensional variates has a finite variance (Lee and Valiant 2022)[^11], but this algorithm is impractical &mdash; it requires millions of samples at best.
>
>
> **Examples:**
>
> 1. To estimate the probability of heads of a coin that produces either 1 with an unknown probability in the interval \[_&mu;_, 1&minus;_&mu;_\], or 0 otherwise, we can take _q_ = 4, _p_ = 2, and $\kappa$ &ge; (1/min(_&mu;_, 1&minus;_&mu;_))<sup>1/4</sup> (Kunsch et al. 2019, Lemma 3.6).
> 2. The kurtosis of a Poisson distribution with mean _&mu;_ is (3 + 1/_&mu;_).  Thus, for example, to estimate the mean of a stream of Poisson variates with mean _&nu;_ or greater but otherwise unknown, we can take _q_ = 4, _p_ = 2, and $\kappa$ &ge; (3 + 1/_&nu;_)<sup>1/4</sup>.
> 3. The kurtosis of an exponential distribution is 9 regardless of its rate.  Thus, to estimate the mean of a stream of exponential variates with unknown mean, we can take _q_ = 4, _p_ = 2, and $\kappa$ &ge; 9<sup>1/4</sup> = sqrt(3).

<a id=Estimating_the_Mode></a>

## Estimating the Mode

Suppose there is an endless stream of items, each generated at random and independently from each other, and we can sample as many items from the stream as we want.  Then the following algorithm estimates the most frequently occurring item, called the _mode_.(Dutta and Goswami 2010)[^12]  This assumes the following are known:

- Exactly one item has a greater probability of occurring than the others.
- $\epsilon$ is greater than 0 and less than one half of the smallest possible difference between the mode's probability and the next most probable item's probability.
- $\delta$ is greater than 0 and less than 1.
- _n_ is the number of distinct items that can be taken.

The following algorithm correctly estimates the mode with probability $1-\delta$.

1. Calculate _m_ = ceil($\frac{(4\epsilon+3)(\ln(\frac{n}{\delta})+\ln(2))}{6\epsilon^2}$).
2. Take _m_ items from the stream.  If one item occurs more frequently than any other item taken this way, return the most frequent item.  Otherwise, return an arbitrary but fixed item (among the items the stream can take).

<a id=Estimating_a_Function_of_the_Mean></a>

## Estimating a Function of the Mean

_Algorithm C_ can be used to estimate a function of the mean of a stream of random variates with unknown mean.  Specifically, the goal is to estimate _f_(**E**[**z**]), where:

- **z** is a number produced by the stream.
- _f_ is a known continuous function.
- The stream's numbers can take on a single value with probability 1.

The following algorithm takes the following parameters:

- _p_, _q_, and $\kappa$ are as defined in _Algorithm C_.
- _&epsilon;_, _&delta;_: The algorithm will return an estimate within _&epsilon;_ of _f_(**E**[**z**]) with probability 1 &minus; _&delta;_ or greater, and the estimate will be in the closed unit interval.

The algorithm works only if:

- Each number produced by the stream **z** satisfies 0 &le; **z** &le; 1.
- _f_(_x_) maps the closed unit interval to itself.
- Like _Algorithm C_, the _q_<sup>th</sup> absolute central moment's _q_<sup>th</sup> root divided by the _p_<sup>th</sup> absolute central moment's _p_<sup>th</sup> root is no more than $\kappa$, where $\kappa$ is 1 or greater.

The algorithm, called **Algorithm D** in this document, follows.

1. Calculate _&gamma;_ as a number equal to or less than _&psi;_(_&epsilon;_), or an _inverse modulus of continuity_, which is found by taking a so-called _modulus of continuity_ of _f_(_x_), call it _&omega;_(_h_), and solving the equation _&omega;_(_h_) = _&epsilon;_ for _h_.
    - Loosely speaking, a modulus of continuity _&omega;_(_h_) for a function $f$ gives the maximum range of _f_ in a window of size _h_.
    - For example, if _f_ is _Lipschitz continuous_ with Lipschitz constant _M_ or less[^13], it admits a modulus of continuity equal to _&omega;_(_h_) = _M_ &times; _h_. The solution for _&psi;_ is then _&psi;_(_&epsilon;_) = _&epsilon;_/_M_.
    - Because _f_ is continuous on an interval $[a,b]$, it's guaranteed to have a modulus of continuity (by the Heine&ndash;Cantor theorem; see also a [**related question**](https://stats.stackexchange.com/questions/522429)).
2. Run _Algorithm C_ with the specified parameters _p_, _q_, $\kappa$, and _&delta;_, but with _&epsilon;_ = _&gamma;_.  Let _&mu;_ be the result.
3. Return _f_(_&mu;_).

A simpler version of _Algorithm D_ takes the sample mean as the basis for the randomized estimate, that is, _n_ samples are taken from the stream and averaged.  As with _Algorithm D_, the following algorithm will return an estimate within _&epsilon;_ of _f_(**E**[**z**]) with probability 1 &minus; _&delta;_ or greater, and the estimate will not go beyond the bounds of the stream's numbers.  The algorithm, called **Algorithm E** in this document, follows:

1. Calculate _&gamma;_ as given in step 1 of _Algorithm D_.
2. (Calculate the sample size.)  Calculate the sample size _n_, depending on the distribution the stream takes and the function _f_.
3. (Calculate _f_ of the sample mean.) Get _n_ samples from the stream, sum them, then divide the sum by _n_, then call the result _&mu;_.  Return _f_(_&mu;_).

Then the following table shows how the necessary sample size _n_ can be determined.

| Stream's distribution | Property of _f_ | Sample size |
  ---- | ---- | ---- |
| Bounded; lies in the closed unit interval.[^14] | Continuous; maps the closed unit interval to itself. | _n_ = ceil(ln(2/_&delta;_)/(2 &times; _&gamma;_<sup>2</sup>)). |
| Bernoulli (that is, 1 or 0 with unknown probability). | Continuous; maps the closed unit interval to itself. | _n_ can be computed by a method given in Chen (2011)[^15], letting the _&epsilon;_ in that paper equal _&gamma;_.  See also Table 1 in that paper.  For example, _n_=101 if _&gamma;_=1/10 and _&delta;_=1/20. |
| Unbounded (can take on any real number) and has a known upper bound on the standard deviation _&sigma;_ (or the variance _&sigma;_<sup>2</sup>).[^16] | Bounded and continuous on every interval $[a, b]$ of the real line. | _n_ = ceil(_&sigma;_<sup>2</sup>/(_&delta;_ &times; _&gamma;_<sup>2</sup>)). |
| Unbounded and subgaussian[^17]; known upper bound on standard deviation _&sigma;_ (Wainwright 2019)[^18] | _f_(_x_) = _x_. | _n_ = $(2 \sigma^{2} \ln{\left(\frac{2}{\delta} \right)})/(\epsilon^{2})$. |

> **Notes:**
>
> 1. _Algorithm D_ and _Algorithm E_ won't work in general when _f_(_x_) has jump discontinuities (this can happen when _f_ is only piecewise continuous, or made up of independent continuous pieces that cover _f_'s whole domain), at least when _&epsilon;_ is equal to or less than the maximum jump among all the jump discontinuities (see also a [**related question**](https://stats.stackexchange.com/questions/522429)).
> 3. If the input stream outputs numbers in an interval $[a,b]$ (where _a_ and _b_ are known rational numbers), but with unknown mean, and if _f_ is a continuous function that maps the interval [_a_, _b_] to itself, then _Algorithm D_ and _Algorithm E_ can be used as follows:
>
>     - For each number in the stream, subtract _a_ from it, then divide it by (_b_ &minus; _a_).
>     - Instead of _&epsilon;_, take _&epsilon;_/(_b_ &minus; _a_).
>     - Run either _Algorithm E_ (calculating the sample size for the case "Bounded; lies in the closed unit interval") or _Algorithm D_. If the algorithm would return _f_(_&mu;_), instead return _g_(_&mu;_) where _g_(_&mu;_) = _f_(_a_ + (_&mu;_ &times; (_b_ &minus; _a_))).
>
> 4. _Algorithm E_ is not an unbiased estimator in general.  However, when _f_(_x_) = _x_, the sample mean used by the algorithm is an unbiased estimator of the mean as long as the sample size _n_ is unchanged.
>
> 5. In _Algorithm E_, for an estimate in terms of relative error, rather than absolute error, multiply _&gamma;_ by _M_ after step 1 is complete, where _M_ is the smallest absolute value of the mean that the stream's distribution is allowed to have (Wainwright 2019)[^18].
>
> 6. Finding the sample size needed to produce an estimate that is close to the ideal value with a user-specified error bound and a user-specified probability, as with _Algorithm E_, is also known as _offline learning_, _statistical learning_, or _provably approximately correct (PAC) learning_.
>
> **Examples:**
>
> 1. Take _f_(_x_) = sin(_&pi;_ &times; _x_ &times; 4)/2 + 1/2.  This is a Lipschitz-continuous function with Lipschitz constant 2 &times; _&pi;_, so for this _f_, _&psi;_(_&epsilon;_) = _&epsilon;_/(2 &times; _&pi;_).  Now, if a coin produces heads with an unknown probability in the interval \[_&mu;_, 1&minus;_&mu;_\], or 0 otherwise, we can run _Algorithm D_ or the bounded case of _Algorithm E_ with _q_ = 4, _p_ = 2, and $\kappa$ &ge; (1/min(_&mu;_, 1&minus;_&mu;_))<sup>1/4</sup> (see the section on _Algorithm C_).
> 2. Take _f_(_x_) = _x_.  This is a Lipschitz-continuous function with Lipschitz constant 1, so for this _f_, _&psi;_(_&epsilon;_) = _&epsilon;_/1.
> 3. The variance of a Poisson distribution with mean _&mu;_ is _&mu;_.  Thus, for example, to estimate the mean of a stream of Poisson variates with mean _&nu;_ or less but otherwise unknown, we can take _&sigma;_ = sqrt(_&nu;_) so that the sample size _n_ is ceil(_&sigma;_<sup>2</sup>/(_&delta;_ &times; _&epsilon;_<sup>2</sup>)), per the second case of _Algorithm E_.

<a id=Randomized_Integration></a>

## Randomized Integration

Monte Carlo integration is a randomized way to estimate the integral ("area under the graph") of a function.[^19]

This time, suppose there is an endless stream of _vectors_ (_d_-dimensional points), each generated at random and independently from each other, and as many vectors can be sampled from the stream as wanted.

Suppose the goal is to estimate an integral of a function _h_(**z**), where **z** is a vector from the stream, with the following properties:

- _h_(**z**) is a multidimensional function that takes a _d_-dimensional vector and returns a real number.  _h_(**z**) is usually a function that's easy to evaluate but whose integral is hard to calculate.
- **z** is a _d_-dimensional vector chosen at random in the sampling domain.

Then _Algorithm C_ will take the new stream and generate an estimate that comes within _&epsilon;_ of the ideal integral with probability 1 &minus; _&delta;_ or greater, as long as the following conditions are met:

- The _q_<sup>th</sup> absolute central moment for _h_(**z**) is finite.  That is, **E**\[abs(_h_(**z**)&minus;**E**\[_h_(**z**)\])<sup>_q_</sup>\] is finite.
- The _q_<sup>th</sup> absolute central moment's _q_<sup>th</sup> root divided by the _p_<sup>th</sup> absolute central moment's _p_<sup>th</sup> root is no more than $\kappa$, where $\kappa$ is 1 or greater.

> **Note:** Unfortunately, these conditions may be hard to verify in practice, especially when the distribution of _h_(**z**) is not known.  (In fact, **E**\[_h_(**z**)\], as seen above, is the unknown integral to be estimated.)

To use _Algorithm C_ for this purpose, each number in the stream of random variates is generated as follows (see also Kunsch et al.):

1. Set **z** to an _n_-dimensional vector (list of _n_ numbers) chosen uniformly at random in the sampling domain, independently of any other choice. (See note 2 later in this section for an alternative way to sample **z** at random.)
2. Calculate _h_(**z**), and set the next number in the stream to that value.

> **Example:** The following example (coded in Python for the SymPy computer algebra library) shows how to find parameter $\kappa$ for estimating the integral of min(_Z1_, _Z2_) where _Z1_ and _Z2_ are each uniformly chosen at random in the closed unit interval.  It assumes _p_ = 2 and _q_ = 4. (This is a trivial example because the integral can be calculated directly &mdash; 1/3 &mdash; but it shows how to proceed for more complicated cases.)
>
> ```
> # Distribution of Z1 and Z2
> u1=Uniform('U1',0,1)
> u2=Uniform('U2',0,1)
> # Function to estimate
> func = Min(u1,u2)
> emean=E(func)
> p = S(2) # Degree of p-moment
> q = S(4) # Degree of q-moment
> # Calculate value for kappa
> kappa = E(Abs(func-emean)**q)**(1/q) / E(Abs(func-emean)**p)**(1/p)
> pprint(Max(1,kappa))
> ```

Rather than _Algorithm C_, _Algorithm E_ can be used (taking _f_(_x_) = _x_) if the distribution of _h_(**z**), the newly generated stream, satisfies the properties given in the table for _Algorithm E_.

> **Notes:**
>
> 1. If _h_(**z**) is one-dimensional, maps the closed unit interval to itself, and is Lipschitz continuous with Lipschitz constant 1 or less, then the sample size for _Algorithm E_ can be _n_ = ceil(23.42938/_&epsilon;_<sup>2</sup>).  (_n_ is an upper bound calculated using Theorem 15.1 of Tropp (2021)[^20], one example of a _uniform law of large numbers_).  This sample size ensures an estimate of the integral with an expected absolute error of _&epsilon;_ or less.
>
> 2. As an alternative to the usual process of choosing a point uniformly in the _whole_ sampling domain, _stratified sampling_ (Kunsch and Rudolf 2018\)[^21], which divides the sampling domain in equally sized boxes and finds the mean of random points in those boxes, can be described as follows (assuming the sampling domain is the _d_-dimensional hypercube [0, 1]<sup>_d_</sup>):
>
>     1. For a sample size _n_, set _m_ to floor(_n_<sup>1/_d_</sup>), where _d_ is the number of dimensions in the sampling domain (number of components of each point).  Set _s_ to 0.
>     2. For each _i\[1]_ in \[0, _m_), do: For each _i\[2]_ in \[0, _m_), do: ..., For each _i\[d]_ in \[0, _m_), do:
>         1. For each dimension _j_ in \[1, _d_], set _p\[j]_ to a number in the half-open interval \[_i\[j]_/_m_, (_i\[j]_+1)/_m_) chosen uniformly at random.
>         2. Add _f_((_p\[1]_, _p\[2]_, ..., _p\[j]_)) to _s_.
>     3. Return _s_/_m_<sup>_d_</sup>.
>
>     The paper (Theorem 3.9) also implied a sample size _n_ for use in stratified sampling when _f_ is Hölder continuous with Hölder exponent _&beta;_ or less [^22] and is defined on the _d_-dimensional hypercube \[0, 1]<sup>_d_</sup>, namely $n=\text{ceil}((\ln(2/\delta)/2\epsilon^2)^{d/(2\beta+d)}$).

<a id=Finding_Coins_with_Maximum_Success_Probabilities></a>

## Finding Coins with Maximum Success Probabilities

Given _m_ coins each with unknown probability of heads, the following algorithm finds the _k_ coins with the greatest probability of showing heads, such that the algorithm correctly finds them with probability at least 1 &minus; _&delta;_.  It uses the following parameters:

- _k_ is the number of coins to return.
- _&delta;_ is the confidence level; the algorithm correctly finds the coins with the greatest probability of showing heads with probability at least 1 &minus; _&delta;_.
- _D_ is a _gap parameter_ or a lesser number, but must be greater than 0.  The _gap parameter_ is the difference between the _k_<sup>th</sup> most probable coin to show heads and the (_k_+1)<sup>th</sup> most probable coin to show heads.  Practically speaking, _D_ is the smallest possible difference between one probability of heads and another.
- _r_ is the number of rounds to run the algorithm and must be an integer 1 or greater.

In this section, ilog(_a_, _r_) means either _a_ if _r_ is 0, or max(ln(ilog(_a_, _r_&minus;1)), 1) otherwise.

Agarwal et al. (2017\)[^23] called this algorithm "aggressive elimination", and it can be described as follows.

1. Let _t_ be ceil((ilog(_m_, _r_) + ln(8 &times; _k_/_&delta;_)) &times;  2/(_D_ &times; _D_)).
2. For each integer _i_ in \[1, _m_\], flip the coin labeled _i_, _t_ many times, then set _P_\[_i_\] to a list of two items: first is the number of times coin _i_ showed heads, and second is the label _i_.
3. Sort the _P_\[_i_\] in decreasing order by their values.
4. If _r_ is 1, return the labels to the first _k_ items in the list _P_, and the algorithm is done.
5. Set _&mu;_ to ceil(_k_ + _m_/ilog(_m_, _r_&minus; 1)).
6. Let _C_ be the coins whose labels are given in the first _&mu;_ items in the list (these are the _&mu;_ many coins found to be the "most unfair" by this algorithm).
6. If _&mu;_ &le; 2 &times; _k_, do a recursive run of this algorithm, using only the coins in _C_ and with _&delta;_ = _&delta;_/2 and _r_ = 1.
7. If _&mu;_ > 2 &times; _k_, do a recursive run of this algorithm, using only the coins in _C_ and with _&delta;_ = _&delta;_/2 and _r_ = _r_ &minus; 1.

<a id=Requests_and_Open_Questions></a>

## Requests and Open Questions

For open questions, see "[**Questions on Estimation Algorithms**](https://peteroupc.github.io/requestsother.html#Questions_on_Estimation_Algorithms)".

<a id=Notes></a>

## Notes

[^1]: Vihola, M., 2018, "Unbiased estimators and multilevel Monte Carlo", Operations Research, 66(2), pp.448-462. [**https://doi.org/10.1287/opre.2017.1670**](https://doi.org/10.1287/opre.2017.1670)

[^2]: Huber, M., 2017, "A Bernoulli mean estimate with known relative error distribution", Random Structures & Algorithms, 50(2), pp.173-182. (preprint in arXiv:1309.5413v2  [math.ST], 2015). [**https://doi.org/10.1002/rsa.20654**](https://doi.org/10.1002/rsa.20654)

[^3]: Feng, J., Huber, M., Ruan, Y. (2018). Monte Carlo with User-Specified Relative Error. In: Owen, A., Glynn, P. (eds) Monte Carlo and Quasi-Monte Carlo Methods. MCQMC 2016. Springer Proceedings in Mathematics & Statistics, vol 241. Springer, Cham. [**https://doi.org/10.1007/978-3-319-91436-7_12**](https://doi.org/10.1007/978-3-319-91436-7_12)

[^4]: Huber, M., "[**Tight relative estimation in the mean of Bernoulli random variables**](https://arxiv.org/abs/2210.12861)", arXiv:2210.12861 [cs.LG], 2022.

[^5]: Huber, Mark, and Bo Jones. "Faster estimates of the mean of bounded random variables." _Mathematics and Computers in Simulation 161_ (2019): 93-101. [**https://doi.org/10.1016/j.matcom.2019.01.011**](https://doi.org/10.1016/j.matcom.2019.01.011)

[^6]: Huber, Mark, "[**An optimal(_&epsilon;_, _&delta;_)-approximation scheme for the mean of random variables with bounded relative variance**](https://arxiv.org/abs/1706.01478)", arXiv:1706.01478, 2017.

[^7]: Kunsch, Robert J., Erich Novak, and Daniel Rudolf. "Solvable integration problems and optimal sample size selection." Journal of Complexity 53 (2019): 40-67. [**https://doi.org/10.1016/j.jco.2018.10.007**](https://doi.org/10.1016/j.jco.2018.10.007)

[^8]: Hickernell, F.J., Jiang, L., Liu, Y., Owen, A.B. (2013). Guaranteed Conservative Fixed Width Confidence Intervals via Monte Carlo Sampling. In: Dick, J., Kuo, F., Peters, G., Sloan, I. (eds) Monte Carlo and Quasi-Monte Carlo Methods 2012. Springer Proceedings in Mathematics & Statistics, vol 65. Springer, Berlin, Heidelberg. [**https://doi.org/10.1007/978-3-642-41095-6_5**](https://doi.org/10.1007/978-3-642-41095-6_5) . Also in arXiv:1208.4318v3 [math.ST], 2012/2013.

[^9]: As used here, kurtosis is the 4th absolute central moment divided by the square of the 2nd absolute central moment

[^10]: "_k_ is even" means that _k_ is divisible by 2.  This is true if _k_ &minus; 2 &times; floor(_k_/2) equals 0, or if the least significant bit of abs(_x_) is 0.

[^11]: Lee, J.C. and Valiant, P., 2022. [**Optimal Sub-Gaussian Mean Estimation in Very High Dimensions**](https://drops.dagstuhl.de/opus/volltexte/2022/15694/). In 13th Innovations in Theoretical Computer Science Conference (ITCS 2022). Schloss Dagstuhl-Leibniz-Zentrum für Informatik.

[^12]: Dutta, S., Goswami, A. Mode estimation for discrete distributions. Math. Meth. Stat. 19, 374–384 (2010). [**https://doi.org/10.3103/S1066530710040046**](https://doi.org/10.3103/S1066530710040046)

[^13]: A _Lipschitz continuous_ function with Lipschitz constant _M_ is a continuous function _f_ such that _f_(_x_) and _f_(_y_) are no more than _M_ &times; _&delta;_ apart whenever _x_ and _y_ are in the function's domain and no more than _&delta;_ apart.<br>Roughly speaking, the function's "steepness" is no greater than that of _M_ &times; _x_.

[^14]: This was given as an [**answer to a Stack Exchange question**](https://stats.stackexchange.com/questions/522429); see also Jiang and Hickernell, "[**Guaranteed Monte Carlo Methods for Bernoulli Random Variables**](https://arxiv.org/abs/1411.1151)", 2014.  As the answer notes, this sample size is based on Hoeffding's inequality (Hoeffding, W., "Probability inequalities for sums of bounded random variables", Journal of the American Statistical Association 58 (1963). [**https://doi.org/10.1080/01621459.1963.10500830**](https://doi.org/10.1080/01621459.1963.10500830)).

[^15]: Chen, Xinjia. "Exact computation of minimum sample size for estimation of binomial parameters." _Journal of Statistical Planning and Inference_ 141, no. 8 (2011): 2622-2632.  Also in arXiv:0707.2113, 2007. [**https://doi.org/10.1016/j.jspi.2011.02.015**](https://doi.org/10.1016/j.jspi.2011.02.015)

[^16]: Follows from Chebyshev's inequality.  The case of _f_(_x_)=_x_ was mentioned as Equation 14 in Hickernell et al. (2012/2013\).

[^17]: Roughly speaking, a distribution is _subgaussian_ if the probability of taking on high values decays at least as fast as the normal distribution.  In addition, every distribution taking on only values in an interval \[_a_, _b_\] is subgaussian.  See section 2.5 of R. Vershynin, _High-Dimensional Probability_, 2020.

[^18]: Wainwright, M.J., _High-dimensional statistics: A nonasymptotic viewpoint_, 2019.

[^19]: Deterministic (nonrandom) algorithms for integration or for finding the minimum or maximum value of a function are outside the scope of this article.  But there are recent exciting developments in this field &mdash; see the following works and works that cite them:<br>Y. Zhang, "Guaranteed, adaptive, automatic algorithms for univariate integration: methods, costs and implementations", dissertation, Illinois Institute of Technology, 2018.<br>N. Clancy, Y. Ding, et al., The cost of deterministic, adaptive, automatic algorithms: cones, not balls. Journal of Complexity, 30(1):21–45, 2014. [**https://doi.org/10.1016/j.jco.2013.09.002<br>Mishchenko,**](https://doi.org/10.1016/j.jco.2013.09.002<br>Mishchenko,) Konstantin. "[**Regularized Newton Method with Global $ O (1/k^2) $ Convergence**](https://arxiv.org/abs/2112.02089)", arXiv:2112.02089 (2021).<br>Doikov, Nikita, K. Mishchenko, and Y. Nesterov. "[**Super-universal regularized Newton method**](https://arxiv.org/abs/2208.05888)", arXiv:2208.05888 (2022).

[^20]: [**J.A. Tropp, "ACM 217: Probability in High Dimensions"**](https://scholar.google.com/scholar?q=J.A.+Tropp,+ACM+217+Probability+in+High+Dimensions), Caltech CMS Lecture Notes 2021-01, Pasadena, March 2021. Corrected March 2023.

[^21]: Kunsch, R.J., Rudolf, D., "[**Optimal confidence for Monte Carlo integration of smooth functions**](https://arxiv.org/abs/1809.09890)", arXiv:1809.09890, 2018.

[^22]: A [**_Hölder continuous_**](https://en.wikipedia.org/wiki/Hölder_condition) function  (with _M_ being the _Hölder constant_ and _&alpha;_ being the _Hölder exponent_) is a continuous function _f_ such that _f_(_x_) and _f_(_y_) are no more than _M_ &times; _&delta;_<sup>_&alpha;_</sup> apart whenever _x_ and _y_ are in the function's domain and no more than _&delta;_ apart.<br>Here, _&alpha;_ satisfies 0 &lt; _&alpha;_ &le; 1.<br>Roughly speaking, the function's "steepness" is no greater than that of _M_ &times; _x_<sup>_&alpha;_</sup>.

[^23]: Agarwal, A., Agarwal, S., Assadi, S. &amp; Khanna, S.. (2017). Learning with Limited Rounds of Adaptivity: Coin Tossing, Multi-Armed Bandits, and Ranking from Pairwise Comparisons. _Proceedings of the 2017 Conference on Learning Theory_, in _Proceedings of Machine Learning Research_ 65:39-75 Available from [**https://proceedings.mlr.press/v65/agarwal17c.html.**](https://proceedings.mlr.press/v65/agarwal17c.html.)

<a id=License></a>

## License

Any copyright to this page is released to the Public Domain.  In case this is not possible, this page is also licensed under [**Creative Commons Zero**](https://creativecommons.org/publicdomain/zero/1.0/).
