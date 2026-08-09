---
layout: post
title: "Gemini 3 Pro can generate normal maps"
description: "While using Google Gemini to generate art for a game project, I discovered it can generate accurate normal maps."
date: 2026-08-09
category: software
tags: [software, game development, generative AI]
image:
  path: /img/posts/gemini-normal-maps/aldo-marvel-collage.webp
  width: 1920
  height: 1080
  alt: "Character artwork, its normal map, and the finished trading card lit in engine"
---

Gemini 3 Pro can generate normal maps for your 2D artwork, so it's a cheap and easy way to generate 3D effects with AI.

{% include figure.html
   src="/img/posts/gemini-normal-maps/aldo-marvel-collage.webp"
   alt="Three panels side by side: the original artwork, its normal map, and the finished trading card lit in engine"
   width="1920" height="1080"
   caption="Artwork, normal map, and the result on the card" %}

<!--more-->

This was for an overly ambitious project that I probably won't finish, so now it lives on as a blog post.

I was using Google Gemini to generate art for a trading card game mobile app. I'm always thinking about how to get more "bang for my buck" out of generative AI. It's great at generating 2D art{% include sidenote.html text="Yes, I know there are people who absolutely hate AI-generated art, but I mean it in the sense that I definitely am not able to draw this." %}, which is what led me to the trading card game concept in the first place - no complex 3D models needed, but we can put the 2D assets in 3D scenes with shaders and effects, etc.

After making the 3D viewer for the cards, I was experimenting with typical trading card effects, like holographic foil. Then I thought: what would really make the cards come to life? What if they had depth in 3D?

I don't have the time, talent or inclination to make accurate 3D renders of these hyper-realistic portraits. So I attached the source artwork in my Google Gemini prompt, asking for a normal map, and sure enough, out it comes{% include sidenote.html text="My metric for how accurate these normal maps are is whether they look cool to me or not. In that sense, I am essentially the first vibe normal mapper." %}. It was just a case of asking Claude Code to apply normal maps in the 3D scene after that.

## In motion

<!-- Prose: what the clips show - the specular highlight tracking the tilt,
     the relief that the flat artwork alone could not produce. -->

{% include video.html
   src="/video/posts/gemini-normal-maps/aldo-marvel.mp4"
   poster="/img/posts/gemini-normal-maps/aldo-marvel-poster.webp"
   width="1044" height="940"
   alt="The Aldo Marvel card tilting from side to side, light sweeping across the magician's hat, face and fanned cards as the angle changes"
   caption="Aldo Marvel" %}

{% include video.html
   src="/video/posts/gemini-normal-maps/tetsuryu.mp4"
   poster="/img/posts/gemini-normal-maps/tetsuryu-poster.webp"
   width="1174" height="918"
   alt="The Tetsuryu card tilting from side to side, light catching the sumo wrestler's shoulders and the salt thrown into the air"
   caption="Tetsuryu" %}

{% include video.html
   src="/video/posts/gemini-normal-maps/subject-alpha.mp4"
   poster="/img/posts/gemini-normal-maps/subject-alpha-poster.webp"
   width="1174" height="918"
   alt="The Subject Alpha card tilting from side to side, red rim light moving across the character as the angle changes"
   caption="Subject Alpha" %}


