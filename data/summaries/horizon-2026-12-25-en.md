# Horizon Daily - 2026-12-25

> From 167 items, 13 important content pieces were selected

---

**Technology News**
1. [Calif Details Zero-Click AirDrop Exploit Chain Originating from TLS Flaw](#item-tech-news-1) ⭐️ 8.0/10
2. [Backdoor in Upstream Anacron Enables Local Privilege Escalation in Linux Distributions](#item-tech-news-2) ⭐️ 8.0/10
3. [Arm Hackintosh Runs on System76 Hardware with Custom AMD Metal Driver](#item-tech-news-3) ⭐️ 7.0/10
4. [Dutch Court Orders Meta to Halt Smart Glasses Sales Over Privacy Concerns](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI Reports Accelerated Model Gains and 2.8x Research Experiment Velocity](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic Procured Over 850 Tons of East Asian Books for AI Training](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI Adds Text-to-Sound Generation to ChatGPT and Codex for Paid Tiers](#item-tech-news-7) ⭐️ 7.0/10
8. [Tencent Open-Sources Hy4.1 Flash MoE Model for Computer Automation](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [U.S. and China Extend Trade Truce for Six Months](#item-finance-news-1) ⭐️ 8.0/10
2. [Trump Pledges to Sign Stricter AI Chip Export Controls into Law](#item-finance-news-2) ⭐️ 8.0/10
3. [Tokyo Core Inflation Reaches 18-Month High](#item-finance-news-3) ⭐️ 7.0/10
4. [ASML to Lobby US Congress Over China Chip Equipment Restrictions](#item-finance-news-4) ⭐️ 7.0/10
5. [Dreame Shelves IPO and Cuts 10,000 Jobs Ahead of JD.com Bailout](#item-finance-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Calif Details Zero-Click AirDrop Exploit Chain Originating from TLS Flaw](https://calif.io/research/airdrop) ⭐️ 8.0/10

Security research group Calif demonstrated a complete zero-click remote exploit chain against Apple AirDrop that begins with a vulnerability during mutual TLS negotiation. The attack compromises target devices over local wireless ranges without requiring user interaction or file acceptance. Alongside the zero-click chain, the researchers demonstrated an attack variant that uses stolen device credentials to impersonate trusted contacts.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「AirDrop Architecture」** AirDrop executes local file sharing through a multi-step sequence consisting of device discovery, mutual TLS connection establishment, user transfer authorization, and payload upload over Wi-Fi and Bluetooth links \[tool-1-1\]. Apple addressed the vulnerability underpinning this attack chain under CVE-2026-114015 in an iOS update \[tool-2-2\].

**「Parser Risks and Mitigation」** Commenters focused on the severe risk created by pairing transport-level AirDrop vulnerabilities with downstream parser bugs, such as PDF rendering flaws, to bypass device sandboxes. Users also noted that while enabling Lockdown Mode halts automatic ingestion by requiring explicit approval, the spoofed sender identities still appear convincing on the prompt.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0-click AirDrop chain from a TLS bug, plus a second attack using...</a></li>
<li>Apple fixes CVE-2026-114015 linked to 0-click AirDrop chain on iOS 27.3 — The Factum</li>

</ul>
</details>

**Tags**: `#security`, `#ios`, `#airdrop`, `#vulnerabilities`, `#cryptography`

---

<a id="item-tech-news-2"></a>
### [Backdoor in Upstream Anacron Enables Local Privilege Escalation in Linux Distributions](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

A backdoor discovered in upstream anacron versions 2.3-46 through 2.3-53 introduces a local privilege escalation mechanism on affected Linux systems. The vulnerability impacts distributions that packaged the compromised upstream releases, including Ubuntu 26.10, Kali Linux, and Debian testing. Debian stable releases remain unaffected because they ship older package versions prior to 2.3-46.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a traditional task scheduler used on Linux desktop and laptop systems to run periodic jobs without requiring continuous uptime. The disclosed backdoor, integrated into upstream anacron in December 2025, allows an attacker to run a 4KB payload matching a hardcoded SHA-256 hash with root privileges.

**「Community Discussion」** Commenters noted that triggering the backdoor requires local write access to \`/tmp\` to place the payload, prompting discussion over why attackers targeted anacron given its primary footprint on desktop and laptop machines rather than servers. Users also confirmed that Ubuntu 26.10 desktop installs the affected package by default and shared file header patterns to identify whether the malicious payload had already run.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#linux`, `#open-source`, `#supply-chain-security`

---

<a id="item-tech-news-3"></a>
### [Arm Hackintosh Runs on System76 Hardware with Custom AMD Metal Driver](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling demonstrated macOS running on third-party Arm hardware paired with a custom Metal driver for discrete AMD GPUs. The experimental setup runs on a System76 Thelio Astra desktop featuring an Ampere Altra processor and discrete graphics cards, including RDNA3-based hardware like the Radeon Pro W7700. Through a custom driver project named Windfall, the workstation achieved functional native Metal GPU compute acceleration on non-Apple Arm silicon.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** Apple's transition to Apple silicon ended discrete GPU support on modern Macs and cast doubt on the future of Hackintosh builds once x86 support is phased out. Workstation-grade Arm platforms such as the System76 Thelio Astra offer standard PCIe slots, giving developers a hardware target to experiment with PCIe-attached AMD GPUs under macOS \[tool-1-1, tool-1-3\].

**「Community Discussion」** Participants expressed surprise at seeing Hackintosh efforts survive the transition to Arm, having assumed Apple's proprietary silicon and the phaseout of Intel support would eliminate third-party builds entirely. Commenters also pointed out that writing Metal drivers is particularly challenging due to Apple's lack of public driver specifications, recommending third-party conformance suites like metal2vulkan to validate compatibility.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD ... - Jeff Geerling</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**Tags**: `#hackintosh`, `#arm-architecture`, `#gpu-drivers`, `#metal-api`, `#hardware-hacking`

---

<a id="item-tech-news-4"></a>
### [Dutch Court Orders Meta to Halt Smart Glasses Sales Over Privacy Concerns](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to halt sales of its smart glasses in the Netherlands over bystander surveillance and privacy concerns. The ruling determined that camera-equipped eyewear imposes an unfair burden on the public, as bystanders cannot easily distinguish them from regular glasses or detect whether an LED indicates active recording. The decision directly stops local sales of the hardware due to the risk of large-scale, non-consensual filming in public spaces.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** The ruling stems from a November 2026 legal challenge brought by Dutch consumer and digital rights groups seeking an injunction against sales of Meta's AI-enabled eyewear \[tool-1-3\]. Under European data protection laws, including the GDPR, unauthorized surveillance and covert recording face stringent restrictions, which the court found were violated by the glasses' recording capabilities \[tool-1-1, tool-1-2\].

**「Community Discussion」** Readers debated the consistency of the ruling, with some noting that Dutch criminal law already prohibits covert public filming while questioning why smart glasses face stricter scrutiny than storefront CCTV or smartphone cameras. Others agreed with the court, emphasizing that ordinary citizens should not be forced to examine passersby's frames to confirm whether recording lights are active.

<details><summary>References</summary>
<ul>
<li><a href="https://www.yahoo.com/news/world/articles/dutch-court-orders-meta-pull-155929967.html?fr=sycsrp_catchall">Dutch Court Orders Meta to Pull Smart Glasses From Sale in ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal ...</a></li>
<li><a href="https://www.reuters.com/legal/government/dutch-groups-ask-court-halt-meta-smart-glasses-sales-over-privacy-concerns-2026-11-26/">Dutch groups ask court to halt Meta smart glasses sales over ...</a></li>

</ul>
</details>

**Tags**: `#smart glasses`, `#privacy`, `#meta`, `#hardware regulation`, `#wearables`

---

<a id="item-tech-news-5"></a>
### [OpenAI Reports Accelerated Model Gains and 2.8x Research Experiment Velocity](https://openai.com/index/research-acceleration-jagged-frontier/) ⭐️ 7.0/10

OpenAI updated its research acceleration findings, reporting that its internal capability metric \(ECI\) rose by 22 points in 2026 after a roughly 9-point increase in 2025, evaluated across its latest public models and seven unreleased internal systems. Although researchers expanded their adoption of agentic AI workflows, capability gains varied significantly across different research domains. In the four weeks ending November 24, researcher API cost estimates for agentic tools declined 44% while blended token usage edged up 3%, with internal scientific experiment velocity holding at 2.83 times the 2025 baseline.

telegram · xhqcankao · Dec 24, 12:33

**「Background」** OpenAI began publishing internal research acceleration metrics earlier in 2026 to evaluate how coding agents alter experiment frequency, task complexity, and AI development lifecycles within its own teams \[tool-1-1, tool-1-2\]. The initiative aims to provide empirical observations of recursive self-improvement dynamics to inform AI governance and safety evaluations \[tool-1-1\].

**「Impact」** The metrics establish that engineering teams can sustain nearly triple their baseline experimental throughput despite a 44% decline in estimated agent API spending, offering concrete operational data for organizations modeling the economics of agent-driven frontier R&amp;D.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/research-acceleration-jagged-frontier/">Research acceleration: The jagged frontier - OpenAI</a></li>
<li><a href="https://openai.com/index/research-acceleration-view-inside-openai/">Research acceleration: The view inside OpenAI</a></li>

</ul>
</details>

**Tags**: `#Artificial Intelligence`, `#OpenAI`, `#AI Research`, `#Machine Learning`

---

<a id="item-tech-news-6"></a>
### [Anthropic Procured Over 850 Tons of East Asian Books for AI Training](https://api3.cls.cn/share/article/2572036?sv=8.5.9) ⭐️ 7.0/10

Shipping records and court documents reveal that Anthropic's "Project Panama" book procurement initiative acquired more than 850 tons of physical books from South Korea, Japan, and Taiwan through local procurement partners. Upon arrival in the United States, the books underwent destructive scanning—cutting away the spines and digitizing the pages for AI model training before destroying the physical paper. The consignments included 563.14 tons across 16 batches from Taiwan's United Distribution Co. since November 2024, 165.69 tons \(around 414,000 volumes\) from South Korea's Woongjin Booxen, and 122.16 tons across eight batches from Japan's Nippan IPS.

telegram · xhqcankao · Dec 25, 02:25

**「Background」** The existence of Project Panama emerged through unsealed filings in a class-action copyright lawsuit brought by authors alleging Anthropic used their works without authorization to train AI models \[tool-1-1, tool-1-2\]. The disclosed internal records detailed the company's systematic initiative to acquire bulk physical books, particularly less common titles, and destructively scan them into digital formats \[tool-1-3\].

**「Impact」** The mass digitizing strategy became a key test of US copyright law, leading a federal district judge to rule that converting lawfully purchased print copies into digital text for internal training libraries constitutes fair use \[tool-2-1, tool-2-3\].

<details><summary>References</summary>
<ul>
<li>Project Panama - Wikipedia</li>
<li>Project Panama: How Anthropic secretly destroyed millions of books to train its AI | Euronews</li>
<li>Are AI companies scanning and destroying millions of books, including rare titles? | Snopes.com</li>
<li><a href="https://www.latimes.com/entertainment-arts/story/2025-06-25/anthropic-copyrighted-books-ai-fair-use">Copyrighted books are fair use for AI training, judge rules ...</a></li>
<li><a href="https://www.goodwinlaw.com/en/insights/publications/2025/06/alerts-practices-aiml-district-court-issues-ai-fair-use-decision">District Court Issues AI Fair Use Decision: Using Copyrighted ...</a></li>

</ul>
</details>

**Tags**: `#anthropic`, `#artificial intelligence`, `#training data`, `#machine learning`, `#tech industry`

---

<a id="item-tech-news-7"></a>
### [OpenAI Adds Text-to-Sound Generation to ChatGPT and Codex for Paid Tiers](https://deploymentsafety.openai.com/sound) ⭐️ 7.0/10

OpenAI has introduced a native sound generation feature to ChatGPT and Codex for paid users on the Go tier and above, powered by a newly trained text-to-audio model. The system can synthesize sound effects, ambient noise, instrumental music, and speech from text prompts, though it cannot edit pre-existing audio recordings. To address safety risks, the system applies two-stage moderation—recording its lowest overall catch rates on self-harm at 96.3% and sexual content at 96.6%—and embeds Google DeepMind's SynthID watermarks into generated clips.

telegram · zaihuapd · Dec 24, 04:16

**「Background」** OpenAI documented the release through a dedicated system card on its Deployment Safety Hub, detailing the architectural constraints of the new text-to-audio architecture alongside its safety evaluations \[tool-1-1\]. The release marks an expansion of ChatGPT and Codex from text and speech into broader audio synthesis, restricted exclusively to new generations rather than audio manipulation \[tool-1-1\].

**「Impact」** While paid subscribers gain built-in audio prototyping directly inside chat and coding workflows, users cannot deploy the model via an external API or use it for vocal music and voice cloning due to strict safety boundaries \[tool-2-1, tool-2-3\].

<details><summary>References</summary>
<ul>
<li><a href="https://deploymentsafety.openai.com/sound">Sound System Card - OpenAI Deployment Safety Hub</a></li>
<li>ChatGPT Sound Generation in Codex: Pricing, Limits and SynthID - i10X News</li>
<li>ChatGPT and Codex add sound generation on all paid plans, from Go up</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Generative AI`, `#Audio Generation`, `#AI Safety`

---

<a id="item-tech-news-8"></a>
### [Tencent Open-Sources Hy4.1 Flash MoE Model for Computer Automation](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent has open-sourced Hy4.1 flash, a multimodal mixture-of-experts model featuring 220 billion total parameters with 12 billion active tokens per step and a 1 million token context window. Designed for office productivity, frontend development, and OS-level computer operation, the model achieves a 74.9% success rate on the OSWorld 2.1 benchmark, marking a 6.8 percentage point gain over Hy4 flash. Tencent maintained existing pricing for the flash tier and simultaneously updated its flagship Hy4 model to reduce unnecessary reasoning steps and token consumption.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** Tencent's Hy4 lightweight architecture relies on a 42-layer language backbone structured with one dense feed-forward layer, 41 mixture-of-experts layers, and identity Hyper-Connections \(iHC\). This design aims to balance dense parameter capacity with sparse activation to control inference costs on agentic tasks.

**「Impact」** Developers building agentic desktop automation and document processing workflows gain higher execution reliability across large contexts without incurring higher inference costs or model call fees.

<details><summary>References</summary>
<ul>
<li>GitHub - Tencent-Hunyuan/Hy4-flash · GitHub</li>
<li>Tencent Open-Sources Hunyuan Hy4.1 flash: 74.9% Success Rate on Computer-Use Tasks, Pricing Unchanged From Previous Generation — BigGo Finance</li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#large language models`, `#open source ai`, `#mixture of experts`, `#ai agents`

---

## Financial News

<a id="item-finance-news-1"></a>
### [U.S. and China Extend Trade Truce for Six Months](https://www.npr.org/2026/12/24/nx-s1-6091110/u-s-china-extend-trade-truce) ⭐️ 8.0/10

The United States and China have agreed to extend their bilateral trade truce for six months until July, keeping tariff rates lowered and easing export restrictions on critical Chinese rare earth elements.

rss · NPR World News · Dec 24, 06:33

**「Background」** The decision delays the expiration of the Busan Agreement, an interim pact meant to avert economic disruption between the two nations while broader trade negotiations continue.

**「Impact」** The extension temporarily stabilizes supply chains for U.S. defense and electric vehicle manufacturers by keeping Chinese export restrictions on rare earth minerals suspended through July 10, 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://www.abc.net.au/news/2026-12-24/us-says-china-trade-truce-extended-for-six-months/107534346">US says China trade truce extended for six months under Busan ...</a></li>
<li><a href="https://www.spglobal.com/energy/en/news-research/latest-news/metals/122426-us-china-extend-their-trade-truce-by-six-months-suspending-rare-earth-restrictions">US, China extend their trade truce by six months, suspending ...</a></li>

</ul>
</details>

**Tags**: `#Trade Policy`, `#U.S.-China Relations`, `#Tariffs`, `#Rare Earth Elements`

---

<a id="item-finance-news-2"></a>
### [Trump Pledges to Sign Stricter AI Chip Export Controls into Law](https://www.theguardian.com/us-news/2026/dec/24/trump-china-chip-crackdown-cuba-military) ⭐️ 8.0/10

U.S. President Donald Trump announced he will sign into law legislation tightening export controls on artificial intelligence chips and semiconductor manufacturing equipment to China.

telegram · xhqcankao · Dec 25, 01:55

**「Background」** The measure arrives following unanimous passage by Congress to restrict Beijing's access to sensitive American computing technology amid fragile bilateral trade relations.

**「Impact」** The law directly obligates semiconductor companies to track advanced chips to prevent smuggling and presses allied nations to restrict their own chipmaking equipment exports to China.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/24/trump-china-chip-crackdown-cuba-military">Trump says he will approve crackdown on Chinese access to ...</a></li>
<li><a href="https://news.sky.com/story/us-congress-approves-bill-to-tighten-ai-export-controls-amid-nvidia-turmoil-13626660">US Congress approves bill to tighten AI export controls ... | Sky News</a></li>

</ul>
</details>

**Tags**: `#Semiconductors`, `#Export Controls`, `#US-China Relations`, `#Artificial Intelligence`

---

<a id="item-finance-news-3"></a>
### [Tokyo Core Inflation Reaches 18-Month High](https://www.channelnewsasia.com/business/core-inflation-in-japans-capital-hits-1-12-year-high-cements-case-more-boj-hikes-6736606) ⭐️ 7.0/10

Core consumer inflation in Tokyo reached an 18-month high in December, strengthening expectations for further interest rate hikes by the Bank of Japan.

rss · Channel NewsAsia \(CNA\) · Dec 24, 23:41

**「Background」** Tokyo's price data serves as an early indicator of nationwide trends, where core inflation has now remained above the central bank's 2% target for four consecutive months.

**「Impact」** Persistent inflation keeps the Bank of Japan on course to continue raising its benchmark interest rate, which pushes up borrowing costs for Japanese households and businesses.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/markets/asia/core-inflation-japans-capital-accelerates-cements-case-more-boj-hikes-2026-12-24/">Core inflation in Japan&#x27;s capital hits 1-1/2 year high ...</a></li>
<li><a href="https://money.usnews.com/investing/news/articles/2026-12-24/core-inflation-in-japans-capital-accelerates-cements-case-for-more-boj-hikes">Core Inflation in Japan&#x27;s Capital Accelerates, Cements Case ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-24/tokyo-inflation-exceeds-3-keeping-boj-on-track-for-more-hikes">BOJ Maintains Rate Hike Path as Tokyo Inflation Reaches ...</a></li>

</ul>
</details>

**Tags**: `#Japan Economy`, `#Inflation`, `#Bank of Japan`, `#Monetary Policy`, `#Tokyo CPI`

---

<a id="item-finance-news-4"></a>
### [ASML to Lobby US Congress Over China Chip Equipment Restrictions](https://www.cnbc.com/2026/12/23/asml-ai-chip-export-bill-china.html) ⭐️ 7.0/10

Dutch chip equipment maker ASML plans to lobby the U.S. Congress to modify enforcement of the MATCH Act, seeking to maintain case-by-case export licenses rather than face an outright ban. The effort focuses on safeguarding its ability to service advanced lithography systems already operating in China, which can cost up to $100 million per machine.

telegram · xhqcankao · Dec 24, 04:32

**「Background」** The U.S. Congress passed the MATCH Act—legislation targeting hardware exports—to slow China's development of advanced artificial intelligence chips.

**「Impact」** Semiconductor shares fell following the bill's passage, while ASML cautioned that barring its engineers from maintaining installed tools could accelerate China's efforts to develop domestic alternative equipment.

<details><summary>References</summary>
<ul>
<li>Chip stocks fall after House passes bill tightening AI export controls</li>
<li><a href="https://www.cnbc.com/2026/12/22/asml-us-export-chip-rules-match-act-china.html">Chip stocks fall after House passes bill tightening AI export ...</a></li>

</ul>
</details>

**Tags**: `#Semiconductors`, `#ASML`, `#Export Controls`, `#US-China Trade`

---

<a id="item-finance-news-5"></a>
### [Dreame Shelves IPO and Cuts 10,000 Jobs Ahead of JD.com Bailout](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Chinese smart appliance maker Dreame has shelved its planned 2027 Hong Kong initial public offering—previously tied to a 70 billion yuan valuation—and cut roughly 10,000 jobs within four months as it turns to e-commerce giant JD.com for a bailout.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** The startup had aggressively expanded into electric vehicles, satellites, and aviation relying on 14.2 billion yuan in pledges across 23 local government-backed funds, but it faced immediate cash-flow shortages and creditor demands once municipal investment approvals tightened in June.

**「Impact」** The rescue will see JD.com inject capital to stabilize Dreame's core manufacturing operations while the hardware maker dismantles its non-core automotive and aerospace ventures.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.sina.com.cn/wm/2026-12-22/doc-inkezefm7147253.shtml">俞浩认错！京东决定救追觅__财经头条</a></li>

</ul>
</details>

**Tags**: `#Dreame`, `#Venture Capital`, `#Corporate Bailout`, `#China Tech`, `#JD.com`

---

