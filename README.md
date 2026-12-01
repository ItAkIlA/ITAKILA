<!-- ItAkIlA // offensive security profile // cyber violet -->

<div align="center">
  <img src="./itakila-3d-banner.svg" alt="ItAkIlA — offensive security operator — 3D isometric banner" width="100%" />
</div>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=700&amp;size=21&amp;duration=3200&amp;pause=900&amp;color=A78BFA&amp;center=true&amp;vCenter=true&amp;width=760&amp;lines=Red+team+mindset%3A+break+it+before+they+build+it;Find+the+flaw.+Prove+the+impact.+Report+it.+Fix+it.;Web+exploits+%C2%B7+AI+red+teaming+%C2%B7+OSINT+%C2%B7+CTF" alt="typing" />
</div>

<div align="center">
  <a href="https://github.com/ItAkIlA"><img src="https://img.shields.io/badge/GitHub-%40ItAkIlA-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub"/></a>
  <img src="https://komarev.com/ghpvc/?username=ItAkIlA&amp;label=PROFILE+VIEWS&amp;color=a78bfa&amp;style=for-the-badge" alt="Profile views"/>
  <img src="https://img.shields.io/github/followers/ItAkIlA?style=for-the-badge&amp;color=a78bfa&amp;labelColor=0d1117&amp;label=FOLLOWERS" alt="Followers"/>
</div>

---

## // whoami

> **Offensive security operator based in Morocco.** I break systems on purpose — inside authorized spaces only — so the people who build them can see exactly where they fail.

Penetration testing and CTF challenges are my daily driver: recon, exploitation, post-exploitation, then a clean professional report. Web vulnerabilities are home turf — SQLi, SSRF, XXE, path traversal, OS command injection, auth bypass — and I am now pushing the same offensive discipline into **AI systems**, red teaming LLM-integrated applications with a framework mapped to the OWASP Top 10 for LLM Applications.

**Current missions**

- **Penetration Testing &amp; Cyber Security Internship — Hacktify Cyber Security (HCS)** → reports in [`hcs-report`](https://github.com/ItAkIlA/hcs-report)
- Building **LRTF**, a modular LLM red team framework → [`llm-redteam-framework`](https://github.com/ItAkIlA/llm-redteam-framework)
- Cooking [`chainsheild.ma`](https://github.com/ItAkIlA/chainsheild.ma) — TypeScript project in progress

---

## // arsenal

| Domain | Tools &amp; tech |
| --- | --- |
| Recon &amp; OSINT | `Nmap` · `httpx` · `ffuf` · `Nuclei` · `Puppeteer` JS analysis · GitHub dorking · `theHarvester` |
| Web exploitation | `Burp Suite` · `sqlmap` · custom payloads |
| Post-exploitation | `Metasploit` · `netcat` · `Hydra` |
| AI red teaming | `LRTF` · prompt injection · jailbreaks · canary-based evidence |
| Defense-aware | `Wireshark` · `Cowrie` honeypot · phishing-link detection |
| Code | `Python` · `Bash` · `TypeScript` · `JavaScript` · `SQL` |

---

## // operations — featured builds

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/ItAkIlA/llm-redteam-framework"><img src="https://github-readme-stats.vercel.app/api/pin/?username=ItAkIlA&amp;repo=llm-redteam-framework&amp;theme=radical&amp;hide_border=true" alt="llm-redteam-framework"/></a>
    </td>
    <td width="50%">
      <a href="https://github.com/ItAkIlA/SQL-Injection-Labs"><img src="https://github-readme-stats.vercel.app/api/pin/?username=ItAkIlA&amp;repo=SQL-Injection-Labs&amp;theme=radical&amp;hide_border=true" alt="SQL-Injection-Labs"/></a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/ItAkIlA/recon_osint"><img src="https://github-readme-stats.vercel.app/api/pin/?username=ItAkIlA&amp;repo=recon_osint&amp;theme=radical&amp;hide_border=true" alt="recon_osint"/></a>
    </td>
    <td width="50%">
      <a href="https://github.com/ItAkIlA/honeypot-ssh-cowrie"><img src="https://github-readme-stats.vercel.app/api/pin/?username=ItAkIlA&amp;repo=honeypot-ssh-cowrie&amp;theme=radical&amp;hide_border=true" alt="honeypot-ssh-cowrie"/></a>
    </td>
  </tr>
</table>

---

## // exploit series — web vulnerability labs

| # | Vector | Lab |
| --- | --- | --- |
| 01 | SQL Injection | [`SQL-Injection-Labs`](https://github.com/ItAkIlA/SQL-Injection-Labs) |
| 02 | OS Command Injection | [`OS-command-injection`](https://github.com/ItAkIlA/OS-command-injection) |
| 03 | SSRF | [`ssrf`](https://github.com/ItAkIlA/ssrf) |
| 04 | XXE | [`xxe`](https://github.com/ItAkIlA/xxe) |
| 05 | Path Traversal | [`path-traversal`](https://github.com/ItAkIlA/path-traversal) |
| 06 | Authentication bypass | [`AUTHENTICATION`](https://github.com/ItAkIlA/AUTHENTICATION) |
| 07 | CORS misconfiguration | [`testingcors`](https://github.com/ItAkIlA/testingcors) |
| 08 | Vuln notes &amp; bug hunting | [`vulnerabilities-notes`](https://github.com/ItAkIlA/vulnerabilities-notes) · [`bugX`](https://github.com/ItAkIlA/bugX) |

---

## // ai red team &amp; osint

**[`llm-redteam-framework` (LRTF)](https://github.com/ItAkIlA/llm-redteam-framework)** — modular, authorized adversarial testing for LLM-integrated applications. Probe campaigns defined in YAML, executed against Ollama / OpenAI-compatible endpoints, classified with deterministic canary-token detectors, reported in JSON / Markdown / HTML with CI gating (`--fail-on high`). Attack modules mapped to the OWASP Top 10 for LLM Applications (2025): prompt injection, system prompt extraction, sensitive data leakage, excessive agency, jailbreaks. 129 tests, 96% coverage, MIT licensed.

**[`recon_osint` — Ultimate Recon](https://github.com/ItAkIlA/recon_osint)** — automated OSINT/recon pipeline for web applications: remote JS download and endpoint extraction, sensitive keyword and secret detection (JWT, API keys, AWS keys), GitHub dorking for public leaks, ffuf fuzzing, Nuclei vulnerability scanning (SSRF, LFI), Burp Suite export, full Markdown report.

**[`cybersec-maroc-osint`](https://github.com/ItAkIlA/cybersec-maroc-osint)** — OSINT tooling focused on the Moroccan cyber landscape.

**[`phishing-link-detector-cli`](https://github.com/ItAkIlA/phishing-link-detector-cli)** · **[`scan-master`](https://github.com/ItAkIlA/scan-master)** — small offensive and defensive utilities built along the way.

---

## // field record

- **Hacktify Cyber Security (HCS)** — Penetration Testing &amp; Cyber Security Internship: vulnerability assessments, exploits, CTF solutions and hardening recommendations → [`hcs-report`](https://github.com/ItAkIlA/hcs-report)
- **chainsheild.ma** — TypeScript venture under construction → [`chainsheild.ma`](https://github.com/ItAkIlA/chainsheild.ma)

---

## // 3d contribution model

<div align="center">
  <img src="./profile-3d-contrib/profile-night-rainbow.svg" alt="ItAkIlA — 3D contribution model" width="100%" />
  <br/>
  <sub>Auto-generated daily by GitHub Actions — my contribution history as a 3D city.</sub>
</div>

---

## // stats

<table>
  <tr>
    <td width="50%">
      <img src="https://github-readme-stats.vercel.app/api?username=ItAkIlA&amp;show_icons=true&amp;theme=radical&amp;hide_border=true&amp;include_all_commits=true" alt="GitHub stats"/>
    </td>
    <td width="50%">
      <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ItAkIlA&amp;layout=compact&amp;theme=radical&amp;hide_border=true" alt="Top languages"/>
    </td>
  </tr>
</table>

---

<div align="center">

**Open to red team collaborations, CTF teams and pentest opportunities.**

Based in Morocco · Reach me on GitHub: [@ItAkIlA](https://github.com/ItAkIlA)

*The quieter you become, the more you can hear.*

</div>
