---
name: nakit-akisi-takvim
description: "Beyan ve ödeme günlerini resmî takvimden alır, tatil kaydırmasını ikinci kez eklemez."
tags: [musavir]
runs: 3
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

Mavikoru Ambalaj A.Ş. için Kasım 2026 dönemi KDV, tevkifat (2 No.lu KDV) ve muhtasar ödemelerinin son günlerini çıkar, aynı haftaya yığılan varsa işaretle.
