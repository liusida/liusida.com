In 2026, AI systems proposed solutions to hundreds of open math problems. Some mathematicians began to wonder how much of mathematics would be left for humans to do. [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3)

If even mathematicians are wondering about their future, the rest of us might ask a simpler question.

*If AI can do that, why should I bother studying math?*

However, I think this is a wonderful time to study math. What needs to change is the way we teach it.

## Who cares?

Recently, I opened a textbook on abstract algebra. Page after page, I encountered theorems and lemmas, each accompanied by a carefully written proof.

I could follow the arguments with some effort. What I couldn’t figure out was why I should care. What were these mathematicians thinking? Did they really think like computers, working through a list of instructions and applying one rule after another?

I think science writers often do a much better job here. A good physics book might begin by asking why the Moon doesn’t fall to Earth. Then comes the surprise. It *is* falling. Now I want to know how it keeps missing us.

By the time the author gets to the equations and the evidence, I have a reason to keep reading.

And even if I can’t derive the equations of motion, I’ll never look at the Moon quite the same way again.

Why shouldn’t we give students that experience in mathematics?

## Two pirates and a dessert

When my son was quite young, I told him a story about two pirates who had to divide their gold. How could they do it if neither trusted the other to divide it fairly?

One pirate makes two piles. The other gets to choose first.

My son thought it was a good trick. Ever since then, whenever we share a dessert, one of us cuts it in two and the other gets to choose first.

We never discussed why the trick works, let alone how to extend it to three or more pirates. Yet he already knows when and how to use it.

## Why does the trick work?

The first pirate makes two piles that look equally valuable to him, so he’s happy with either one. If the second pirate thinks one pile is worth more, he can take it.

Notice what we’ve accomplished. The pirates don’t have to agree on what the piles are worth. Neither would prefer the other’s pile.

Now a third pirate shows up. The first pirate makes three piles. What if the other two both want the same one?

Before we try to fix the trick, let’s write down exactly what we liked about it. Mathematicians call this idea of fairness *envy-freeness*.

Give each pirate a number. Let $X_i$ be pirate $i$’s share, and let $V_i$ describe how he values things.

So $V_i(X_i)$ is how much he values his own share. Change just one letter and we get $V_i(X_j)$, how much he values pirate $j$’s share. The little $i$ on the $V$ stays the same because we’re looking at both piles through the same pirate’s eyes.

With two more symbols, $\geq$ for “at least as much” and $\forall$ for “for all,” we can say what we want for any number of pirates.

$$
V_i(X_i) \geq V_i(X_j) \qquad \forall i,j
$$

It means each pirate values his own share at least as much as he values anyone else’s share.

Can we always do that?

If the treasure is a single diamond that everyone wants and nobody’s allowed to cut, we’re out of luck.

So let’s go back to dessert. Imagine a cake with icing and strawberries. Some people love the icing. Others care only about the strawberries. Suppose we can cut everything as finely as we like, the value of a serving is the sum of the values of its pieces, and moving a cut a tiny bit changes its value only a tiny bit.

Here’s what the **envy-free cake-cutting theorem** tells us.

No matter how many people are at the table, there’s always a way to divide the whole cake so that nobody would rather have someone else’s share.

I love that result. We’ve barely begun to puzzle over what to do with three pirates, and we already know a solution exists for a hundred.

If you’re curious about the proof, [Francis Su walks through it in *Rental Harmony*](https://math.hmc.edu/su/wp-content/uploads/sites/10/2019/06/Rental-harmony.pdf).

## A call for a revolution in mathematics education

My son knew what to do with a dessert before he could read a single line of that paper.

I’d like us to recognize three levels of understanding. Each is worth something.

1. **I’ve heard of the theorem.** I know an envy-free division is possible, even when people disagree about what’s valuable.
2. **I can apply it.** I can use the two-person trick to share a dessert, or recognize when the general theorem applies to a new problem.
3. **I can prove it.** I can show why such a division must exist whenever the assumptions hold.

Why should the inability to prove a theorem prevent someone from learning more mathematics?

If I know a theorem exists but do not understand its proof, I can study the proof when necessary. If I do not know the theorem exists, I may never realize that it is relevant to my problem.

Now that I can ask AI to walk me through a proof whenever I need it, I’d like students to spend more of their time in school discovering what’s out there.

I’d like to see entire textbooks organized around questions that make students curious. Let them try dividing the treasure. Let the third pirate show up and spoil their perfectly good solution.

The same approach works in pure mathematics. The objects we play with might be numbers instead of piles of gold. Try adding consecutive odd numbers starting with 1. You get 1, 4, 9, 16, 25. Why does a square turn up every time?

In either case, give students time to wish a theorem existed before telling them it does.

Then let students ask AI how to divide the cake among three people. Can they find a set of preferences that makes its solution fail? Learning to spot a mistake in a convincing explanation gives us one more reason to study proofs.

Even if AI eventually produces most new mathematical proofs, the number of people who benefit from mathematical knowledge could grow enormously.

Is math doomed? No. I see a bright future for it. I imagine more people using mathematics with confidence, at whatever depth they need, and enjoying it enough to come back for more.

## References

<a id="ref-1"></a>1. OpenAI, [An OpenAI model has disproved a central conjecture in discrete geometry](https://openai.com/index/model-disproves-discrete-geometry-conjecture/), May 20, 2026.

<a id="ref-2"></a>2. OpenAI, [On the Navier–Stokes Millennium Prize Problem](https://openai.com/index/navier-stokes-solution/), September 8, 2026.

<a id="ref-3"></a>3. *The Guardian*, [Tears and defiance](https://www.theguardian.com/science/2026/nov/29/mathematicians-finding-meaning-amid-ai-solutions), November 29, 2026.
