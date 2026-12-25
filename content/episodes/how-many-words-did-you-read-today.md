---
title: "How many words did you read today?"
description: "The Wordometer is a step counter for reading: eye-tracking glasses estimate how many words you read by counting the jump your eyes make at the end of each line."
date: 2026-12-24T06:02:00+00:00
url: /podcast/how-many-words-did-you-read-today/
image: /audio/art/kunze2013wordometer-wide.jpg
---
<img src="/audio/art/kunze2013wordometer-wide.jpg" alt="Line drawing for the episode “How many words did you read today?”" width="1200" height="675" style="width:100%;height:auto">

The Wordometer is a step counter for reading: eye-tracking glasses estimate how many words you read by counting the jump your eyes make at the end of each line.

Over ten short English texts, the total was off by 8.2 percent, which is within the range of a step counter. Looking at each text on its own, the average error was 14.5 percent. The episode explains how eyes move when we read, how the glasses recognise the page, and what happens when a reader goes back over a line.

<audio controls preload="none" style="width:100%" src="/audio/mp3s/kunze2013wordometer.mp3"></audio>

[Watch on YouTube](https://youtu.be/XNOcfHI8W40) | [All episodes](/podcast/) | [MP3](/audio/mp3s/kunze2013wordometer.mp3)

## The paper

Kai Kunze, Hitoshi Kawaichi, Kazuyo Yoshimura, Koichi Kise. 2013. The Wordometer: Estimating the Number of Words Read Using Document Image Retrieval and Mobile Eye Tracking. 12th International Conference on Document Analysis and Recognition (ICDAR 2013), pp. 25-29. IEEE.\
[doi.org/10.1109/ICDAR.2013.14](https://doi.org/10.1109/ICDAR.2013.14) | [PDF](/papers/pdf/kunze2013wordometer.pdf) | [BibTeX](/papers/bib/kunze2013wordometer.bib)

## Chapters

- 0:00 The question
- 0:53 Seeing isn't reading
- 1:15 How your eyes move when you read
- 1:44 The glasses and the study
- 2:29 Results: how close was the count?
- 3:54 When a reader goes back over a line
- 4:22 Limits: known pages, and no measure of understanding
- 5:15 The paper and its authors

## Transcript

The narration is an AI copy of Kai Kunze's own voice. AI helped write the script from the full paper.

You probably know how many steps you took today. But how many words did you read? I'm Kai Kunze, and this is one of my papers, in about six minutes. What you're hearing is an AI copy of my voice.

Counting steps is a funny success story. A step counter knows almost nothing about you. It can't tell if you walked to the bakery or up a mountain. But one review of studies found that people who wear one walk over a kilometre and a half more per day. One simple number, and people move.

So in twenty thirteen, at Osaka Prefecture University, we asked: can we do that for reading? People who read more also tend to have a larger vocabulary and to know more about the world. If we could count your words the way your phone counts your steps, you'd have a number for that as well. We called it the Wordometer.

Now, how would you count the words somebody reads? You could put a camera on them, and count every word they see. But imagine you're a tourist in Japan, and you can't read Japanese. There's text everywhere. You see thousands of words, and you read none of them. Seeing isn't reading.

So we have to look at the eyes. Here's something you can try right now, if there's any text near you. When you read, your eyes don't glide along the line. They hop. They rest for a moment, then hop a little to the right, rest, and hop. And at the end of the line, they make one big jump, all the way back to the left.

That big jump is the trick. Count the jumps back, and you know how many lines somebody read. Multiply by the number of words in a line, and you have the number of words.

To see the jumps, we used eye-tracking glasses. They have a camera that looks at the page, and others that look at your eyes. The software recognises which page is in front of you, and works out where on that page you're looking.

First, it has to know if you're reading at all, or just looking around the room. It got that right about nine times out of ten.

Then came the counting. Ten people each read ten short English texts, around two hundred and eighty words each. Well, nine people. The tenth kept falling asleep. That's in the paper, and we had to leave him out.

So, your guess. A step counter is typically off by somewhere between three and ten percent. How far off were the glasses?

With the simple version, just lines times words, the total over all ten texts was off by thirteen and a half percent. We also built a second version, which learned from other signals, such as how long you take, and how far your eyes travel. That one was off by eight point two percent. That's inside the range of a step counter.

It's a nice number. I'd still like to take it apart with you.

Eight point two percent is the error over all ten texts together. If the system counts too many words in one text and too few in the next, the two mistakes partly cancel out. Look at each text on its own, and the average error is higher: fourteen and a half percent. That's about forty words in a text of two hundred and eighty.

And there's a detail in the tables that's easy to miss. For one of the readers, the total was almost perfect. Three words off, out of nearly two thousand eight hundred. But look at the single texts. The shortest had about two hundred words, and the longest had more than four hundred. The system said around two hundred and eighty every time. It had more or less learned the length of an average text. Add that up ten times, and you get a very good total. It didn't notice which text was long and which was short.

Then there's reader H. Reader H blinked a lot, and often went back to read the end of a line again. Every time, the system saw another jump, and counted another line. The simple version gave this reader almost fifty percent too many words. The better one brought that down to about twenty-two. But is reading something twice a mistake? You did read those words. It depends on what you want to count.

The biggest limit is a practical one. The system had to know every page beforehand. All ten texts were stored in a database, so that it could look up the page and the number of words per line. That's fine in a lab. It's no use with the newspaper on your kitchen table.

And of course, it counts words. It can't tell you if you understood them, or if you'll still remember them tomorrow.

So was the idea any good? What I'd like you to keep is the part about the jump. You don't need to read somebody's mind, or even read the text along with them, to get a rough idea of how much they read. One movement of the eyes, repeated at the end of every line, carries a lot of that. For a first attempt, with nine readers, that was worth knowing.

And when somebody shows you a very good average, ask to see the single cases.

The paper is called "The Wordometer". I wrote it with Hitoshi Kawaichi, Kazuyo Yoshimura and Koichi Kise. It came out in twenty thirteen, at the International Conference on Document Analysis and Recognition. You'll find the link in the notes. Thanks for listening.

<script type="application/ld+json">{"@context": "https://schema.org", "@type": "PodcastEpisode", "@id": "https://kaikunze.de/podcast/how-many-words-did-you-read-today/#episode", "url": "https://kaikunze.de/podcast/how-many-words-did-you-read-today/", "name": "How many words did you read today?", "description": "The Wordometer is a step counter for reading: eye-tracking glasses estimate how many words you read by counting the jump your eyes make at the end of each line.", "datePublished": "2026-12-24T06:02:00+00:00", "duration": "PT5M33S", "inLanguage": "en", "image": "https://kaikunze.de/audio/art/kunze2013wordometer.jpg", "author": {"@id": "https://kaikunze.de/#person"}, "partOfSeries": {"@type": "PodcastSeries", "name": "Read Me a Paper", "url": "https://kaikunze.de/podcast/", "webFeed": "https://kaikunze.de/audio/feed.xml"}, "associatedMedia": {"@type": "AudioObject", "contentUrl": "https://kaikunze.de/audio/mp3s/kunze2013wordometer.mp3", "encodingFormat": "audio/mpeg", "duration": "PT5M33S", "transcript": "You probably know how many steps you took today. But how many words did you read? I'm Kai Kunze, and this is one of my papers, in about six minutes. What you're hearing is an AI copy of my voice.\n\nCounting steps is a funny success story. A step counter knows almost nothing about you. It can't tell if you walked to the bakery or up a mountain. But one review of studies found that people who wear one walk over a kilometre and a half more per day. One simple number, and people move.\n\nSo in twenty thirteen, at Osaka Prefecture University, we asked: can we do that for reading? People who read more also tend to have a larger vocabulary and to know more about the world. If we could count your words the way your phone counts your steps, you'd have a number for that as well. We called it the Wordometer.\n\nNow, how would you count the words somebody reads? You could put a camera on them, and count every word they see. But imagine you're a tourist in Japan, and you can't read Japanese. There's text everywhere. You see thousands of words, and you read none of them. Seeing isn't reading.\n\nSo we have to look at the eyes. Here's something you can try right now, if there's any text near you. When you read, your eyes don't glide along the line. They hop. They rest for a moment, then hop a little to the right, rest, and hop. And at the end of the line, they make one big jump, all the way back to the left.\n\nThat big jump is the trick. Count the jumps back, and you know how many lines somebody read. Multiply by the number of words in a line, and you have the number of words.\n\nTo see the jumps, we used eye-tracking glasses. They have a camera that looks at the page, and others that look at your eyes. The software recognises which page is in front of you, and works out where on that page you're looking.\n\nFirst, it has to know if you're reading at all, or just looking around the room. It got that right about nine times out of ten.\n\nThen came the counting. Ten people each read ten short English texts, around two hundred and eighty words each. Well, nine people. The tenth kept falling asleep. That's in the paper, and we had to leave him out.\n\nSo, your guess. A step counter is typically off by somewhere between three and ten percent. How far off were the glasses?\n\nWith the simple version, just lines times words, the total over all ten texts was off by thirteen and a half percent. We also built a second version, which learned from other signals, such as how long you take, and how far your eyes travel. That one was off by eight point two percent. That's inside the range of a step counter.\n\nIt's a nice number. I'd still like to take it apart with you.\n\nEight point two percent is the error over all ten texts together. If the system counts too many words in one text and too few in the next, the two mistakes partly cancel out. Look at each text on its own, and the average error is higher: fourteen and a half percent. That's about forty words in a text of two hundred and eighty.\n\nAnd there's a detail in the tables that's easy to miss. For one of the readers, the total was almost perfect. Three words off, out of nearly two thousand eight hundred. But look at the single texts. The shortest had about two hundred words, and the longest had more than four hundred. The system said around two hundred and eighty every time. It had more or less learned the length of an average text. Add that up ten times, and you get a very good total. It didn't notice which text was long and which was short.\n\nThen there's reader H. Reader H blinked a lot, and often went back to read the end of a line again. Every time, the system saw another jump, and counted another line. The simple version gave this reader almost fifty percent too many words. The better one brought that down to about twenty-two. But is reading something twice a mistake? You did read those words. It depends on what you want to count.\n\nThe biggest limit is a practical one. The system had to know every page beforehand. All ten texts were stored in a database, so that it could look up the page and the number of words per line. That's fine in a lab. It's no use with the newspaper on your kitchen table.\n\nAnd of course, it counts words. It can't tell you if you understood them, or if you'll still remember them tomorrow.\n\nSo was the idea any good? What I'd like you to keep is the part about the jump. You don't need to read somebody's mind, or even read the text along with them, to get a rough idea of how much they read. One movement of the eyes, repeated at the end of every line, carries a lot of that. For a first attempt, with nine readers, that was worth knowing.\n\nAnd when somebody shows you a very good average, ask to see the single cases.\n\nThe paper is called \"The Wordometer\". I wrote it with Hitoshi Kawaichi, Kazuyo Yoshimura and Koichi Kise. It came out in twenty thirteen, at the International Conference on Document Analysis and Recognition. You'll find the link in the notes. Thanks for listening."}, "citation": {"@type": "ScholarlyArticle", "@id": "https://kaikunze.de/publications/#kunze2013wordometer", "name": "The Wordometer: Estimating the Number of Words Read Using Document Image Retrieval and Mobile Eye Tracking", "url": "https://doi.org/10.1109/ICDAR.2013.14", "sameAs": "https://doi.org/10.1109/ICDAR.2013.14"}, "sameAs": "https://youtu.be/XNOcfHI8W40"}</script>
