# Horizon Daily - 2026-12-25

> From 28 items, 6 important content pieces were selected

---

**Technology News**
1. [Backdoor Discovered in Upstream Anacron Versions 2.3-46 Through 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Arm Hackintosh Runs AMD RDNA3 GPU with Custom Metal Driver](#item-tech-news-2) ⭐️ 7.0/10
3. [Dutch Court Orders Meta to Halt Smart Glasses Sales Over Privacy Concerns](#item-tech-news-3) ⭐️ 7.0/10
4. [Tencent Open-Sources Hy4.1 Flash MoE Model for Computer Use Tasks](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [U.S. Announces Six-Month Extension of Trade Truce with China](#item-finance-news-1) ⭐️ 8.0/10
2. [Dreame Shelves IPO and Cuts 10,000 Jobs Amid JD.com Bailout](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor Discovered in Upstream Anacron Versions 2.3-46 Through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

A backdoor was uncovered in upstream anacron versions 2.3-46 through 2.3-53, introducing a local privilege escalation mechanism that has persisted in the codebase since December 2025. The flaw allows local users to trigger arbitrary execution with root privileges on affected systems. While Debian stable releases remain unaffected, distributions packaging recent upstream releases—such as Ubuntu 26.10 and Kali Linux—shipped vulnerable builds.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a foundational Linux job scheduling utility designed to run periodic background tasks on systems that do not run continuously. Reports on the oss-security mailing list revealed that the backdoor mechanism specifically executes a 4KB payload matching a predetermined SHA-256 hash with root permissions.

**「Impact」** Tracked as CVE-2026-159651 with a CVSS 3.1 score of 7.0, the vulnerability requires immediate updates on affected distributions, with Debian addressing the issue in version 2.3-53.1 by reverting the upstream modification.

**「Community Discussion」** Participants noted that Debian stable releases such as Trixie remained unaffected due to pinning version 2.3-43, whereas Ubuntu 2.10 desktop and Debian testing live environments deployed the vulnerable package by default. Contributors also raised concerns about how an unvetted, sweeping code modification was accepted into an otherwise mature, stable system component.

<details><summary>References</summary>
<ul>
<li>oss-security - backdoor in upstream anacron since Dec 2025</li>
<li>Anacron Backdoor in Debian and Ubuntu Can Run Code as Root</li>
<li>Google Security finds a backdoor in Debian&#x27;s anacron package, versions 2.3-46 to 2.3-53 | ForeThreat</li>

</ul>
</details>

**Tags**: `#supply chain security`, `#vulnerability`, `#linux`, `#open source security`

---

<a id="item-tech-news-2"></a>
### [Arm Hackintosh Runs AMD RDNA3 GPU with Custom Metal Driver](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling showcased a functional Arm-based Hackintosh system running macOS with an AMD RDNA3 graphics card on a System76 Thelio Astra machine. The build achieves hardware-accelerated graphics using a custom Metal driver tailored for the setup. The demonstration proves that macOS graphics acceleration can function on non-Apple Arm hardware paired with discrete consumer GPUs.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** Hackintosh installations historically relied on x86 Intel hardware and Apple's built-in drivers, leading many to believe that Apple's transition to in-house Apple silicon would end modern Hackintosh development. Community-driven efforts including Pectin, Project Malum, and the Windfall Metal driver have since emerged to boot macOS and enable Metal support on non-Apple Arm platforms like Ampere Altra Max systems.

**「Community Discussion」** Commenters noted that they previously expected Apple's deprecation of Intel hardware to permanently kill the Hackintosh ecosystem, expressing surprise at its continuation on high-end Arm systems. Meanwhile, developers highlighted that reverse-engineering Metal drivers remains exceptionally complex due to the absence of public GPU driver specifications.

<details><summary>References</summary>
<ul>
<li>Arm-Based Hackintosh Achieves GPU Acceleration via Custom AMD Metal Driver — TechNewsReel</li>
<li>126 cores and AMD RDNA3 Metal driver push Arm Hackintosh past M4 Pro | LavX News</li>

</ul>
</details>

**Tags**: `#hackintosh`, `#arm`, `#gpu drivers`, `#metal`, `#hardware engineering`

---

<a id="item-tech-news-3"></a>
### [Dutch Court Orders Meta to Halt Smart Glasses Sales Over Privacy Concerns](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to immediately halt sales of its smart glasses in the Netherlands following concerns over covert recording in public spaces. The court determined that camera-equipped eyewear creates widespread privacy risks because bystanders cannot easily identify whether normal-looking frames are recording them. The ruling specifically highlighted that requiring members of the public to spot a small indicator LED in everyday situations places an unreasonable burden on bystanders.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** Meta launched its smart glasses lineup in partnership with Ray-Ban in 2021, designing camera- and microphone-equipped frames to closely resemble conventional eyewear \[tool-1-3\]. The Dutch legal challenge focused on ambient wearable recording, concluding that the devices enable large-scale and structural breaches of personal privacy \[tool-1-1\].

**「Impact」** Meta must cease distribution of its smart glasses in the Netherlands, establishing a legal precedent in the European Union that could expose ambient recording wearables to enforcement actions and sales restrictions in other member states.

**「Community Discussion」** Commenters noted that secretly filming people in public spaces without consent already conflicts with existing Dutch criminal statutes, while critics argued that banning general-purpose hardware sets an unenforceable privacy standard when smartphones and commercial surveillance cameras already record public areas constantly.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over privacy ...</a></li>

</ul>
</details>

**Tags**: `#smart-glasses`, `#privacy`, `#tech-policy`, `#hardware`, `#meta`

---

<a id="item-tech-news-4"></a>
### [Tencent Open-Sources Hy4.1 Flash MoE Model for Computer Use Tasks](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent has released and open-sourced Hy4.1 flash, a multimodal mixture-of-experts model featuring 220 billion total parameters, 12 billion active parameters per token, and a 1-million-token context window. Optimized for office workflows, frontend development, and GUI automation, the model reaches a 74.9% success rate on the OSWorld 2.1 benchmark—a 6.8 percentage point improvement over its predecessor—while maintaining the same pricing. Tencent simultaneously refreshed its flagship Hy4 model to curb excessive reasoning tokens without changing its cost.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** Tencent launched and open-sourced the original 220-billion-parameter Hy4 flash in November 2026 across repositories including Hugging Face and GitHub to serve as an economical model for daily productivity tasks.

**「Impact」** Developers building operating-system automation tools and workplace agents gain higher GUI navigation accuracy and long-context processing without incurring higher inference costs.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4-flash">tencent/Hy4-flash · Hugging Face</a></li>
<li><a href="https://hy.tencent.com/research/hy4-flash">Hy4 flash： 日常工作的极致性价比模型</a></li>

</ul>
</details>

**Tags**: `#Large Language Models`, `#Open Source AI`, `#Mixture of Experts`, `#Computer Use Agents`

---

## Financial News

<a id="item-finance-news-1"></a>
### [U.S. Announces Six-Month Extension of Trade Truce with China](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 8.0/10

U.S. Treasury Secretary Scott Bessent announced that the United States and China agreed to extend their bilateral trade truce by six months through July 10, 2027, though Chinese officials have not yet confirmed the extension.

telegram · zaihuapd · Dec 24, 01:32

**「Background」** Originally reached in October 2025, the Busan Agreement temporarily froze trade tensions by capping tariff rates and easing export restrictions on materials such as rare earths before being extended toward early 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://www.foxbusiness.com/politics/trump-extends-china-trade-truce-chip-export-curbs">US extends China trade truce six months as Trump... | Fox Business</a></li>
<li><a href="https://www.theguardian.com/us-news/2026/dec/23/us-china-extend-trade-truce">US and China agree to extend trade truce for another... | The Guardian</a></li>

</ul>
</details>

**Tags**: `#U.S.-China trade`, `#trade policy`, `#tariffs`, `#export controls`

---

<a id="item-finance-news-2"></a>
### [Dreame Shelves IPO and Cuts 10,000 Jobs Amid JD.com Bailout](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Chinese smart appliance maker Dreame has shelved its planned 2027 Hong Kong initial public offering, slashed roughly 10,000 jobs in four months, and turned to JD.com for a bailout after local state funding stalled, Reuters reported.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** After building a global brand in robot vacuum cleaners, Dreame expanded into unrelated sectors including automotive and aviation, leaning on 14.2 billion yuan \($2 billion\) in venture pledges from municipal governments before local funding approvals abruptly tightened in June.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24/">How China&#x27;s Dreame went from $2 billion in state pledges to ...</a></li>
<li><a href="https://www.msn.com/en-us/money/economy/exclusive-how-china-s-dreame-went-from-2-billion-in-state-pledges-to-bailout/ar-AA2kg7km">Exclusive - How China&#x27;s Dreame went from $2 billion in state ...</a></li>

</ul>
</details>

**Tags**: `#Dreame`, `#JD.com`, `#Venture Capital`, `#Corporate Restructuring`, `#China Tech`

---

