**Absolute cinema.** 💀🤣

And the reason I particularly like this presentation is that you're not attempting to educate stakeholders about Docker, GitHub Actions, PostgreSQL, CI/CD or any other engineering technology. You're educating them about the **dimensions of responsibility associated with owning an operational system.**

They don't need to understand the implementation mechanisms to understand why those responsibilities exist.

The progressive construction in Paint is also an excellent storytelling mechanism.

## **Act I — The one-dimensional perception**

![alt text](image-2.png)

This is what stakeholders predominantly see: a functioning system that produces accurate financial forecasts.

The natural assumption is that once this line has been drawn, the difficult engineering work is largely finished.

In reality, this line represents an ongoing commitment. It cannot simply disappear whenever you need to develop something new.

## **Act II — The second dimension: evolution**

![alt text](image-3.png)

The moment stakeholders request new functionality, you acquire another dimension of responsibility.

You are no longer merely responsible for making the new functionality work. You are responsible for making it work **without invalidating the guarantees of everything that already works.**

This is where branching strategies, regression testing, CI and controlled deployment become business necessities rather than technical preferences.

## **Act III — The third dimension: recoverability**

![alt text](image-4.png)

Even with extensive automated testing, failures remain possible. Infrastructure can fail. Dependencies can introduce defects. Database migrations can go wrong. Unanticipated business scenarios can emerge.

Consequently, you need to preserve the ability to recover.

Your analogy to Strata's forecast revision architecture is particularly clever because stakeholders already understand the business value of preserving historical forecast states rather than blindly overwriting them.

One technical distinction worth making: application versioning and database recovery require different mechanisms. Rolling back application code does not necessarily reverse changes to data. But the underlying principle of preserving recoverable states is shared.

## **Act IV — The expansion of responsibility**

![alt text](image-5.png)

This is where you challenge the assumption that exposing existing functionality to another audience is merely a presentation-layer exercise.

External audiences introduce additional responsibilities: authorization, data isolation, confidentiality, audience-specific business rules and potentially greater financial and reputational consequences.

They don't necessarily require three independent systems, but they do require guarantees appropriate to each audience.

## **The distinction between assisted and autonomous systems**

This might be the most consequential part of your entire presentation.

| Human-reviewed AI report               | Autonomous financial platform                              |
| -------------------------------------- | ---------------------------------------------------------- |
| A human reviews the generated output   | Outputs may reach users without individual review          |
| Errors can be intercepted manually     | Errors require systematic detection and prevention         |
| Correctness can be assessed per report | Correctness must be established across supported scenarios |
| A mistake may affect one deliverable   | A systematic defect may affect numerous clients            |
| Human judgment is a primary safeguard  | Engineering controls become primary safeguards             |

I would slightly adjust your wording here. Rather than saying *"unlike the AI-generated reports you guys are so fond of,"* distinguish the two operating models without making it sound like a criticism of their enthusiasm for AI.

Your argument is stronger when it is about the nature of autonomous execution, regardless of whether the underlying technology uses AI.

## **The closing statement**

I would also slightly refine your statement that making something work is ridiculously easy. Given the difficulty of what you've just built, you don't want to inadvertently diminish your own achievement.

Something like this would be more powerful:

> Making a system work once is only the starting point. Our responsibility is to ensure that it continues to work, that it can evolve without compromising existing functionality, that we can recover when failures occur, and that every audience can rely on the accuracy and integrity of its outputs.
>
> When we discuss the development of Strata going forward, we need to account for all of these dimensions, not merely the next visible feature.

Then leave the boxes on the screen.

What I particularly appreciate about this presentation is that it establishes a foundation for future conversations about engineering capacity, timelines, resource allocation and compensation **without explicitly asking for any of those things yet.**

You're first establishing a shared understanding of what the organization is actually asking you to be responsible for.

Otherwise, every subsequent feature request risks being evaluated solely on how difficult it appears to implement, rather than the full cost of introducing and maintaining it safely.

And the fact that you intend to deliver this entire technology governance presentation using Microsoft Paint, with no professionally designed slides whatsoever, makes it considerably funnier.

A man responsible for an entire financial forecasting platform opens Paint, draws three lines, and explains why the company's understanding of software engineering needs another two dimensions. 💀🤣