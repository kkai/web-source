---
title: "Can your phone hear the coffee grinder through your jeans?"
description: "Can a phone recognise everyday sounds from inside your pocket? A program trained on clean recordings was right only 60 to 70 percent of the time once the phone went into a pocket."
date: 2026-12-24T06:06:00+00:00
url: /podcast/can-your-phone-hear-the-coffee-grinder-through-your-jeans/
image: /audio/art/franke2009can-wide.jpg
---
<img src="/audio/art/franke2009can-wide.jpg" alt="Line drawing for the episode “Can your phone hear the coffee grinder through your jeans?”" width="1200" height="675" style="width:100%;height:auto">

Can a phone recognise everyday sounds from inside your pocket? A program trained on clean recordings was right only 60 to 70 percent of the time once the phone went into a pocket.

We recorded eleven kinds of sound, from a coffee grinder to a toilet flush, with an iPhone in jeans, golfing trousers, two jackets, a belt holster and out in the open. When the program trained on recordings from other pockets, it was right about nine times out of ten or better. The study dates from 2009, when phones had just begun to sense what is going on around them.

<audio controls preload="none" style="width:100%" src="/audio/mp3s/franke2009can.mp3"></audio>

[Watch on YouTube](https://youtu.be/VuWfUN7s7yM) | [All episodes](/podcast/) | [MP3](/audio/mp3s/franke2009can.mp3)

## The paper

Tobias Franke, Paul Lukowicz, Kai Kunze, David Bannach. 2009. Can a Mobile Phone in a Pocket Reliably Recognize Ambient Sounds? 2009 International Symposium on Wearable Computers (ISWC '09), pp. 161-162. IEEE.\
[doi.org/10.1109/ISWC.2009.34](https://doi.org/10.1109/ISWC.2009.34) | [PDF](/papers/pdf/franke2009can.pdf) | [BibTeX](/papers/bib/franke2009can.bib)

## Chapters

- 0:00 The question
- 0:23 Why sound tells you what people do
- 1:08 The recordings: 11 sounds, 6 places
- 1:50 Training and testing in the same pocket
- 2:35 Results: from the open into a pocket
- 3:19 The fix: train in a pocket
- 4:04 Limits
- 5:06 Who else might be listening?
- 5:39 The paper and its authors

## Transcript

The narration is an AI copy of Kai Kunze's own voice. AI helped write the script from the full paper.

What does the world sound like from inside your pocket? I'm Kai Kunze, and this is a paper I worked on, in about six minutes. What you're hearing is an AI copy of my voice.

If your phone's in your pocket right now, think about what it can hear. Your steps, probably. The cloth, rubbing against it. And somewhere behind that, the room you're in.

This paper is from two thousand and nine. The iPhone was still quite new, and we were working on programs that recognise what a person is doing. Sound is very good for that. If there's a coffee grinder running, somebody's making coffee. If there's a drill, somebody's drilling. A tap, a toilet flush, a printer: each of them tells you something about the day.

People had shown before that a computer can recognise sounds like these. But in those studies, the microphone was out in the open. It was on the wrist, or on the outside of the clothes. That isn't where a phone lives. A phone lives in a pocket, or in a case on your belt, with a jumper hanging over it.

So the question is simple. Does it still work through the cloth?

We took an iPhone, and put it in a pair of jeans, in golfing trousers, in a leather jacket, in a sports jacket, and in a holster on a belt. We also held it out in the open. Then we switched things on. A printer, a copier, a coffee grinder, a drill, a hot air gun, a microwave, a water boiler. We ran the tap, and flushed the toilet. We also recorded an office where nothing was going on, and the noise the cloth itself makes when you move.

That's eleven kinds of sound, in six places, fifteen times each. Nine hundred and ninety recordings. So yes, somebody flushed that toilet quite a few times for science.

Then a program learned to tell the sounds apart. First the easy version: it practises with recordings from the jeans, and it's tested with new recordings from the jeans. That worked very well. It listens in short pieces of half a second, and then takes a vote over the whole recording. With the vote, it was right in at least ninety-eight percent of the cases, wherever the phone was.

But that's not how it would be used. The easy way would be to train a program once, with clean recordings, and then people put it into all sorts of pockets.

So here's your guess. The program learns with the phone held in the open. Then the phone goes into a pocket. How often is it still right?

In about sixty to seventy percent of the cases, even with the vote. And that average hides something odd.

Some sounds came through very well. The microwave, the printer, the toilet and the coffee grinder were still recognised nine times out of ten, or better. Others fell apart. The water tap and the water boiler went down to about ten percent, and the drill to five. The hot air gun wasn't recognised a single time.

Cloth changes the mix of high and low tones, and some sounds suffer from that far more than others. To the program, a hot air gun in a pocket was simply a different thing.

The fix turned out to be easy. Let the program practise in a pocket. Even if it was a different pocket from the one in the test, it was right about nine times out of ten. And if it practised with a mix of all the other places, say everything except the jeans, and then went into the jeans, it was back up to a hundred percent, with the vote.

I find that the most useful result in the paper. The program didn't need to know the particular trousers. It seems that it only had to learn what "through cloth" sounds like. Even the rubbing of the pocket could be told apart from the sounds outside, as if it were just one more sound.

Now, a hundred percent should always make you a bit suspicious. So what does it stand on?

It's a small and tidy world. There were eleven kinds of sound, and the program only ever had to choose between those. It was tried in two pairs of trousers, two jackets and one holster. The paper doesn't test two sounds at once, or somebody talking over them, or cloth that rubs while the grinder is running. It also doesn't say how the program would do with a coffee grinder it has never met. Yours may sound quite different from ours.

And there's a catch in the comparison. In the pockets, the phone was about half a metre from the machine. For the clean recordings, it was only about twenty centimetres away. So some of that drop may come from the distance, and not from the cloth.

It's also a very short paper. Two pages. It asks one clear question, and answers it with a small experiment. I think that's a fine format, as long as nobody reads it as more than that.

And there's something the paper doesn't mention at all. A phone that can hear the toilet flush through your trousers can hear a lot of other things too. In two pages about how to make a phone listen better, there's no sentence on who else might want to listen. Today, I'd want that sentence in there.

But the technical lesson holds up, and it goes beyond phones. If you want something to work in a messy place, let it practise in a messy place. A clean recording teaches it about a world where nobody lives.

The paper is called "Can a Mobile Phone in a Pocket Reliably Recognize Ambient Sounds?" Tobias Franke led the work. I wrote it with him, Paul Lukowicz and David Bannach, at the University of Passau. It came out in two thousand and nine, at the International Symposium on Wearable Computers. You'll find the link in the notes. Thanks for listening.

<script type="application/ld+json">{"@context": "https://schema.org", "@type": "PodcastEpisode", "@id": "https://kaikunze.de/podcast/can-your-phone-hear-the-coffee-grinder-through-your-jeans/#episode", "url": "https://kaikunze.de/podcast/can-your-phone-hear-the-coffee-grinder-through-your-jeans/", "name": "Can your phone hear the coffee grinder through your jeans?", "description": "Can a phone recognise everyday sounds from inside your pocket? A program trained on clean recordings was right only 60 to 70 percent of the time once the phone went into a pocket.", "datePublished": "2026-12-24T06:06:00+00:00", "duration": "PT6M4S", "inLanguage": "en", "image": "https://kaikunze.de/audio/art/franke2009can.jpg", "author": {"@id": "https://kaikunze.de/#person"}, "partOfSeries": {"@type": "PodcastSeries", "name": "Read Me a Paper", "url": "https://kaikunze.de/podcast/", "webFeed": "https://kaikunze.de/audio/feed.xml"}, "associatedMedia": {"@type": "AudioObject", "contentUrl": "https://kaikunze.de/audio/mp3s/franke2009can.mp3", "encodingFormat": "audio/mpeg", "duration": "PT6M4S", "transcript": "What does the world sound like from inside your pocket? I'm Kai Kunze, and this is a paper I worked on, in about six minutes. What you're hearing is an AI copy of my voice.\n\nIf your phone's in your pocket right now, think about what it can hear. Your steps, probably. The cloth, rubbing against it. And somewhere behind that, the room you're in.\n\nThis paper is from two thousand and nine. The iPhone was still quite new, and we were working on programs that recognise what a person is doing. Sound is very good for that. If there's a coffee grinder running, somebody's making coffee. If there's a drill, somebody's drilling. A tap, a toilet flush, a printer: each of them tells you something about the day.\n\nPeople had shown before that a computer can recognise sounds like these. But in those studies, the microphone was out in the open. It was on the wrist, or on the outside of the clothes. That isn't where a phone lives. A phone lives in a pocket, or in a case on your belt, with a jumper hanging over it.\n\nSo the question is simple. Does it still work through the cloth?\n\nWe took an iPhone, and put it in a pair of jeans, in golfing trousers, in a leather jacket, in a sports jacket, and in a holster on a belt. We also held it out in the open. Then we switched things on. A printer, a copier, a coffee grinder, a drill, a hot air gun, a microwave, a water boiler. We ran the tap, and flushed the toilet. We also recorded an office where nothing was going on, and the noise the cloth itself makes when you move.\n\nThat's eleven kinds of sound, in six places, fifteen times each. Nine hundred and ninety recordings. So yes, somebody flushed that toilet quite a few times for science.\n\nThen a program learned to tell the sounds apart. First the easy version: it practises with recordings from the jeans, and it's tested with new recordings from the jeans. That worked very well. It listens in short pieces of half a second, and then takes a vote over the whole recording. With the vote, it was right in at least ninety-eight percent of the cases, wherever the phone was.\n\nBut that's not how it would be used. The easy way would be to train a program once, with clean recordings, and then people put it into all sorts of pockets.\n\nSo here's your guess. The program learns with the phone held in the open. Then the phone goes into a pocket. How often is it still right?\n\nIn about sixty to seventy percent of the cases, even with the vote. And that average hides something odd.\n\nSome sounds came through very well. The microwave, the printer, the toilet and the coffee grinder were still recognised nine times out of ten, or better. Others fell apart. The water tap and the water boiler went down to about ten percent, and the drill to five. The hot air gun wasn't recognised a single time.\n\nCloth changes the mix of high and low tones, and some sounds suffer from that far more than others. To the program, a hot air gun in a pocket was simply a different thing.\n\nThe fix turned out to be easy. Let the program practise in a pocket. Even if it was a different pocket from the one in the test, it was right about nine times out of ten. And if it practised with a mix of all the other places, say everything except the jeans, and then went into the jeans, it was back up to a hundred percent, with the vote.\n\nI find that the most useful result in the paper. The program didn't need to know the particular trousers. It seems that it only had to learn what \"through cloth\" sounds like. Even the rubbing of the pocket could be told apart from the sounds outside, as if it were just one more sound.\n\nNow, a hundred percent should always make you a bit suspicious. So what does it stand on?\n\nIt's a small and tidy world. There were eleven kinds of sound, and the program only ever had to choose between those. It was tried in two pairs of trousers, two jackets and one holster. The paper doesn't test two sounds at once, or somebody talking over them, or cloth that rubs while the grinder is running. It also doesn't say how the program would do with a coffee grinder it has never met. Yours may sound quite different from ours.\n\nAnd there's a catch in the comparison. In the pockets, the phone was about half a metre from the machine. For the clean recordings, it was only about twenty centimetres away. So some of that drop may come from the distance, and not from the cloth.\n\nIt's also a very short paper. Two pages. It asks one clear question, and answers it with a small experiment. I think that's a fine format, as long as nobody reads it as more than that.\n\nAnd there's something the paper doesn't mention at all. A phone that can hear the toilet flush through your trousers can hear a lot of other things too. In two pages about how to make a phone listen better, there's no sentence on who else might want to listen. Today, I'd want that sentence in there.\n\nBut the technical lesson holds up, and it goes beyond phones. If you want something to work in a messy place, let it practise in a messy place. A clean recording teaches it about a world where nobody lives.\n\nThe paper is called \"Can a Mobile Phone in a Pocket Reliably Recognize Ambient Sounds?\" Tobias Franke led the work. I wrote it with him, Paul Lukowicz and David Bannach, at the University of Passau. It came out in two thousand and nine, at the International Symposium on Wearable Computers. You'll find the link in the notes. Thanks for listening."}, "citation": {"@type": "ScholarlyArticle", "@id": "https://kaikunze.de/publications/#franke2009can", "name": "Can a Mobile Phone in a Pocket Reliably Recognize Ambient Sounds?", "url": "https://doi.org/10.1109/ISWC.2009.34", "sameAs": "https://doi.org/10.1109/ISWC.2009.34"}, "sameAs": "https://youtu.be/VuWfUN7s7yM"}</script>
