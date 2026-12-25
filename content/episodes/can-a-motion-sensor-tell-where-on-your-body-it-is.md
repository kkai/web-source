---
title: "Can a motion sensor tell where on your body it is?"
description: "Can a motion sensor work out where on the body it is worn? Six people wore sensors on the wrist, head and chest and in a trouser pocket, and a program had to tell them apart from the way each person walks."
date: 2026-12-25T05:23:00+00:00
url: /podcast/can-a-motion-sensor-tell-where-on-your-body-it-is/
image: /audio/art/kunze2005recognizing-wide.jpg
---
<img src="/audio/art/kunze2005recognizing-wide.jpg" alt="Line drawing for the episode “Can a motion sensor tell where on your body it is?”" width="1200" height="675" style="width:100%;height:auto">

Can a motion sensor work out where on the body it is worn? Six people wore sensors on the wrist, head and chest and in a trouser pocket, and a program had to tell them apart from the way each person walks.

Second by second, the program was right about 94% of the time. When the seconds were put to a vote, it was right for all 124 stretches of walking. The episode covers why walking is the key, which places on the body get mixed up, and why the paper from 2005 calls this a first step.

<audio controls preload="none" style="width:100%" src="/audio/mp3s/kunze2005recognizing.mp3"></audio>

[Watch on YouTube](https://youtu.be/y4yKHsS9pJs) | [All episodes](/podcast/) | [MP3](/audio/mp3s/kunze2005recognizing.mp3)

## The paper

Kai Kunze, Paul Lukowicz, Holger Junker, Gerhard Tröster. 2005. Where am I: Recognizing On-Body Positions of Wearable Sensors. In Location- and Context-Awareness. Lecture Notes in Computer Science. Springer.\
[doi.org/10.1007/11426646_25](https://doi.org/10.1007/11426646_25) | [PDF](/papers/pdf/kunze2005recognizing.pdf) | [BibTeX](/papers/bib/kunze2005recognizing.bib)

## Chapters

- 0:00 The question
- 0:14 Four sensors on your body
- 1:02 Why the place matters
- 1:59 Wait until somebody walks
- 2:55 Your guess
- 3:19 Results: what gets mixed up
- 4:00 Why it's only a first step
- 4:51 When you're not walking
- 5:44 The paper and its authors

## Transcript

The narration is an AI copy of Kai Kunze's own voice. AI helped write the script from the full paper.

Can a motion sensor tell where on your body it is? This is Read Me a Paper. I'm Kai Kunze, you're hearing an AI copy of my voice, and today's paper is one of my older ones, from two thousand and five.

We're going to put four small blue boxes on you. One goes on your wrist, where you'd wear a watch. One is strapped to the side of your head, just above the eye, about where the arm of your glasses would be. One sits on your chest, in the place of a breast pocket. And the last one goes into your trouser pocket, on the left.

White cables run from the boxes to a unit that you carry with you, and that one sends everything on by radio. Then you spend about a quarter of an hour on normal office things. You write some emails. You walk down the corridor. You make coffee, and you clean up the kitchen. You give a short talk. You go up and down the stairs.

Somebody walks around with you and collects the data. And you do the whole thing three times.

The boxes measure acceleration, so they feel every push and every shake. At the time, a lot of researchers were using sensors like that to find out what a person is doing. It worked quite well, but there was a condition. The computer had to be told in advance where each sensor was. If you trained it with a sensor on the wrist and another on the thigh, and then swapped the two, it would get worse.

That's no problem in a lab. In real life, you'd rather use the things you already carry, such as a phone, a watch or a bunch of keys. But nobody carries them in a fixed place. The phone is in your trousers, or in your jacket, or in a backpack. Even a watch ends up in a pocket sometimes.

So the device would have to find out by itself. And it's useful to know anyway. If your glasses can tell that they're in a pocket, they know that you're not looking through them.

But how should a little box know that it's on a wrist? Different parts of the body move differently. Hands make bigger and faster movements than a head. The trouble is that this depends on what you're doing. If you're asleep, all four boxes feel more or less the same thing, which is nothing.

Our answer was to wait until you walk. Nearly everybody walks now and then during the day. And walking has such a clear rhythm that you can recognise it from any place on the body, even if you don't know yet which place it is.

So it goes in two steps. First, the program looks for stretches where you're walking. Then, second by second, it compares the movement with what it has learned about the wrist, the head, the chest and the trouser pocket. It makes a guess for every second. And at the end of the stretch, the guesses vote.

Before I tell you how well that worked, here's something to think about. Some places on the body are easy to mix up when you walk. If the program got it wrong, which of the four do you think it confused? The head, the chest, the wrist, the trouser pocket. Pick a pair. You can get up and walk a few steps, if that helps.

There were two pairs. The head got mixed up with the chest. And the wrist got mixed up with the trouser pocket.

The second pair may seem odd, until you look at yourself walking. The arm swings, and so does the leg. In the paper, we suspected that this was the reason, especially with people who swing their arms a lot.

It didn't happen often, though. Second by second, after some smoothing, the program was right about ninety-four percent of the time. And once the seconds were allowed to vote, it was right for every single stretch of walking. That was a hundred and twenty-four out of a hundred and twenty-four.

One hundred percent sounds like the end of the story. The paper itself calls it a first step, and I'd like to explain why.

Six people took part. The program was tested on each person separately, so it had already seen examples of how that person walks. We didn't test what it does with a stranger. The sensors were also firmly attached, at least the three that we could strap on. A phone that slides around in a loose jacket may be a harder case. We wrote at the time that this still had to be tested.

There were only four places, and they're far apart. We didn't try to tell apart two places close together, such as a trouser pocket and a holster on the belt. And the program could only choose between those four. We never put a sensor in a backpack to see what it would say.

Then there's the waiting. The box only finds out where it is while you walk. If you sit at your desk and move your phone from your trousers to your shirt, it won't notice until you get up again. The same goes for the few seconds when you take it out to reject a call.

We had an idea for that, but we hadn't tested it yet. The devices could talk to each other. If all the others say you're walking, and the one in your breast pocket disagrees, then something is probably happening to that one.

If you work with data from watches and phones, there's one small habit you can take from this paper. Before you ask what the person was doing, ask where the thing was. The same step looks different from a pocket and from the side of your head.

The paper is called "Where am I: Recognizing On-Body Positions of Wearable Sensors". I led this work, together with Paul Lukowicz, Holger Junker and Gerhard Tröster, in Hall in Tirol and at the ETH in Zurich. It was published in two thousand and five, in the proceedings called Location- and Context-Awareness. You'll find the link in the notes. Thank you for listening, and check your pockets.

<script type="application/ld+json">{"@context": "https://schema.org", "@type": "PodcastEpisode", "@id": "https://kaikunze.de/podcast/can-a-motion-sensor-tell-where-on-your-body-it-is/#episode", "url": "https://kaikunze.de/podcast/can-a-motion-sensor-tell-where-on-your-body-it-is/", "name": "Can a motion sensor tell where on your body it is?", "description": "Can a motion sensor work out where on the body it is worn? Six people wore sensors on the wrist, head and chest and in a trouser pocket, and a program had to tell them apart from the way each person walks.", "datePublished": "2026-12-25T05:23:00+00:00", "duration": "PT6M4S", "inLanguage": "en", "image": "https://kaikunze.de/audio/art/kunze2005recognizing.jpg", "author": {"@id": "https://kaikunze.de/#person"}, "partOfSeries": {"@type": "PodcastSeries", "name": "Read Me a Paper", "url": "https://kaikunze.de/podcast/", "webFeed": "https://kaikunze.de/audio/feed.xml"}, "associatedMedia": {"@type": "AudioObject", "contentUrl": "https://kaikunze.de/audio/mp3s/kunze2005recognizing.mp3", "encodingFormat": "audio/mpeg", "duration": "PT6M4S", "transcript": "Can a motion sensor tell where on your body it is? This is Read Me a Paper. I'm Kai Kunze, you're hearing an AI copy of my voice, and today's paper is one of my older ones, from two thousand and five.\n\nWe're going to put four small blue boxes on you. One goes on your wrist, where you'd wear a watch. One is strapped to the side of your head, just above the eye, about where the arm of your glasses would be. One sits on your chest, in the place of a breast pocket. And the last one goes into your trouser pocket, on the left.\n\nWhite cables run from the boxes to a unit that you carry with you, and that one sends everything on by radio. Then you spend about a quarter of an hour on normal office things. You write some emails. You walk down the corridor. You make coffee, and you clean up the kitchen. You give a short talk. You go up and down the stairs.\n\nSomebody walks around with you and collects the data. And you do the whole thing three times.\n\nThe boxes measure acceleration, so they feel every push and every shake. At the time, a lot of researchers were using sensors like that to find out what a person is doing. It worked quite well, but there was a condition. The computer had to be told in advance where each sensor was. If you trained it with a sensor on the wrist and another on the thigh, and then swapped the two, it would get worse.\n\nThat's no problem in a lab. In real life, you'd rather use the things you already carry, such as a phone, a watch or a bunch of keys. But nobody carries them in a fixed place. The phone is in your trousers, or in your jacket, or in a backpack. Even a watch ends up in a pocket sometimes.\n\nSo the device would have to find out by itself. And it's useful to know anyway. If your glasses can tell that they're in a pocket, they know that you're not looking through them.\n\nBut how should a little box know that it's on a wrist? Different parts of the body move differently. Hands make bigger and faster movements than a head. The trouble is that this depends on what you're doing. If you're asleep, all four boxes feel more or less the same thing, which is nothing.\n\nOur answer was to wait until you walk. Nearly everybody walks now and then during the day. And walking has such a clear rhythm that you can recognise it from any place on the body, even if you don't know yet which place it is.\n\nSo it goes in two steps. First, the program looks for stretches where you're walking. Then, second by second, it compares the movement with what it has learned about the wrist, the head, the chest and the trouser pocket. It makes a guess for every second. And at the end of the stretch, the guesses vote.\n\nBefore I tell you how well that worked, here's something to think about. Some places on the body are easy to mix up when you walk. If the program got it wrong, which of the four do you think it confused? The head, the chest, the wrist, the trouser pocket. Pick a pair. You can get up and walk a few steps, if that helps.\n\nThere were two pairs. The head got mixed up with the chest. And the wrist got mixed up with the trouser pocket.\n\nThe second pair may seem odd, until you look at yourself walking. The arm swings, and so does the leg. In the paper, we suspected that this was the reason, especially with people who swing their arms a lot.\n\nIt didn't happen often, though. Second by second, after some smoothing, the program was right about ninety-four percent of the time. And once the seconds were allowed to vote, it was right for every single stretch of walking. That was a hundred and twenty-four out of a hundred and twenty-four.\n\nOne hundred percent sounds like the end of the story. The paper itself calls it a first step, and I'd like to explain why.\n\nSix people took part. The program was tested on each person separately, so it had already seen examples of how that person walks. We didn't test what it does with a stranger. The sensors were also firmly attached, at least the three that we could strap on. A phone that slides around in a loose jacket may be a harder case. We wrote at the time that this still had to be tested.\n\nThere were only four places, and they're far apart. We didn't try to tell apart two places close together, such as a trouser pocket and a holster on the belt. And the program could only choose between those four. We never put a sensor in a backpack to see what it would say.\n\nThen there's the waiting. The box only finds out where it is while you walk. If you sit at your desk and move your phone from your trousers to your shirt, it won't notice until you get up again. The same goes for the few seconds when you take it out to reject a call.\n\nWe had an idea for that, but we hadn't tested it yet. The devices could talk to each other. If all the others say you're walking, and the one in your breast pocket disagrees, then something is probably happening to that one.\n\nIf you work with data from watches and phones, there's one small habit you can take from this paper. Before you ask what the person was doing, ask where the thing was. The same step looks different from a pocket and from the side of your head.\n\nThe paper is called \"Where am I: Recognizing On-Body Positions of Wearable Sensors\". I led this work, together with Paul Lukowicz, Holger Junker and Gerhard Tröster, in Hall in Tirol and at the ETH in Zurich. It was published in two thousand and five, in the proceedings called Location- and Context-Awareness. You'll find the link in the notes. Thank you for listening, and check your pockets."}, "citation": {"@type": "ScholarlyArticle", "@id": "https://kaikunze.de/publications/#kunze2005recognizing", "name": "Where am I: Recognizing On-Body Positions of Wearable Sensors", "url": "https://doi.org/10.1007/11426646_25", "sameAs": "https://doi.org/10.1007/11426646_25"}, "sameAs": "https://youtu.be/y4yKHsS9pJs"}</script>
