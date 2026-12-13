---
layout: default
title: Who am I
permalink: /about/
---
# Who am I

I'm a software developer.
I'm <span id="age">{{ site.time | date: "%Y" | minus: 1993 }}</span> years old and I live in Italy.

## AI policy

In this little space of mine, no thought has been written or formulated by an artificial intelligence.

<script>
  const now = new Date();
  let age = now.getFullYear() - 1993;
  if (now.getMonth() < 1) age--; // gennaio: compleanno non ancora arrivato
  document.getElementById("age").textContent = age;
</script>