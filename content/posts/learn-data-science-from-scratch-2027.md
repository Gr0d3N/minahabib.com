---
title: "If I started data science from scratch in 2027"
date: 2026-12-31
draft: false
tags: ["learning", "data science", "career"]
summary: "AI writes the code now, so what should a beginner learn first? The foundations: the math, how machine learning works, and how to read code. A plan for 30 minutes a day."
---

Everyone says the same thing now. Don't start with code, because AI writes it for you.

Fine. But that is the easy part. If I don't start with code, what do I start with?

Here is my answer. I would start with the foundations. The math first, then how machine learning works. Code comes last, and it looks different from before.

## Why foundations come first

AI gives you a method in seconds. Ask it how to forecast demand, and it hands you a model, a plan, and working code.

What it does not have is your context. It doesn't know what a wrong forecast costs your business. It doesn't know which mistakes you can live with. It doesn't know that your data has a hole in March.

You know these things. AI doesn't.

So the real skill is not producing answers. It is deciding if an answer fits. To decide, you need to understand how things work underneath. Without that, you can only trust the output or not trust it. That is a coin flip.

I learned this again this year at work. I saw a forecast that was as good as it could be, yet it scored as badly biased. The score was not wrong. It was telling me something different from what I thought. I only saw that because I understood what the score measures.

Here is the same lesson with made-up numbers. Say you forecast weekly demand for a product over ten weeks. Nine weeks, demand is 1 unit. One week, there is a spike and demand is 11. The total is 20.

The median of these weeks is 1. So the best median forecast is 1 every week. Add it up and you get 10, against an actual total of 20. Bias shows about -50%. It looks like a bad underforecast. Nothing is wrong if the median is what you want. If you need the total, you need a different forecast.

If AI said "your bias is -50%, fix it," and you didn't know why, you might push the forecast up to hit the total. A flat 2 every week does that. Then it would be too high in nine weeks out of ten, and too low in the spike week. It misses all ten.

## The path I would take

Three parts. The order matters.

### Part 1: The math

Three subjects. You don't need to be great at them. You need to be comfortable.

Probability and statistics come first. They teach you how to think about uncertainty, spread, and noise. A forecast is a statement about uncertainty, and so is a test result. You can find a free course at [probabilitycourse.com](https://probabilitycourse.com).

Then linear algebra. Data is tables of numbers, and models work on those tables. I would use "No Bullshit Guide to Linear Algebra" by Ivan Savov.

Then calculus. This is how models learn. They change their numbers a little at a time to make errors smaller. For a book, I would use Gilbert Strang's [Calculus](https://ocw.mit.edu/courses/res-18-001-calculus-fall-2023/), free on MIT OpenCourseWare.

### Part 2: ML concepts

Then I would read "An Introduction to Statistical Learning with Python," called ISLP. It is amazing, and it is [free](https://www.statlearning.com).

It teaches what a model is trying to do and how it can go wrong. It covers overfitting, how to test a model fairly, and how to compare methods. You will not use every method in it. The goal is to know how things work, so a suggestion never feels like magic.

### Part 3: The code

I would still learn to code, but I would learn to read it more than write it. When AI gives you a model, you must understand what the code does. What data goes in? How was it tested? What is it measuring?

So I would not memorize syntax or long lists of tools. Those change every year, and AI handles the details. I would write less and read more.

## A plan for 30 minutes a day

Thirty minutes a day is about 15 hours a month. That is enough, if you keep going. Here is the order I would use.

- Months 1 to 3: probability and statistics.
- Months 4 and 5: linear algebra.
- Month 6: calculus, just enough to see how a model learns.
- Months 7 to 9: ISLP, chapter by chapter. After each one, write in your own words what the method does and when it fails.
- Month 10 and on: ask AI to build a model on data you care about. Then question every choice it made. Where you can't answer, go back to the book.

This takes most of a year. That is fine.

## Consistency beats quantity

Thirty minutes every day beats five hours on one Sunday. The habit does the work, not the hours.

One book you finish beats five you start. Collecting courses feels like progress, but it isn't. Pick one resource per subject and stay with it.

You will miss days. That is normal. Just start again the next day.

Don't wait to feel ready. Open [probabilitycourse.com](https://probabilitycourse.com) today and start the first chapter. That is all you need for this week.

## What comes next

This post is the map. Through January I'll go deeper on each part, one post a week. The math, the ML foundations, and how to judge what AI gives you.

AI will keep getting better at writing answers. The people who stand out will be the ones who know which answer is right.
