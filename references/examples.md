# Worked editing examples

All examples below were constructed for this skill. They are not quotations from the exemplar papers and do not describe new results by their author. Use the decisions they demonstrate, not their wording as a reusable template.

## 1. Rebuild a generic introduction around supplied facts

**Task:** Substantively revise an introduction for specialists. Supplied facts: earlier estimates apply to bounded-degree graphs; the current graph family can have unbounded degrees; the manuscript proves uniform exit-time scaling by combining local mass and resistance estimates. No diffusion-limit theorem is supplied.

**Draft**

> Fractal graphs are an exciting and rapidly evolving area with far-reaching implications. Our powerful framework offers a comprehensive solution to the challenges of diffusion. We study exit times. Previous estimates assume bounded degree, which our graphs need not have. We combine local mass estimates with local resistance estimates to obtain uniform exit-time scaling.

**Revision**

> Existing exit-time estimates assume bounded vertex degree. The graphs considered here need not satisfy this assumption, so those estimates do not apply directly. We obtain uniform exit-time scaling by combining local mass estimates with local resistance estimates.

**Decision:** Put the actual obstacle before the method. Remove the unsupported claim to solve diffusion. Do not invent a more detailed mechanism or assert a diffusion theorem.

## 2. Keep the argument visible without abbreviating its ingredients

**Task:** Improve the exposition. Assume positive sequences satisfy

\[
c_1\lambda^n\leq a_n\leq C_1\lambda^n,
\qquad
c_2\mu^n\leq b_n\leq C_2\mu^n,
\]

where all four constants are positive and independent of \(n\), \(\lambda>0\), and \(\mu>1\).

**Draft**

> We employ a sophisticated asymptotic analysis. The logarithmic ratio converges to \(\log\lambda/\log\mu\). This follows from the bounds.

**Revision**

> Taking logarithms in the two bounds gives
> \[
> \log a_n=n\log\lambda+O(1),
> \qquad
> \log b_n=n\log\mu+O(1),
> \]
> where both error terms are bounded independently of \(n\). Since \(\mu>1\), division and passage to the limit yield
> \[
> \lim_{n\to\infty}\frac{\log a_n}{\log b_n}
> =\frac{\log\lambda}{\log\mu}.
> \]

**Decision:** Show the actual reason for the limit, including the denominator condition. No extra aliases are needed. This argument also accommodates \(\lambda\leq1\); avoid a quotient-bound argument that silently assumes positive numerators.

## 3. Preserve pointwise qualifications

**Draft**

> For \(\mu\)-almost every \(x\), there exist \(C(x)>0\) and \(t_0(x)>0\) such that \(p_t(x,x)\leq C(x)t^{-\alpha}\) for \(0<t<t_0(x)\). This proves the same uniform estimate everywhere.

**Revision**

> For \(\mu\)-almost every \(x\), there exist \(C(x)>0\) and \(t_0(x)>0\) such that
> \[
> p_t(x,x)\leq C(x)t^{-\alpha},\qquad 0<t<t_0(x).
> \]
> The estimate is pointwise, with constants and a time threshold that may depend on \(x\).

**Separate note:** The last sentence was corrected: the stated bound neither covers every point nor provides constants uniform in \(x\).

## 4. Do not polish away a proof gap

**Draft**

> Since \(2\leq u_n/v_n\leq3\) for every \(n\), the ratio converges. This immediately completes the proof.

**Revision**

> The bounds \(2\leq u_n/v_n\leq3\) show that the ratio is bounded, but they do not establish convergence.

**Separate note:** A further argument is needed. The sequence \(u_n/v_n=5/2+(-1)^n/2\) satisfies these bounds and does not converge. The claimed proof is therefore incomplete from the information given.

## 5. Respect a light-edit request

**Task:** Grammar only; preserve the order and voice.

**Draft**

> We first give the example, since the definition is easier to understand after it. The two path has different lengths. This is the reason that we keep both colours.

**Revision**

> We first give the example, since the definition is easier to understand after it. The two paths have different lengths. This is why we keep both colours.

**Decision:** Do not apply the default structural revision when the author requested grammar only.

## 6. Allow already good prose to remain

**Task:** Improve this proof if needed. The inequalities \(f_n\leq g_n\leq h_n\), the limits \(f_n\to L\) and \(h_n\to L\), and the squeeze theorem are available.

**Draft and revision**

> Since \(f_n\leq g_n\leq h_n\) and both outer sequences converge to \(L\), the squeeze theorem gives \(g_n\to L\).

**Decision:** No added roadmap, lemma, notation or paragraph is needed.

## 7. Give a proof a visible route without separating its reasons

**Task:** Substantively revise this main proof. Let \(K\) be a nonempty compact metric space and \(f:K\to\mathbb R\) continuous. The supplied proof chooses continuity radii \(r_x\), extracts a finite cover by \(B(x,r_x/2)\), and takes the minimum of the halved radii.

**Revision**

> We first control the variation near each point, then use compactness to reduce these local controls to finitely many. Their radii provide one positive scale that works throughout \(K\).
>
> Fix \(\varepsilon>0\). For each \(x\in K\), choose \(r_x>0\) such that \(|f(y)-f(x)|<\varepsilon/2\) whenever \(y\in K\) and \(d(x,y)<r_x\).
>
> The balls \(B(x,r_x/2)\) cover \(K\). Choose a finite subcover with centres \(x_1,\ldots,x_m\), and set \(\delta:=\min_{1\le i\le m}r_{x_i}/2>0\).
>
> If \(u,v\in K\) and \(d(u,v)<\delta\), choose \(i\) with \(d(u,x_i)<r_{x_i}/2\). Then \(d(v,x_i)\le d(v,u)+d(u,x_i)<r_{x_i}\). Both values are within \(\varepsilon/2\) of \(f(x_i)\), so \(|f(u)-f(v)|<\varepsilon\). Thus \(f\) is uniformly continuous.

**Decision:** The two-sentence overview identifies the mechanism. Three paragraphs perform local control, finite extraction and uniform control, keeping each reason beside its use. The argument needs neither bold Step headings nor a separate detail layer. Preserve an already clear immediate proof as in Example 6.

## 8. Separate inferences while preserving parameter dependence

**Task:** Reduce the density of an English paragraph. The real quantities satisfy \(|a_n(p)-a(p)|\le C_p/n\) for every \(p\in(0,1)\) and \(n\ge1\), where \(C_p>0\) is finite and independent of \(n\); \(g:\mathbb R\to\mathbb R\) is continuous.

**Draft**

> For every \(p\), the bound with \(C_p\) gives convergence and continuity gives convergence after applying \(g\), which supplies the pointwise limit used next.

**Revision**

> Let \(g:\mathbb R\to\mathbb R\) be continuous, and fix \(p\in(0,1)\). The bound \(|a_n(p)-a(p)|\le C_p/n\) holds for all \(n\ge1\), with \(C_p>0\) finite and independent of \(n\). Hence \(\displaystyle\lim_{n\to\infty}a_n(p)=a(p)\). By continuity of \(g\), \(\displaystyle\lim_{n\to\infty}g(a_n(p))=g(a(p))\). We use this pointwise limit in the next argument.

**Decision:** Separate the estimate, its limit and the continuity argument. Keep the fixed parameter and dependency visible; do not turn this into uniform convergence or a mandatory sentence-count template.

## 9. Keep notation findable without adding aliases

**Task:** Maintain the list for a complete technical manuscript. Its core objects are the level-\(n\) finite graph \(G_n\), defined in Section 2 for integers \(n\ge0\), and a probability measure \(\mu_p\) on \(\Omega\), defined in Section 3 for \(p\in(0,1)\). Section 4 uses a constant \(C_p\) that may depend on \(p\) but not \(n\). A summation index \(j\) occurs only locally; an old alias \(h:=1-p\) has been removed.

**Revision**

| Symbol | Meaning | Domain or dependency | Location |
|---|---|---|---|
| \(G_n\) | Level-\(n\) finite graph | Integers \(n\ge0\) | Section 2 |
| \(\mu_p\) | Probability measure on \(\Omega\) | \(p\in(0,1)\) | Section 3 |
| \(p\) | Parameter indexing the measures and bounds | \(p\in(0,1)\) | Section 3 (domain); Section 4 (use) |
| \(C_p\) | Constant in the estimate | May depend on \(p\), not \(n\) | Section 4 (estimate) |

**Decision:** Use the supplied locations and preserve dependencies. Remove the obsolete alias and omit the local index. The original definitions remain in the body. An excerpt or faithful translation does not trigger this whole-manuscript addition.
