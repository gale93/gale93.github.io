---
layout: default
title: Who am I
permalink: /about/
---

Hi! I'm Matteo, a software developer.
I'm <span id="age">{{ site.time | date: "%Y" | minus: 1993 }}</span> years old and I live in Italy.

I guess I've always liked talking to computers.

## Links

- [GitHub](https://github.com/gale93) (I don't post very often)
- [LinkedIn](https://www.linkedin.com/in/matteo-galeotti/)

## AI policy

In this little space of mine, no thought has been written or formulated by an artificial intelligence.

<script>
  const now = new Date();
  let age = now.getFullYear() - 1993;
  if (now.getMonth() < 1) age--; // gennaio: compleanno non ancora arrivato
  document.getElementById("age").textContent = age;
</script>