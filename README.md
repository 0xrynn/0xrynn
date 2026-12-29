<div align="center">

<img src="banner.svg" width="100%" alt="0xrynn, Ryan Ananda Suryanto, security researcher" />

# Ryan Ananda Suryanto (0xrynn)

**Independent Security Researcher and Bug Bounty Hunter**

<a href="https://hackenproof.com/hackers/0xrynn">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&pause=1200&color=D11A1A&center=true&vCenter=true&width=680&lines=Web+%C2%B7+Smart+Contracts+%C2%B7+Android;Breaking+auth%2C+access+control+%26+business+logic;Whitehat+only.+Responsible+disclosure+always." alt="Bug bounty hunter: web, smart contracts, Android" />
</a>

<br/>

[![HackenProof](https://img.shields.io/badge/HackenProof-0xrynn-b00000?style=for-the-badge&labelColor=000000)](https://hackenproof.com/hackers/0xrynn)
[![HackerOne](https://img.shields.io/badge/HackerOne-0xrynn-8f0000?style=for-the-badge&logo=hackerone&logoColor=white&labelColor=000000)](https://hackerone.com/0xrynn)
[![Bugcrowd](https://img.shields.io/badge/Bugcrowd-0xrynn-700000?style=for-the-badge&logo=bugcrowd&logoColor=white&labelColor=000000)](https://bugcrowd.com/0xrynn)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0xrynn-520000?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=000000)](https://www.linkedin.com/in/0xrynn/)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,50:a30000,100:000000&height=3" width="100%" alt="" />

## `~$ whoami`

**Ryan Ananda Suryanto**, known as **0xrynn**, is an independent bug bounty security researcher focused on web applications, smart contracts (Move and Solidity), Android, and memory safety. Verified work and activity: [0xrynn on HackenProof](https://hackenproof.com/hackers/0xrynn).

```yaml
handle   : 0xrynn
name     : Ryan Ananda Suryanto
role     : Independent bug bounty security researcher
approach : Low-profile, technically versatile, methodical
focus    : [Web apps, Smart contracts, Android, Memory safety]
ethics   : Whitehat. In scope. Responsibly disclosed.
```

I find security flaws in real systems, prove they are exploitable, and report them so they get fixed.
I care less about noisy scanner output and more about **reproducible impact**: a clear root cause,
a working proof of concept, and a write-up a triager can verify in minutes.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,50:a30000,100:000000&height=3" width="100%" alt="" />

## 🎯 Research Areas

| Domain | What I look at |
|:---|:---|
| 🌐 **Web Applications** | Broken access control / IDOR, authentication & session handling, SSRF, business-logic flaws, weak cryptography |
| ⛓️ **Smart Contracts** | Move (Sui & Aptos) and Solidity: access control, logic errors, state-handling and invariant violations |
| 📱 **Mobile (Android)** | Insecure storage, exported components, traffic and API-trust analysis |
| 🧠 **Binary / Memory Safety** | Memory-corruption fundamentals and exploitation research |

## 🧭 How I Hunt

```mermaid
flowchart LR
    A["1. Map<br/>endpoints, roles, trust boundaries"] --> B["2. Question<br/>replay, swap ID, skip step"]
    B --> C["3. Prove<br/>minimal, safe PoC"]
    C --> D["4. Report<br/>root cause, impact, fix"]

    classDef s1 fill:#3a0000,stroke:#b00000,color:#ffffff
    classDef s2 fill:#6b0000,stroke:#b00000,color:#ffffff
    classDef s3 fill:#7a0000,stroke:#c41414,color:#ffffff
    classDef s4 fill:#8a0000,stroke:#d96a6a,color:#ffffff
    class A s1
    class B s2
    class C s3
    class D s4
```

**Bug classes I enjoy most**

- `IDOR / Broken Access Control`: object-level and function-level authorization gaps
- `Auth & Session`: token/nonce reuse, replayable handshakes, weak session binding
- `SSRF`: server-side request abuse and internal-reach impact
- `Crypto misuse`: unsalted hashes, predictable schemes, client-recoverable secrets
- `Smart-contract logic`: what the code *allows* vs. what the protocol *intends*

## 🛠️ Arsenal

<div align="center">

![Python](https://img.shields.io/badge/Python-8b0000?style=for-the-badge&logo=python&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-7d0000?style=for-the-badge&logo=solidity&logoColor=white)
![Move](https://img.shields.io/badge/Move%20(Sui)-6f0000?style=for-the-badge&logo=sui&logoColor=white)
![Aptos](https://img.shields.io/badge/Aptos-610000?style=for-the-badge&logo=aptos&logoColor=white)
![Android](https://img.shields.io/badge/Android-530000?style=for-the-badge&logo=android&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-450000?style=for-the-badge&logo=linux&logoColor=white)

</div>

## 🏴 Hunting Grounds

| Platform | Profile |
|:---|:---|
| **HackenProof** | [hackenproof.com/hackers/0xrynn](https://hackenproof.com/hackers/0xrynn) |
| **HackerOne** | [hackerone.com/0xrynn](https://hackerone.com/0xrynn) |
| **Bugcrowd** | [bugcrowd.com/0xrynn](https://bugcrowd.com/0xrynn) |
| **Intigriti** | [app.intigriti.com/profile/0xrynn](https://app.intigriti.com/profile/0xrynn) |
| **RedStorm** | [redstorm.io](https://www.redstorm.io/views/f0f3f9af6107be59a914a0569ca5382900df01e3d3b53dbce836ec14591306764f98) |

## 📂 Featured Project

### [🔍 Security-Log-Analyzer](https://github.com/0xrynn/Security-Log-Analyzer)

A lightweight Python tool that parses authentication logs to:

- detect repeated **failed login attempts** (brute-force indicators)
- summarize **per-IP activity**
- highlight **suspicious behavior** for quick triage

Built for learning and basic security monitoring: the defensive side of the same attacker mindset I use in research.

## 📈 Activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=0xrynn&hide_border=true&background=050000&ring=B00000&fire=D11A1A&currStreakLabel=D11A1A&sideLabels=D96A6A&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=B36B6B" alt="0xrynn GitHub contribution streak" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=0xrynn&bg_color=050000&color=d96a6a&line=b00000&point=ffffff&area=true&area_color=8b0000&hide_border=true" width="100%" alt="0xrynn GitHub activity graph" />

</div>

## 🤝 Principles

- ✅ **Only in-scope targets** and only within program rules
- ✅ **Minimal-impact PoCs**: prove the bug, never abuse it
- ✅ **No public disclosure** of unresolved or unauthorized findings
- ❌ No blackhat activity, ever

> *"Understand how it breaks, so it can be fixed."*

<div align="center">

![Profile views](https://komarev.com/ghpvc/?username=0xrynn&label=profile%20views&color=8a0000&style=for-the-badge)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,50:8a0000,100:000000&height=130&section=footer" width="100%" alt="" />

</div>
