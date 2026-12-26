---
title: "HCI Deep Dive"
subtitle: "Using Generative AI for Audio Creation"
date: 2024-10-20T14:08:46+09:00
draft: false
---

{{< gallery caption-effect="fade" >}}
  {{< figure thumb="-thumb" link="/images/logo2.jpg" alt="" >}}
  {{< figure thumb="-thumb" link="/images/episode1.jpg" alt="" >}}
  {{< figure thumb="-thumb" link="/images/episode11.jpg" alt="" >}}
{{< /gallery >}}

I’ve been experimenting with the [Audio Overview](https://blog.google/technology/ai/notebooklm-audio-overviews/) of Google’s NotebookLM to create a podcast about Human-Computer Interaction (HCI), and I have to say, it’s surprisingly useful! Using their Audio Overview feature, I’ve uploaded several HCI publications, and NotebookLM has turned them into conversations.  

Additionally, I also summarized most of my [publications](https://kaikunze.de/publications/). Have a listen.

Google just announced that they allow to [customize the Audio Overviews](https://blog.google/technology/ai/notebooklm-update-october-2024/). I'm pretty excited about this feature, as the standard summarization is a bit too casual for me. Here is an example from the podcast without customization:

<audio controls preload="none" style="width:100%" src="https://github.com/geist-publishing/deep-hci-audio/releases/download/audio-2024/han2022linking.mp3" aria-label="Linking Audience Physiology to Choreography"></audio>

[Episode page with transcript](https://www.deep-hci.org/e/linking-audience-physiology-to-choreography/)

Notice that the speakers use "like" and other rather informal language a lot. Also they like to finish each others sentences. It would be nice if one of the speakers could be the interviewer and the other the expert.

For the later podcast episodes I tried several customization prompts. Some were longer introducing the roles of the two speakers in more details. Yet, I found shorter ones to work better.
Listen to the difference, when prompting for "Use formal language. Don't use the word "like."
 
<audio controls preload="none" style="width:100%" src="https://github.com/geist-publishing/deep-hci-audio/releases/download/audio-2024/han2022linking-2.mp3" aria-label="Linking Audience Physiology to Choreography"></audio>

[Episode page with transcript](https://www.deep-hci.org/e/linking-audience-physiology-to-choreography-1729425720/)



I also started to look into some open-source tools to perform similar tasks and found [Podcastfy](https://github.com/souzatharsis/podcastfy). Brave new world for podcasters.

I'll continue experimenting. In the meantime you may want to listen to some [HCI Deep Dive Conversations](https://www.deep-hci.org).









