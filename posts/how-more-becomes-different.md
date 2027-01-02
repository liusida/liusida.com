## The question behind *More Is Different*

In his 1972 paper *More Is Different*, Philip W. Anderson [1] argued that as we move from a few particles to a large collection, we encounter new properties and principles of organization. His insight provides a starting point for understanding emergence. But it also invites a mathematical question: **what allows more to become different, rather than simply becoming more?**

To understand *more*, we first have to ask what counts as one component. To understand *different*, we have to ask how to distinguish a new capability from an improvement in an existing one.

## An insight from neural networks

Consider a neural network with a hundred layers, each performing a linear transformation. How many layers would we need to reproduce its input-output behavior? One would suffice [2].

$$
L_N\circ\cdots\circ L_1=L_{\mathrm{eff}}.
$$

The reason is that linear transformations are closed under composition. However many layers we add, the result is still a linear transformation.

Now introduce a nonlinear activation function $\sigma$ between layers.

$$
F=L_N\circ\sigma\circ L_{N-1}\circ\cdots\circ\sigma\circ L_1.
$$

The resulting transformation can now be nonlinear. But we supplied the nonlinearity ourselves. What can the network build through composition beyond the operations we gave it?

And is nonlinearity special, or is it one example of a more general principle?

## From nonlinearity to operational expansion

Let $\mathcal A$ be a set of operations on a common state space, closed under composition.

$$
f,g\in\mathcal A\implies f\circ g\in\mathcal A.
$$

Introduce one operation $\sigma\notin\mathcal A$. The expanded set of possible operations is

$$
\mathcal B=\langle\mathcal A\cup\{\sigma\}\rangle,
$$

where the curly braces $\{\sigma\}$ denote the set containing only $\sigma$, and the angle brackets $\langle\cdot\rangle$ denote closure under finite composition.

We already know that $\mathcal B$ is larger than $\mathcal A$, since it contains $\sigma$. What interests us is what remains after we remove everything we supplied.

$$
\mathcal E=\mathcal B-(\mathcal A\cup\{\sigma\}).
$$

Consider two reflections on the number line. Let $\mathcal A$ contain only the identity and the reflection $r(x)=-x$ about zero. Reflecting twice returns every point to its starting position. Add a second reflection $\sigma(x)=1-x$ about the midpoint between zero and one. It, too, undoes itself when applied twice.

Now apply the two reflections in succession.

$$
(\sigma\circ r)(x)=x+1,\qquad (r\circ\sigma)(x)=x-1.
$$

Each reflection reverses the orientation of the line and leaves one point fixed. Together they can move every point the same distance in the same direction, leaving no point fixed. We supplied a reflection and obtained a translation.

Starting at zero, we can reach every integer by taking these unit steps to the right or left. More generally, $\mathcal E$ contains every translation $x\mapsto x+n$ for nonzero integers $n$. The case $n=0$ is the identity, which we already had.

## The operational expansion conjecture

We can now return to the question of what counts as one component. Suppose we choose an operational class $\mathcal A$ and specify which inputs and outputs we observe. If a collection can be replaced by a single operation in $\mathcal A$ without changing its response to any input, we can treat it as one component at that level of description.

This is why a hundred linear layers can count as one linear component. It also explains why the choice of class matters. A pair of distinct reflections cannot be replaced by one reflection, but it can be replaced by one translation. At a level where translations are elementary, the pair counts as one.

We propose the following conjecture about one route to emergence.

> **When an extension of the available operations makes a new kind of behavior possible, increasing the number of suitably arranged components can bring that behavior within reach.**

The conjecture has two ingredients.

- **Operational extension** expands what is possible in principle.
- **Multiplicity** allows us to combine multiple instances of the available operations, whether across space or through repeated use over time.

For now, we set aside the question of organization and assume that the components are arranged in a way that allows the relevant operations to be composed.

## Implications

### Emergence and reductionism

In the reflection example, we introduced a second reflection to illustrate how a single additional operation can expand the set of possible operations. Imagine now that both reflections have been available from the beginning. A system allowed a single step can only reflect. Give it a second step and it can translate. The fundamental rules have stayed fixed.

This suggests one way to reconcile emergence with reductionism. We can derive the translation entirely from the behavior of the individual components and still identify a capability that none possesses alone.

### Scale and realizability

What is theoretically possible may require a certain scale to become realizable.

In the reflection example, we measure scale by the number of steps available. The scale required depends on what we want to realize. Two steps suffice to translate the line by one unit. To translate it by ten units, we need at least twenty steps. Both translations are possible under the same rules.

Let $\mathcal R_N(S)$ denote the operations we can realize in at most $N$ steps using a fixed set of basic operations $S$. With zero steps, we leave the input unchanged. As we increase the number of available steps, every operation we could already realize remains within reach.

$$
\mathcal R_N(S)\subseteq\mathcal R_{N+1}(S).
$$

Taking the union over all finite scales gives us the full set of operations that are theoretically possible under these rules, including the identity.

$$
\bigcup_{N\geq 0}\mathcal R_N(S)=\langle S\rangle.
$$

For any operation in this set, we can ask when it first becomes realizable. The smallest $N$ for which it belongs to $\mathcal R_N(S)$ gives us the minimum scale required.

### Gradual change and phase transitions

In the reflection example, the distance we can translate grows steadily with each additional pair. In a branching computation, changing how the components connect can have a much sharper effect.

Huberman and Hogg [3] studied a model in which each process calls others. If each process makes fewer than one new call on average, the expected number of calls shrinks from one generation to the next. Above one, it grows. Here the critical quantity is the average number of outgoing calls, even when the rules governing each individual call stay the same.

Wei et al. [4] reported abrupt gains on some language model tasks as models grew larger. Our framework suggests a way to investigate these observations. Which operations became realizable at that scale? What is the minimum number of components required to realize them? How do these operations contribute to the newly observed capabilities?

## Toward a general theory of emergence

With two reflections, we can see exactly how the ability to translate a line arises. Imagine being able to predict, with similar clarity, when a colony of ants will find a shorter route to food or a network of neurons will learn to recognize a face.

Perhaps the same mathematical principles will turn up in places as different as an ant colony and a neural network. Our hope is that one day we can bring those principles together in a general theory of emergence that explains when and how more becomes different.

## References

[1] P. W. Anderson, “[More Is Different](https://doi.org/10.1126/science.177.4047.393),” *Science*, vol. 177, no. 4047, pp. 393–396, 1972.

[2] I. Goodfellow, Y. Bengio, and A. Courville, “[Deep Feedforward Networks](https://www.deeplearningbook.org/contents/mlp.html),” in *Deep Learning*, MIT Press, 2016, ch. 6.

[3] B. A. Huberman and T. Hogg, “[Phase Transitions in Artificial Intelligence Systems](https://doi.org/10.1016/0004-3702(87)90033-6),” *Artificial Intelligence*, vol. 33, no. 2, pp. 155–171, 1987.

[4] J. Wei et al., “[Emergent Abilities of Large Language Models](https://arxiv.org/abs/2206.07682),” *Transactions on Machine Learning Research*, 2022.
