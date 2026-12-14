# Dream Job

My first web page: a one-page site about wanting to become a software engineer, in HTML, CSS and a little JavaScript.

## Overview

The first project of PathLine Training Academy's web development track (Level 0). The brief was a single page about your dream job, written for children. Mine explains why I wanted to be a software engineer, the steps I was taking towards it, and what software engineers actually do.

The HTML was the easy part once I had learned how to learn. Most of the work went into the CSS, getting past "some colours" to a look that keeps a child's attention, with emojis doing a lot of the work. The JavaScript stays small: a few buttons and an input that give the reader something to press and see their own name on the page.

## Technical deep dive

**Plain HTML and CSS.** Headings, coloured cards, an icon row, a list with inline icons and a quote box, all styled with one hand-written stylesheet. There is no framework or reset library.

**A greeting based on the time.** On load, `main.js` reads the current hour and writes "Good morning", "Good afternoon" or "Good evening" at the top of the page.

**Two small interactions.** A surprise button picks one of five encouraging messages at random and colours it to match. A name field greets you by name, or asks you to type one if it is empty.

**CSS-only shapes.** A row of circles, triangles and squares drawn with CSS bounces on a loop, with no images involved.

## Features

- Coloured cards with a rainbow accent bar
- Icon row and themed sections
- Greeting that changes with the time of day
- Random surprise message button
- Greet-by-name input
- Bouncing CSS shapes

## Tech

HTML5 · CSS3 · JavaScript

## How to run

Open `index.html` in a browser.

## Repo contents

- `index.html`: the page
- `mainStyle.css`: all styles and animations
- `main.js`: the greeting, the surprise button and the name greeting
- `*.png`: the icons used on the page

---

Part of [Zeiad Abogebba's portfolio](https://github.com/zeiadabogebba). The full write-up is on the portfolio site.
