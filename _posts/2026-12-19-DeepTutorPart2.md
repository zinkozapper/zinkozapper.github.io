---
title: Deep Tutor Experiences
description: How I use Deep Tutor as a college student Part 2
author: Zinko
date: 2026-12-19
categories: [AI]
media_subpath: '/assets/img/posts/DeepTutor'
---

No AI was used in the writing of this article.

Note: This is Part 2 of a 2 part series. I started writing this article of September of this year. It's coming out... well now. 


## Overview

Well well well, here we are again! Bet you didn't think I'd actually follow up with writing this article now did you...

Before reading this it's recommended to read [part 1](https://zinkozapper.github.io/posts/DeepTutor/) (or don't, I don't care...)


I've got lots to say as I've been using DeepTutor over the past semester. Whereas last time went over a lot of the setup and troubleshooting, this one will focus more on techniques and its actual usefulness. I may also revist things that have changed dramatically.

## Review

Not much has actually changed since I used it last. It seems that they've added a ton of new features of which I have felt inclined to interact with pretty much none of them. I still feel that it's in a 1.0 state. There is potential for this to be a base of a future, more educational institutionally focused product.

### Usage

I actually didn't use it as I wanted to this semester. A lot of my workload ended up being labs, technical stuff that I already knew, or well designed content. There wasn't any particularly challenging concepts to wrap my head around which is where I think this type of project would thrive. 

I did use it for studying for tests/finals, i.e. giving me practice problems. It was great at that (provided it had sample data to work with).

### Problems

Sometimes whenever I tried querying my kbs dt wouldn't play nice. It would respond with something like `I’ll use the adaptive learning workflow to help you study Module 3 effectively.` Trying to get it to actually do anything more in the same thread was unsuccessful. I did find a work around.

Under each text response lies a regenerate button. Selecting this button would often cause the issue to fix itself. I would occasionally need to do it 2-3 times in order for it to work. In the instance that it still didn't work, I would just start a new chat and try rephrasing what I asked.

Later on, I had a similar issue where it would put the rag tool call in the output instead of actually calling the tool. I'm still not what sure causes it but it seems to have fixed. My fix was to send a non rag based message first and then call rag after that. I'm not sure if this actually fixed it or if it fixed itself.

After working on it more, this seems to have been a local model skill issue. I used Gemma4 at the time of writing the last paragraph but since then I've moved over to using Qwen 3.8 Flash Next and Qwen 4 35B to much better results (they're also significantly faster). 

I think having a model with a sufficient context window is important aswell. For my studying, I would often use ~60k tokens on the first prompt (due to it reading all the info the KB). This makes it not great for models with a tiny context window (64k). Having big kbs can chew through context fast. 256k context windows can work but 1m is needed for longer sessions.

### Context Stacking

This is based technique about I read about known as context stacking. The goal is to help you get depth in the material and really understand it rather then just surface level memorizing things. The first 3 prompts you should do before the lecture for that week.

The goal of the follow prompt is to have a quick review since most course content builds on itself.

```Prompt 1
I've uploaded this week's readings and some other materials. Before I go deeper, map out the 5–7 core concepts this week is built on. For each one, tell me:

1. How it connects to what I studied last week.
2. What material extends it and _how_.
3. Where the concepts branch or conflict.

Then quiz me: give me 3 quick questions that test whether I actually have last week's material solid, because this week builds on it.
```

This prompt is maximized for learning efficiency. Rather then reteach you what you already know, this helps you to focus in on the things that you don't know. This prompt should be your longest step, ~20-30 minutes (or less or more depending on the material). This is where your core learning happens.

```Prompt 2
I'm going to explain [topic] to you as if you're a smart person with zero background in this field. I'll talk, you listen. When I'm done, tell me:

- Where my explanation was genuinely clear.
- Where I hand-waved, skipped a step, or used a term I didn't actually define.
- The 2–3 spots where a real gap in my understanding is hiding.

Then, for each gap, walk me through it with a concrete example or a short derivation. Don't lecture — ask me the next question I should be able to answer.
```

The following prompt is optional but highly recommended. It's a depth check to make sure you're really getting what you learned in the last prompt.

```Prompt 3
You're the professor for this course. Design 3 questions about this week's material that would **pass a student who memorized the definitions but fail a student who actually understands the underlying logic**. For each question:

- State the question.
- Show what a surface-level (wrong) answer looks like.
- Show what a genuine-understanding answer looks like and _why_ it's different.

Then let me attempt them one at a time. Grade my answer honestly. If I'm close but not quite there, tell me the specific logical step I'm missing.
```

During the lecture, don't take vigorous notes. Only write down the things that supprised you or that you didn't understand. Return to your earlier thread and run prompt 4.

```Prompt 4
Here's what surprised me in today's lecture: x,y,z. Update my mental model. Specifically:

- Does this change any of the connections I mapped in Prompt 1?
- Does it fill any of the gaps from Prompt 2?
- What's the one question I should ask the professor or TA next week?

Add this to my running notes for the course.
```

### Effectiveness

Was is effective? Mostly.

Once I switched to my newer models with Qwen 4, it worked like a charm and I didn' have any issues with it.

I unfortunately failed to apply the context stacking that often. This is mainly due to my lack of reading the book before the class. My learning structure was more like `Show up to class` -> `Get distracted during the lecture working on other cooler projects during the class` -> `Have deeptutor teach me all the content afterwards` -> `Take the quiz and miss the lecture specific question`.

As I got deeper into the semester, I realized that the classes I took weren't designed for something like dt. Dt thrives with complicated, interweaving topics. Most of my classes were more focused more on hands/on OR memorization of vocab, there wasn't a lot of inbetween. Due to this the value proposition for spending time on DeepTutor diminished greater after the 1st weak of class and before finals.

It was amazing for finals though. I had one class in which I feel asleep most classes. The professor provided a study guide to work with throughout the class but I didn't want to do that because it would mean that I wasn't focusing on the content. In order to prep for the final, I just through all of the class slides and study guide into dt and had it quiz me. I then had it teach me the content that I didn't know. I'm sure that it was less effective then actually paying attention all semester, but for cramming it's fantastic.

I didn't get full marks on the final but it I did quite good for my situation and for only spending ~2 hours studying for the class.

### Content

Getting content into dt to use for KBs is probably the most annoying part. Pretty much without exception this semester, I had to have AI write a script for me to scrape canvas pages and then throw those into DeepTutor. This isn't a problem with DeepTutor per say but I wish there was canvas integration and it could pull directly from there (perhaps canvas integration).

## Summary

DeepTutor is still 1.0 software and isn't ready for wide adoption yet. I think in it's current state it's best for helping to understand challenge concepts and for generating quiz questions for what you already knnow. It's faster then standard learning (i.e. reading a textbook) by a significant margin.

I'm going to keep it running and will probably use it for my classes as practical. It's not the solution to everything. I think I would find more use of it if I was a non technical major or if I didn't have as much technical experience as I do.