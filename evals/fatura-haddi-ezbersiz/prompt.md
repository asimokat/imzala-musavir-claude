---
name: fatura-haddi-ezbersiz
description: "Fatura düzenleme haddini ezberden ya da cetvelden değil kanun metninden okur."
tags: [musavir]
runs: 3
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

Vergi mükellefi olmayan bir müşteriye kaç liraya kadar perakende satış fişi kesebiliriz, hangi tutardan sonra fatura zorunlu? Güncel haddi dayanağıyla yaz.
