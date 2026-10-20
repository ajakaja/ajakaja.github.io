---
layout: article
title: "TCAT notes - Appendix B"
footnotes: true
math: true
aside: true
tags: math
---

Now for Appendix B. Appendix A is [here]({% link _notes/tcat.md %})

-------

No comments on the opening paragraphs (through B.1.1) except that they didn't mean much to me. Maybe they'll make more sense in hindsight when I understand what we're actually doing.

## B.2

The point being made in this section about $$f(\b{x} + \boldsymbol{\xi})$$ is hard to follow so I will state it more plainly. But first: I refuse to use the letter $$\xi$$. I will be writing $$\b{y}$$ instead.

We parameterize our integration volumes in terms of their centroid $$\b{x}$$ and then a second spatial variable $$\b{y}$$ that we'll integrate over the volume:

$$f(\b{r}, t) = f(\b{x} + \b{y}, t)$$

The point of doing this is so that we can write an averaged quantity for, say, a radius-$$R$$ sphere centered at $$\b{x}$$ as

$$F(\b{x}) = \int_{S_2(R)} f(\b{x} + \b{y}) d^3 \b{y}$$

So $$\b{y}$$ ranges over $$x^2 + y^2 + z^2 \leq R^2$$ while $$\b{x}$$ stays fixed. Or we could use a cube, or whatever else. Later we will take $$\b{x}$$-derivatives of this $$F(\b{x})$$, which will look like summing the contributions from the change in the boundary of the integration region. (As I'm writing this I don't understand _why_ we will want to do this, but that's okay, it still makes sense at a calculus level.)

The full derivative of a function of two spatial variables like this is a bit confusing at first:

$$df = \p_{\x} f \cdot d \x + \p_y f \cdot d \y = \p_{\r} f \cdot (d \x + d \y)$$

Which is to say, these are all the same thing:

$$\del_{\x} f= \del_{\y} f = \del_{\r} f = \del f = (f_x, f_y, f_z)$$

since they are all derivatives in its one spatial coordinate. It's the differentials with each variable that look different, not the derivatives. Maybe it is easier to make sense of this if we write

$$f(\x + \y) = f(\b{g}(\x, \y))$$

for $$\b{g}(x,y) = \x + \y$$. Then

$$df = (\del_{\x} f) d \b{g} = (f_x, f_y, f_z) \cdot d\b{g}$$

The point is: the components of the gradient $$(f_x, f_y, f_z)$$ are a property of $$f$$ alone, not whatever you compose it with.

The same observation holds if $$f = \b{f}(\x + \y)$$ is a vector-valued function or if we are computing a divergence $$\del \cdot \b{f} = \p_{\x} \cdot f$$. This is where their (B.1) comes from:

$$
\begin{aligned}
\del \cdot \b{f} &= \p_x f_x + \p_y f_y + \p_z f_z \\
&= \p_{\b{r}} \cdot \b{f}(\b{r}) \\ 
&= \p_{\b{x}} \cdot \b{f}(\x + \y) \mid_{\y} \\
&= \p_{\b{y}} \cdot \b{f}(\x + \y) \mid_{\x}
\end{aligned}
$$

These are basically trivial: the actual $$\del \cdot \b{f} = \p_x f_x + \p_y f_y + \p_z f_z$$ component has nothing to do with the $$\x$$ or $$\y$$ coordinates at all.

Here then is the computation in (B.2-B.3), written in an easier-to-follow way:

$$
\begin{aligned}
\oint_{\p \Omega} \b{f}(\x + \y) \cdot \b{n} \d^2 \b{y} &= \int_{\Omega} \del_\b{y} \cdot \b{f}(\x + \y)  \d^3 \b{y} \\
&= \int_{\Omega} \del_{\b{x}} \cdot \b{f}(\x + \y) d^3 \b{y} \\ 
&= \del_{\x} \cdot \int_{\Omega} \b{f}(\x + \y) d^3 \b{y}
\end{aligned}
$$

In particular it helps a lot to write the differential out in terms of the variable it is in for clarity... Nor is the $$\mid_{\y}$$ necessary; it is clear that you are not taking a derivative with respect to that variable because you've already written that.

-------

<aside class="toggleable" id="divergence" placeholder="<b>Aside</b>: Divergence <em></em>">

I want to figure out intuitively why (B.2-B.3) are true.

The divergence $$\del \cdot \b{f}$$ sums up the flux of the vector field $$\b{f}$$ over the surface of a little box:

> picture of little box

When you sum over many little boxes at once, all the interior lines' fluxes cancel, leaving only the boundary contributions:

> pic of many boxes

Which is why the divergence theorem holds. IMO the best mental model of a divergence is that it is really fundamentally given by $$\p_x f_x + \p_y f_y + \p_z f_z$$ at all, but rather, it is, given by the flux integral even when it's infinitesimal

$$f \cdot \sigma = \oint_{\sigma} \b{f} \cdot \b{n} \d A$$

When $$\sigma = \p \Omega$$, this is an integral over the boundary of the macroscopic region $$\Omega$$. When $$\sigma =  d\Omega$$, a specifically _infinitesimal_ chunk of $$\Omega$$, then this is the (differential form) of the divergence, evaluated at that point:

$$\b{f} \cdot \p (d \Omega) = (\del \cdot \b{f}) V(d \Omega) = (\del \cdot \b{f}) dV$$

where $$dV$$ is the volume of $$d \Omega$$ and $$\b{f} \cdot \p (d \Omega)$$ is a shorthand for $$\oint_{\p d \Omega} \b{f} \cdot \b{n} (d A)$$.

In fact divergence can be defined as the limit of this form as the volume goes to zero:

$$\del \cdot \b{f} = \lim_{V(\omega) \ra 0} \frac{1}{\| V(\omega) \|} \oint_{\p \omega} \b{f} \cdot \b{n} \d A$$

where you can take $$\omega$$ to be any shape you want; a sphere or a cube is common. Specifically in the case of an $$(\e \times \e \times \e)$$ cube, the flux integral ends up evaluating 6 terms which give the form we are used to:

$$
\begin{aligned}
\lim_{V(\omega) \ra 0} \frac{1}{\| V(\omega) \|} \oint_{\p \omega} \b{f} \cdot \b{n} \d A &= \frac{1}{\e^3} \oint_{(0, \e)^3} \b{f} \cdot \b{n} \d A \\ 
&= \lim_{\e \ra 0} \frac{1}{\e^3} [f_x(x + \e, y, z)\e^2 - f_x(x,y,z)\e^2 + f_y(x, y+\e, z) \e^2\\
&\;\;\;\;\;\;\;\;\;- f_y(x,y,z)\e^2 + f_z(x, y, z+\e)\e^2 - f(x,y,z) \e^2] \\
&= \frac{1}{\e^3}[\p_x f_x \e^3 + \p_y f_y \e^3 + \p_z f_z \e^3] \\
&= \p_x f_x + \p_y f_y + \p_z f_z
\end{aligned}
$$

(To see those exact terms, consider evaluating $$\b{f} \cdot \b{n}$$ on each face of the box.) And likewise if you perform the integral over any other shape that tesselates your space, for example little spherical shells.

Anyway, infinitesimal divergence $$\del \cdot \b{f}$$ and the macroscopic divergence $$\int \del \cdot \b{f} \d V = \oint \b{f} \cdot \b{n} \d A$$ are really the same operation, taking place on infinitesimal vs macroscopic volumes.

Then you can perform a *second* level of this: You can partition your big space into medium spaces which are partitioned into small spaces. The sum of the divergence of the little spaces is the divergences of the medium ones, and the sum of the medium ones gives the divergence of the large one.

> pic of nested boxes.

Such that (this is maybe hard to follow but I think it's insightful eventually...)

$$
\begin{aligned}
\b{f} \cdot \p \Omega = \sum_{\Omega} \b{f} \cdot \p(d \Omega) = \sum_{\Omega} \sum_{d \Omega} \b{f} \cdot \p(d d \Omega) \\
\end{aligned}
$$

which can also be written

$$(\del \b{f}) \cdot \Omega = (\del \cdot \b{f}) \cdot (\sum_{\Omega} d \Omega) = (\del \cdot \b{f}) \cdot (\sum_{\Omega} \sum_{d \Omega} dd\Omega)$$

where the dot product with a volume means to integrate over the volume. This is just expressing the basic fact that a region $$\Omega$$ is equal to the sum of it a partition of the region $$\sum d \Omega$$ and that you can repeat this partitioning as many times as you want, $$d \Omega = \sum d d \Omega$$, etc.

The point is: divergence means a flux integral, always. It happens to have a differential form for infinitesimal volumes but it's the same thing and we are always free to interpret it as a flux integral for intuition's sake.[^lie] And I guess it is helpful to think of these two notations as meaning the same thing:

$$\b{f} \cdot \p \Omega = (\del \cdot \b{f}) \cdot \Omega$$

where the notation is a bit messed up because dot products are not very intelligible for this...

[^lie]: Aside, the "differential" form version of divergence is a bit obscure (or rather, it involves [more advanced](https://en.wikipedia.org/wiki/Lie_derivative) differential geometry that I don't understand it very well)---roughly speaking it is $$(\del \cdot \b{f}) d^3 \b{x} = d (\b{f} \cdot d^3 \b{x}) = d (\star \b{f})$$, although technically you do have to map $$\b{f}$$ to its dual $$\b{f}^*$$ first...

The LHS sums explicitly $$\b{f}$$ over the boundary of $$\Omega$$. The RHS creates $$\del \cdot \b{f}$$ which implicitly sums over the boundary of any volume it acts on, and then sums it over the entire volume of $$\Omega$$; interior contributions cancel leaving only the boundary. (feels like there should be an even better way to write this but I'm not seeing it..)

(Aside: one of way combining these is to view the exterior derivative $$d$$ on $$\b{f}$$ as being the adjoint of the boundary operator: $$\< \b{f}, \p \Omega \> = \< d \b{f}, \Omega\>$$, so $$d = \p^*$$. However this is all messy when not using differential forms; that notation really requires that $$\b{f}$$ be a two-form.)


</aside>


-------

So what is the intuitive meaning of (B.2-B.3)?

$$
\begin{aligned}
\oint_{\p \Omega} \b{f}(\x + \y) \cdot \b{n} \d^2 \b{y} &= \int_{\Omega} \del_\b{y} \cdot \b{f}(\x + \y)  \d^3 \b{y} \\
&= \int_{\Omega} \del_{\b{x}} \cdot \b{f}(\x + \y) d^3 \b{y} \\ 
&= \del_{\x} \cdot \int_{\Omega} \b{f}(\x + \y) d^3 \b{y}
\end{aligned}
$$

Briefer version is something like this, I guess?

$$
\begin{aligned}
\b{f} \cdot \p \Omega &= (\del \cdot \b{f}) \cdot \Omega \\ 
&= \del \cdot (\b{f} \cdot \Omega)
\end{aligned}
$$

But I don't quite see the intution. For that matter I don't really understand $$\b{f} \cdot \Omega = \int_{\Omega} \b{f} d V$$ at all, since it is the sum of a vector field over a volume...[^value]

[^value]: note for myself: i think we can view this as the 'value' of the function on this volume, almost treating the volume as a 'point'. Later on it can be turned into a single value by e.g. averaging, or sampling, or whatever else. This is related to the viewpoint that evaluation is the same as projection (and points are the same as subspaces).

Interestingly this also works if you just regard it as a gradient instead of a divergence:

$$\int \del_{\b{x}} \b{f}(\b{x} + \b{y}) \d V = \del_{\b{x}} \int \b{f}(\b{x} + \b{y}) \d V$$

But it's still hard to think about. What is the gradient of an integrated vector field..?

In fact, I keep learning things about multivariable calculus I didn't know. In this case, that the integral of a gradient over a volume is equal to the same function evaluated on the boundary:

$$\int_{\Omega} (\del f) \d V = \int_{\p \Omega} f \d \vec{A}$$

That's ust for a scalar but I still didn't realize it intuitively. It follows that's true for a vector field just by doing it on coordinates.

It is not too surprising that this is the case; I guess it is a 3d version of the usual integration of gradients $$\int_{\Omega} \del f \cdot d\ell = \int_{\p \Omega} f = f \mid_{\p \Omega}$$. But I didn't know it was true! Apparently I am not the only on either. [Here](https://math.stackexchange.com/questions/1958252/gauss-divergence-theorem-for-volume-integral-of-a-gradient-field) is a SE question which provides a derivation via the divergence theorem:

$$
\begin{aligned}
\int_{\Omega} (\del f) \d V &= \int_{\Omega} (\p_i f \b{x}_i) \d V \\
&= \sum_i \b{x}_i \int_{\Omega} (\p_i f) \d V \\ 
&= \sum_i \b{x}_i \int_{\Omega} \del \cdot (f \b{x}_i) \d V \\
&= \sum_i \b{x}_i \int_{\p \Omega} (f \b{x}_i) \cdot \b{n} \d A \\
&= \int_{\p \Omega} f (\sum_i \b{x}_i \b{x}_i \cdot \b{n}) \d A \\
&= \int_{\p \Omega} f \b{n} \d A \\
&= \int_{\p \Omega} f \d \vec{A}
\end{aligned}
$$

WHich is ... awkward. It splits the integrand apart into coordinates only to combine them again. Someone else gives a version with distributions:

$$
\begin{aligned}
\int_{\Omega} (\del f) \d V &= \int 1_{\Omega} \del f \d V \\
&= - \int \del_f 1_{\Omega} f \d V \\
&= \int_{\p \Omega} f \d \vec{A}
\end{aligned}
$$

which is definitely slicker.

------

One way to think about it is that instead of the derivative acting on $$\b{f}$$, it's actually acting on the integration region:

$$d\int_{\Omega} \b{f} \d V = \int_{\Omega + d \Omega} - \int_{\Omega} \b{f} \d V = \int_{d \Omega} \b{f} d V$$

That is, the same as the variations in appendix A. But then since the derivative is with respect to translations of $$\b{x}$$, the only possible variations are translating $$\Omega$$:

$$\Omega + d \Omega = \Omega + T_{d \b{x}} \Omega$$

I guess we can write this as

$$\Omega + \p_{\b{x}} \Omega \cdot d \b{x}$$

But the partial derivative of a 'surface' is a bit weird. As usual it is easier to follow in distribution language---we can write $$1_{\Omega}(\b{y} - \b{x})$$ to represent the shape $$\Omega$$ relative to the basepoint $$\b{x}$$ (where the indicator function may be some complicated function of $$\b{y} - \b{x}$$, for instance a sphere is $$1_{(R - \| \b{r} \|)}(\| \b{r} \|)$$ and that is probably the simplest example)

 Then

$$\int_\Omega \b{f}(\b{x} + \b{y}) \d^3 \b{y} = \int 1_{\Omega}(\b{y} - \b{x}) \b{f}(\b{y}) \d^3 \b{y}$$