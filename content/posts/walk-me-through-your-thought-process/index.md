---
title: "Walk Me Through Your Thought Process"
date: 2026-12-09
description: "Communication isn't about what was said. It's about what was heard. That goes for AI agents too."
tags: ["linkedin", "ai", "agents", "soft-skills", "leadership", "opinion"]
categories: ["tech"]
originalURL: "https://www.linkedin.com/posts/wynand-pieters_softwaredevelopment-ai-aiagents-activity-7536439728066297856-OKRj"
cover:
    image: "posts/walk-me-through-your-thought-process/images/banner.png"
    alt: "Cover image for Walk Me Through Your Thought Process"
    caption: ""
---

"Walk me through your thought process here?"

This is a question I used to ask new people on the team, especially juniors, when they "finished" their first feature or fix.

Before I even looked at the code or the PR, I needed to know how they got to the solution. That way I could map it against what I knew about the requirements and the spec, and figure out what they actually understood about the assignment.

Because communication is already hard. Misunderstandings happen. Assumptions get made when they shouldn't. I use this question a lot outside coding too, trying to understand better.

I've been thinking about that question a lot this week because of a feature I recently worked on, where I relied on Fable a lot more than usual. I'm fairly new to the codebase and still figuring things out, but we wanted this done quickly because it's the foundation for a bigger, more important feature.

But I kept feeling uneasy. I couldn't put my finger on it. I tested and retested, and still felt uneasy, because nearly 20 years of experience was telling me something was off.

Mitchell Hashimoto recently described what he calls the "whiteboard defense": he should be able to pull you aside at any moment and have you explain any customer-facing system you've shipped. Not line by line. He doesn't care if you remember function names. But you should be able to explain how it works and defend the decisions. Why X instead of Y? Where does it fail?

And I couldn't.

So I did what I used to do with juniors. I asked Claude the question: "Walk me through your thought process here?"

And there it was. The mismatch. Two requirements that got conflated. It looked right on paper. All the tests passed. But it missed the intent.

I couldn't answer "why X instead of Y" because nobody had actually decided. The agent had quietly merged two things that were meant to be separate, and every test confirmed it did what it thought I wanted.

I was reminded once again that working with AI is a lot like working with an eager junior. It does exactly what you tell it, and it's super keen to get it done. But "exactly what you told it" and "what you meant" aren't always the same thing.

I learned recently that communication isn't about what was said. It's about what was heard.

So make sure you were heard correctly.

In human-to-AI communication, and in human-to-human communication.

.
.
.
.
.

#SoftwareDevelopment #AI #AIAgents #Communication #CodeReview #EngineeringLeadership #Mentorship #SoftwareEngineering #DeveloperLife #TechLeadership


---

*This post was originally published on [LinkedIn](https://www.linkedin.com/posts/wynand-pieters_softwaredevelopment-ai-aiagents-activity-7536439728066297856-OKRj)*
