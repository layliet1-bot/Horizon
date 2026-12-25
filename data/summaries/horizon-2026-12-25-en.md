# Horizon Daily - 2026-12-25

> From 150 items, 9 important content pieces were selected

---

**Technology News**
1. [Calif Demonstrates Zero-Click iOS AirDrop Exploit Chain Using TLS Bug](#item-tech-news-1) ⭐️ 8.0/10
2. [Backdoor Discovered in Upstream Anacron Versions 2.3-46 Through 2.3-53](#item-tech-news-2) ⭐️ 8.0/10
3. [Arm Hackintosh Achieves Metal Driver Support for AMD RDNA3 GPUs](#item-tech-news-3) ⭐️ 7.0/10
4. [Dutch Court Orders Meta to Halt Sales of Smart Glasses](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI Reports Accelerated Model Gains and Nearly 3x Research Experiment Frequency](#item-tech-news-5) ⭐️ 7.0/10
6. [Trump Pledges to Sign Congressional Bill Restricting AI Chip Exports to China](#item-tech-news-6) ⭐️ 7.0/10
7. [Tencent Open-Sources Hy4.1 Flash MoE Model with Computer-Use Improvements](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [ASML to Lobby U.S. Congress Over New Chip Export Restrictions](#item-finance-news-1) ⭐️ 7.0/10
2. [Dreame Shelves 70-Billion-Yuan IPO and Cuts 10,000 Jobs Following Funding Crunch](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Calif Demonstrates Zero-Click iOS AirDrop Exploit Chain Using TLS Bug](https://calif.io/research/airdrop) ⭐️ 8.0/10

Security researchers at Calif detailed a five-stage zero-click exploit chain targeting iOS devices through AirDrop, demonstrating remote kernel code execution without user interaction. The attack uses a TLS vulnerability to impersonate the target device's owner, which causes AirDrop to accept and process an incoming malicious PDF payload automatically. By chaining the identity bypass with a document viewer exploit and an operating system sandbox escape, an attacker within wireless range can gain full device control.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Background」** AirDrop is designed to automatically accept transfers without user confirmation only when communicating with devices recognized as belonging to the same owner. The researchers bypassed this boundary using a TLS implementation flaw that tricked the target device into verifying the attacker's machine as its trusted owner before handing off the payload \[tool-1-1\].

**「Impact」** Apple addressed the foundational TLS impersonation vulnerability tracked as CVE-2026-114015, requiring users to install the latest platform updates to eliminate the automated ingress vector \[tool-2-1\] \[tool-2-2\].

**「Community Discussion」** Commenters emphasized that pairing file ingestion protocols with document parsing vulnerabilities remains a critical risk, observing that while Lockdown Mode halts automatic file downloads, the spoofed identity could still mislead users into approving malicious transfers.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li>AirDrop Me If You Can | Calif</li>
<li>Apple fixes CVE-2026-114015 linked to 0-click AirDrop chain on iOS 27.3 — The Factum</li>

</ul>
</details>

**Tags**: `#infosec`, `#ios`, `#vulnerability-research`, `#airdrop`, `#systems-security`

---

<a id="item-tech-news-2"></a>
### [Backdoor Discovered in Upstream Anacron Versions 2.3-46 Through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

A backdoor was uncovered in upstream releases of the Linux task scheduler anacron, spanning versions 2.3-46 through 2.3-53. The compromised versions were packaged into distributions including Ubuntu 26.10, Kali Linux, and Debian testing and unstable. Debian stable releases are unaffected, as Debian trixie remains on version 2.3-43.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a standard Linux system administration utility that schedules and runs periodic commands alongside standard cron daemons \[tool-1-2\]. It is primarily configured on desktop and laptop installations to execute scheduled jobs that were missed while the machine was suspended or powered down.

**「Community Discussion」** Commenters noted that the payload relies on reading files from \`/tmp\`, indicating a local privilege escalation vector that requires an existing ability to stage files on disk. Participants also raised concerns over code-review hygiene, questioning how a large, unnecessary modification was merged into a long-stable legacy utility.

<details><summary>References</summary>
<ul>
<li><a href="https://man7.org/linux/man-pages/man8/anacron.8.html">anacron (8) - Linux manual page</a></li>

</ul>
</details>

**Tags**: `#security`, `#open source`, `#supply chain security`, `#linux`

---

<a id="item-tech-news-3"></a>
### [Arm Hackintosh Achieves Metal Driver Support for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling demonstrated a functional Arm-based Hackintosh build running macOS on a System76 Thelio Astra desktop paired with AMD RDNA3 graphics cards. The setup achieves hardware-accelerated graphics using an independent Metal driver developed for AMD GPUs on non-Apple Arm hardware. This demonstration establishes that macOS can run on commodity 64-bit Arm platforms while leveraging external discrete GPUs beyond Apple's integrated silicon.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** Hackintosh builds were traditionally restricted to x86 Intel hardware, and Apple's transition to proprietary Apple Silicon led many to anticipate the end of running macOS on third-party systems. Recent community efforts have pushed the boundaries of running macOS on alternative Arm boards and enabling discrete AMD GPU acceleration within non-standard environments \[tool-1-1\], \[tool-1-2\].

**「Impact」** Early compute testing showed that adding a discrete AMD GPU to the Thelio Astra allowed it to outperform Apple's M4 Pro in raw Metal compute workloads \[tool-2-1\].

**「Community Discussion」** Commenters expressed surprise that Hackintosh development has survived Apple's phaseout of Intel support, while one developer recommended validating the new driver against the \`metal2vulkan\` conformance suite because Apple provides no formal specifications for third-party Metal driver development.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD ... - Jeff Geerling</a></li>
<li><a href="https://www.youtube.com/watch?v=0pWoH1fNruA">The Hackintosh is BACK (and it&#x27;s on Arm) - YouTube</a></li>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA 3 GPUs</a></li>

</ul>
</details>

**Tags**: `#hackintosh`, `#arm`, `#gpu-drivers`, `#metal`, `#hardware`

---

<a id="item-tech-news-4"></a>
### [Dutch Court Orders Meta to Halt Sales of Smart Glasses](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to immediately halt the sale of its smart glasses in the Netherlands over privacy concerns regarding recording in public spaces. The court found that ordinary bystanders cannot readily distinguish camera-equipped smart glasses from regular eyewear, forcing the public to actively search for small LED indicators to know if they are being filmed. The ruling also forbids Meta from collecting and processing recordings of individuals in the country without legal consent.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** Meta sells camera-equipped smart glasses featuring built-in LED recording lights to signal when photo or video capture is active \[tool-1-1, tool-1-3\]. Privacy regulators and advocates across Europe have scrutinized the form factor over whether small visual indicators provide sufficient transparency under EU data protection standards \[tool-1-2, tool-1-3\].

**「Impact」** In addition to pulling the hardware from Dutch retail channels, the ruling prohibits Meta from using video recordings of Dutch residents to train its AI models \[tool-2-1\].

**「Community Discussion」** Commenters debated whether smart glasses warrant stricter scrutiny than fixed storefront CCTV or smartphones, pointing out that Dutch law already criminalizes covert public recording. Others endorsed the ruling, arguing that everyday eyewear creates an unreasonable burden for bystanders who must scrutinize strangers' frames for tiny indicator lights.

<details><summary>References</summary>
<ul>
<li>Meta ordered to halt sales of smart glasses in the Netherlands | Reuters</li>
<li>Dutch court bans sales of Meta glasses in the Netherlands over privacy concerns</li>
<li>Dutch court bans sales of Meta glasses in the Netherlands, citing privacy concerns - ABC News</li>
<li><a href="https://www.bbc.com/news/articles/cqdrrd642v36o">Sale of Meta smart glasses banned in Netherlands</a></li>

</ul>
</details>

**Tags**: `#smart glasses`, `#meta`, `#privacy`, `#wearables`, `#tech regulation`

---

<a id="item-tech-news-5"></a>
### [OpenAI Reports Accelerated Model Gains and Nearly 3x Research Experiment Frequency](https://openai.com/index/research-acceleration-jagged-frontier/) ⭐️ 7.0/10

In an update to its AI research acceleration findings, OpenAI reported that its internal capability index \(OpenAI ECI\) gained 22 points in 2026, compared to an approximately 9-point increase in 2025 across recent releases and seven unreleased internal models. Although researchers expanded their adoption of agentic tools, capability gains remained uneven across different research domains. Over the four-week period ending November 24, researchers sustained an experimental frequency 2.83 times higher than the 2025 baseline, even as estimated API spending declined by 44% alongside a modest 3% rise in blended token usage.

telegram · xhqcankao · Dec 24, 12:33

**「Background」** OpenAI monitors leading indicators under its "jagged frontier" framework to evaluate how coding agents alter development cycles and to measure differential progress between capability and safety research. Earlier internal evaluations documented model success rates on research tasks requiring two to four hours of human effort climbing from 23% in March 2026 to 46% by October 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/research-acceleration-jagged-frontier/">Research acceleration : The jagged frontier | OpenAI</a></li>
<li><a href="https://dotsbot.co/news/openai-research-acceleration-jagged-frontier">OpenAI report: 46% success on 2 to 4 hour research tasks | DotsBot</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#OpenAI`, `#AI benchmarks`, `#agentic workflows`

---

<a id="item-tech-news-6"></a>
### [Trump Pledges to Sign Congressional Bill Restricting AI Chip Exports to China](https://www.theguardian.com/us-news/2026/dec/24/trump-china-chip-crackdown-cuba-military) ⭐️ 7.0/10

US President Donald Trump announced he will sign into law a congressional bill restricting China's access to sensitive American semiconductor technology, artificial intelligence chips, and fabrication equipment. Passed unanimously by Congress, the legislation requires companies to track hardware shipments to prevent smuggling and calls on international allies to restrict sales of relevant manufacturing machinery. China's Foreign Ministry stated it will take resolute measures to defend its interests against export controls, while the European Commission confirmed it is coordinating with member states to evaluate the measure.

telegram · xhqcankao · Dec 25, 01:55

**「Background」** Advanced semiconductors have become a focal point of US-China trade and technology disputes due to their critical role in powering artificial intelligence systems and defense capabilities \[tool-1-2\]. The legislative package follows earlier debates within the US executive branch over the scope of export controls on advanced AI accelerators and chipmaking tools \[tool-1-1, tool-1-3\].

**「Impact」** Hardware vendors and distributors face mandatory tracking obligations designed to monitor the distribution chain of AI processors and prevent illicit third-party diversion into Chinese markets.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/24/trump-china-chip-crackdown-cuba-military">Trump says he will approve crackdown on Chinese ... | The Guardian</a></li>
<li><a href="https://www.bbc.com/news/articles/cwr55m6j35r9o">US and China agree to extend trade truce by six months</a></li>
<li><a href="https://www.indiatoday.in/world/story/trumps-china-chip-crackdown-stuck-as-lutnick-resists-export-curbs-report-3037095-2026-11-12">Trump &#x27;s China chip crackdown stuck as Lutnick resists... - India Today</a></li>

</ul>
</details>

**Tags**: `#AI Chips`, `#Semiconductors`, `#Hardware Policy`, `#Export Controls`

---

<a id="item-tech-news-7"></a>
### [Tencent Open-Sources Hy4.1 Flash MoE Model with Computer-Use Improvements](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent has open-sourced Hy4.1 flash, a multimodal mixture-of-experts model containing 220 billion total parameters with 12 billion active per token, released on Hugging Face. The model supports multimodal inputs across a 1-million-token context window and targets office tasks, frontend development, and desktop agent execution. Tencent reports a 74.9% task success rate on the OSWorld 2.1 benchmark, representing a 6.8 percentage point improvement over Hy4 flash at identical pricing.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** Tencent launched Hy4.1 flash roughly a month after its predecessor to address user feedback surrounding high-frequency productivity and coding workloads \[tool-2-2\]. The model's 220-billion-parameter architecture includes approximately 64 billion Engram parameters designed to keep per-token inference activation down to 12 billion \[tool-2-3\].

**「Impact」** Developers building GUI automation and desktop agents can adopt an open-weight model with improved OSWorld navigation capabilities without incurring higher API costs or heavier active runtime parameter footprints than the previous generation.

<details><summary>References</summary>
<ul>
<li>腾讯混元发布并开源 Hy4.1 flash，瞄准高频生产力任务_央广网</li>
<li>腾讯开源 Hy4.1 flash，混元系列迄今性价比最高的多模态模型 · 开源</li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#open source`, `#large language models`, `#mixture of experts`

---

## Financial News

<a id="item-finance-news-1"></a>
### [ASML to Lobby U.S. Congress Over New Chip Export Restrictions](https://www.cnbc.com/2026/12/23/asml-ai-chip-export-bill-china.html) ⭐️ 7.0/10

Dutch chip-equipment maker ASML plans to lobby the U.S. Congress to ease restrictions under the newly passed MATCH Act, aiming to preserve case-by-case export licensing and protect its ability to service lithography machines in China valued at up to $100 million each. ASML warned that halting on-site maintenance could risk proprietary technology leaks and accelerate China's development of domestic alternatives.

telegram · xhqcankao · Dec 24, 04:32

**「Background」** The bipartisan MATCH Act expands U.S. export controls to deep ultraviolet lithography systems—specialized light-printing tools used to fabricate microchips—and seeks to prohibit both tool sales and ongoing maintenance to Chinese semiconductor manufacturers.

**「Impact」** A complete ban on servicing would jeopardize the operation of installed chip manufacturing lines at major Chinese fabricators while threatening ASML's recurring maintenance revenue in its largest regional market.

<details><summary>References</summary>
<ul>
<li><a href="https://algeriatech.news/match-act-semiconductor-export-controls-asml-china-2026/">MATCH Act : Chip Export Controls Reshape AI Supply Chain</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#ASML`, `#export controls`, `#US-China tech rivalry`, `#trade policy`

---

<a id="item-finance-news-2"></a>
### [Dreame Shelves 70-Billion-Yuan IPO and Cuts 10,000 Jobs Following Funding Crunch](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Chinese smart-hardware unicorn Dreame has shelved its planned 2027 Hong Kong initial public offering—previously targeting a 70 billion yuan valuation—and cut roughly 10,000 jobs in four months, shrinking its workforce to 13,000. The retrenchment follows a tightening in local government financing that triggered creditor demands and forced the company to shutter satellite, electric-vehicle, and aviation ventures.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Dreame's rapid expansion was heavily leveraged on municipal funding, with Chinese local governments pledging 14.2 billion yuan across 23 investment funds linked to its venture arm, Sky Factory, to back more than 80 startups.

**「Impact」** Chinese e-commerce giant JD.com announced a capital injection into Dreame to help stabilize the appliance maker's finances and restore its operational continuity.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261222A0E8VT00">刘强 东 为何救 俞 浩 于水火？_ 腾讯新闻</a></li>

</ul>
</details>

**Tags**: `#Dreame`, `#Corporate Finance`, `#Venture Capital`, `#JD.com`, `#IPOs`

---

