# Horizon Daily - 2026-12-25

> From 165 items, 14 important content pieces were selected

---

**Technology News**
1. [Backdoor Uncovered in Upstream Anacron Versions 2.3-46 Through 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Nvidia to Develop Frontier AI Models and Shift to Hardware Rental Model](#item-tech-news-2) ⭐️ 8.0/10
3. [Arm Hackintosh Enables Metal Acceleration on AMD RDNA3 GPUs](#item-tech-news-3) ⭐️ 8.0/10
4. [Researchers Demonstrate Zero-Click AirDrop Attack Chain via TLS Vulnerability](#item-tech-news-4) ⭐️ 8.0/10
5. [Dutch Court Halts Sales of Meta Smart Glasses in the Netherlands](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI Reports Accelerated Capability Growth and Tracks Recursive AI Research Workflows](#item-tech-news-6) ⭐️ 7.0/10
7. [Trump to Sign US Legislation Restricting AI Chip Exports to China](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic Procures Over 850 Tons of East Asian Books for AI Training](#item-tech-news-8) ⭐️ 7.0/10
9. [Tencent Releases and Open-Sources Hy4.1 Flash Model](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [US and China Extend Trade Truce by Six Months](#item-finance-news-1) ⭐️ 8.0/10
2. [Tokyo Core Inflation Hits 18-Month High](#item-finance-news-2) ⭐️ 7.0/10
3. [Trump Plans to Sign Bill Restricting AI Chip Exports to China](#item-finance-news-3) ⭐️ 7.0/10
4. [ASML to Lobby U.S. Congress Over Proposed China Chip Equipment Curbs](#item-finance-news-4) ⭐️ 7.0/10
5. [Dreame Shelves IPO and Cuts 10,000 Jobs Amid JD.com Bailout](#item-finance-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor Uncovered in Upstream Anacron Versions 2.3-46 Through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

A backdoor was discovered in upstream anacron versions 2.3-46 through 2.3-53, enabling root execution of an attacker-provided 4KB payload that matches a hardcoded cryptographic hash. The compromised package versions were shipped in non-stable releases, including Ubuntu 26.10, Kali Linux, and Debian testing or unstable. Debian stable releases remain unaffected because they package older versions of the utility.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a foundational Unix task scheduler designed to execute periodic jobs on systems that do not run continuously, such as laptops and desktop computers. According to a disclosure on the oss-security mailing list, the upstream change introduced code that monitors \`/tmp\` and executes a specific staged payload as root \[tool-1-2, tool-1-3\].

**「Impact」** Deployments running vulnerable distributions—such as Ubuntu 26.10 and Kali Linux—are exposed to local privilege escalation if an attacker can stage the matching payload file on the local filesystem \[tool-2-1\].

**「Community Discussion」** Participants emphasized that while the affected package is installed by default on desktop installations of Ubuntu 26.10 and Debian testing, exploitation is limited by the need to write the specific trigger payload into \`/tmp\`. Commenters also questioned upstream maintenance practices, expressing concern over how an unnecessary, large code change was merged into a long-stable utility without raising suspicion.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://techora.ru/news/v-anacron-obnaruzhen-bekdor-dayushchiy-root-2026-12-25">В anacron обнаружен бэкдор, дающий root через баг Debian</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**Tags**: `#security`, `#open-source`, `#linux`, `#supply-chain`

---

<a id="item-tech-news-2"></a>
### [Nvidia to Develop Frontier AI Models and Shift to Hardware Rental Model](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

Nvidia CEO Jensen Huang announced that the company is expanding into developing frontier AI models while shifting toward a hardware-as-a-service model. Under the proposed strategy, Nvidia will retain ownership of its technology across the supply chain and rent rather than sell chips where end-use or tracking questions arise. The move positions the dominant semiconductor provider in direct competition with its largest frontier model customers.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Prior Strategy and Executive Context」** Nvidia had previously operated as a supplier and developer of domain-specific open model families—including Nemotron, Cosmos, and Isaac GR00T—rather than competing directly in closed general-purpose frontier models \[tool-1-2\]. The strategic pivot was outlined during Huang's first interview following his reinstatement as CEO \[tool-2-1\].

**「Commercial and Operational Implications」** Enterprise customers and cloud providers facing regulatory or supply chain scrutiny will be required to lease compute under hardware-as-a-service contracts rather than purchasing GPUs directly.

**「Talent Acquisition and Subscription Model Reactions」** Participants debated whether Nvidia can recruit the specialized research talent needed to train frontier models from incumbents like OpenAI and Anthropic. Commenters also observed that pivoting to renting hardware effectively turns chip-tracking mandates into a recurring subscription revenue engine.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/shorts/6b0Wd4Ad9Z4">NEW: Jensen Huang Reveals NVIDIA’s New Business Model Nvidia scandal: What’s next for the US tech company? NVIDIA in Brief Nvidia to buy open-source AI platform Hugging Face for $13bn Introducing Frontier AI Model Platforms — Because An AI Model ... Nvidia&#x27;s Jensen Huang Says &#x27;AGI Has Arrived&#x27; and ...</a></li>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>

</ul>
</details>

**Tags**: `#nvidia`, `#artificial intelligence`, `#frontier models`, `#hardware`, `#tech industry`

---

<a id="item-tech-news-3"></a>
### [Arm Hackintosh Enables Metal Acceleration on AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling demonstrated a functional macOS setup running on an Arm-based workstation with hardware-accelerated Metal graphics support on discrete AMD GPUs. Using a native Arm driver named Windfall, the implementation enables Metal graphics and compute pipelines across AMD Polaris, RDNA2, and RDNA3 architectures over standard PCIe slots. The demonstration confirms that non-Apple Arm hardware can execute modern macOS workloads with third-party discrete graphics, defying common assumptions that the Apple Silicon transition had rendered Hackintoshes obsolete.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** Hackintosh builds historically relied on x86 PC hardware compatible with macOS Intel releases, but Apple's transition to proprietary Apple Silicon processors and the phaseout of third-party discrete GPU support severely constrained future non-Apple installations. Geerling utilized the System76 Thelio Astra, an Arm workstation equipped with standard PCIe expansion slots, to develop and run the native Arm Metal driver for discrete AMD cards \[tool-1-1, tool-1-3\].

**「Impact」** Although building an Arm Hackintosh remains an expensive and unsupported experimental project, the driver provides a proof of concept that modern discrete PCIe graphics can interface with Apple's Metal graphics framework outside official Mac hardware.

**「Community Discussion」** Participants expressed surprise at seeing Hackintosh development survive the shift to Arm, having previously assumed that dropping Intel processors would end non-Apple installations entirely. Others underscored the technical difficulty of writing Metal drivers without public vendor specifications, recommending verification against conformance suites such as metal2vulkan.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD ... - Jeff Geerling</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**Tags**: `#hackintosh`, `#arm64`, `#gpu-drivers`, `#macos`, `#reverse-engineering`

---

<a id="item-tech-news-4"></a>
### [Researchers Demonstrate Zero-Click AirDrop Attack Chain via TLS Vulnerability](https://calif.io/research/airdrop) ⭐️ 8.0/10

Security researchers at Calif demonstrated a complete zero-click exploit chain against Apple AirDrop that allows arbitrary code execution without user interaction. The attack originates from a vulnerability in Apple's TLS implementation and connects through multiple stages, alongside a separate technique that leverages stolen device credentials. The demonstration confirms that an attacker within wireless range can compromise a targeted device without requiring file acceptance.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Technical Background」** Apple addressed the underlying vulnerability, tracked as CVE-2026-114015, which enabled the five-step zero-click exploit chain on iOS 27.3 \[tool-1-2\]. AirDrop relies on local wireless connections and custom TLS handshakes to discover nearby devices and authenticate transfer requests \[tool-1-1, tool-1-2\].

**「Community Reactions」** Commenters emphasized that pairing transport-layer discovery bugs with document and PDF parsing flaws creates severe exposure across Apple's operating system. Participants also observed that Lockdown Mode neutralizes the zero-click aspect by forcing an explicit prompt before receiving files, although forged sender identities remain a concern.

<details><summary>References</summary>
<ul>
<li>AirDrop Me If You Can | Calif</li>
<li>Apple fixes CVE-2026-114015 linked to 0-click AirDrop chain on iOS 27.3 — The Factum</li>

</ul>
</details>

**Tags**: `#security`, `#ios`, `#airdrop`, `#vulnerability research`, `#tls`

---

<a id="item-tech-news-5"></a>
### [Dutch Court Halts Sales of Meta Smart Glasses in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to halt sales of its smart glasses in the Netherlands over privacy concerns regarding bystander recording in public spaces. The ruling emphasized that the consumer devices resemble ordinary eyewear, unfairly forcing bystanders to scrutinize whether individuals are wearing camera-equipped frames or displaying active indicator LEDs.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Wearable Surveillance Concerns」** Meta has marketed camera-equipped smart glasses across European markets by integrating recording hardware and LED indicators into standard consumer frame designs \[tool-1-1\]. Dutch legal challenges against the devices have focused on whether wearable public recording violates national and European personal privacy safeguards \[tool-1-1, tool-1-2\].

**「Community Reactions」** Commenters noted that Dutch criminal law already restricts secretly recording people in public spaces using concealed equipment or pointing private surveillance cameras at public areas. Others questioned where the legal boundary lies between smart glasses and other common recording devices, such as mobile phones or storefront security cameras.

<details><summary>References</summary>
<ul>
<li>Dutch court bans sale of Meta smart glasses over personal privacy concerns | Meta | The Guardian</li>
<li>Meta ordered to halt sales of smart glasses in the Netherlands | Reuters</li>

</ul>
</details>

**Tags**: `#smart glasses`, `#wearable technology`, `#meta`, `#privacy regulation`, `#tech policy`

---

<a id="item-tech-news-6"></a>
### [OpenAI Reports Accelerated Capability Growth and Tracks Recursive AI Research Workflows](https://openai.com/index/research-acceleration-jagged-frontier/) ⭐️ 7.0/10

OpenAI updated its research acceleration report, showing that its internal OpenAI Empirical Capability Index \(OECI\) gained 22 points in 2026 after rising approximately 9 points in 2025. The index now covers seven previously unreleased internal models alongside recent public models, though OpenAI observed that capability improvements remain uneven across different research domains. Across the four weeks ending November 24, internal researchers' estimated API spend dropped 44% even as blended token usage rose 3% and scientific experiment frequency held steady at 2.83 times the 2025 baseline.

telegram · xhqcankao · Dec 24, 12:33

**「Background」** OpenAI introduced the OECI framework in its "Research acceleration: The jagged frontier" analysis to evaluate model performance trends and understand how autonomous tools reshape technical workflows \[tool-1-1\]. The index tracks empirical benchmarks over time to evaluate internal research velocity and recursive progress in machine learning development \[tool-1-1\].

**「Impact」** OpenAI stated that frontier AI laboratories should face requirements to monitor and publicly disclose standardized metrics tracking recursive self-improvement and research acceleration \[tool-2-1\].

<details><summary>References</summary>
<ul>
<li>Research acceleration: The jagged frontier | OpenAI</li>
<li>Research acceleration: The jagged frontier | OpenAI</li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#OpenAI`, `#AI governance`, `#recursive self-improvement`, `#agentic workflows`

---

<a id="item-tech-news-7"></a>
### [Trump to Sign US Legislation Restricting AI Chip Exports to China](https://www.theguardian.com/us-news/2026/dec/24/trump-china-chip-crackdown-cuba-military) ⭐️ 7.0/10

US President Donald Trump announced he will sign congressional legislation imposing stricter export controls on sensitive artificial intelligence chips and semiconductor manufacturing equipment destined for China. The bill, passed unanimously by Congress, requires allied nations to curb corresponding equipment sales and mandates that semiconductor companies track physical chips to prevent illicit diversion and smuggling. In response, China's Foreign Ministry pledged counteractions against US export restrictions, while the European Commission stated it is coordinating with member states to protect European interests.

telegram · xhqcankao · Dec 25, 01:55

**「Legislative and Policy Context」** US export controls on advanced computing hardware and fabrication tools have progressively expanded to curb foreign access to cutting-edge artificial intelligence infrastructure \[tool-1-1\]. Congress pushed for codified statutory restrictions despite trade war concerns, aiming to compel executive enforcement and prevent third-party re-exports \[tool-1-3\].

**「Compliance and Supply Chain Impact」** Semiconductor manufacturers and distributors face mandatory compliance obligations to implement hardware-level tracking systems across their supply chains to monitor AI chip shipments and deter illicit transfer channels.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/24/trump-china-chip-crackdown-cuba-military">Trump says he will approve crackdown on Chinese ... | The Guardian</a></li>
<li><a href="https://nypost.com/tag/donald-trump/">donald trump | Latest News | New York Post</a></li>

</ul>
</details>

**Tags**: `#AI Chips`, `#Semiconductors`, `#Tech Policy`, `#Export Controls`

---

<a id="item-tech-news-8"></a>
### [Anthropic Procures Over 850 Tons of East Asian Books for AI Training](https://api3.cls.cn/share/article/2572036?sv=8.5.9) ⭐️ 7.0/10

Shipping records and court filings indicate Anthropic's data acquisition initiative, codenamed "Project Panama," has sourced more than 850 tons of physical books from South Korea, Japan, and Taiwan. Once imported to the United States, the volumes undergo destructive scanning—having their spines sheared off so unbound pages can be fed through high-speed scanners—to digitize their text for AI training before the paper remains are destroyed. The purchases include 165.69 tons \(approximately 414,000 volumes\) from South Korea's Woongjin Booxen, 122.16 tons from Japan's Nippan IPS, and 563.14 tons across 16 shipments from Taiwan's United Distribution Co.

telegram · xhqcankao · Dec 25, 02:25

**「Background」** Details of Project Panama initially surfaced in unsealed filings from copyright litigation examining how AI developers assemble training datasets for models like Claude \[tool-1-2, tool-1-3\]. In that litigation, Anthropic defended its bulk purchase and destructive scanning of physical books by arguing that digitizing legally acquired print copies constitutes fair use \[tool-1-1, tool-1-3\].

**「Impact」** Mass physical book procurement paired with destructive scanning allows model developers to bypass digital licensing negotiations while rapidly ingesting millions of professionally edited, high-quality non-English texts for multilingual training \[tool-2-1\].

<details><summary>References</summary>
<ul>
<li>Project Panama - Wikipedia</li>
<li>Project Panama: How Anthropic secretly destroyed millions of books to train its AI | Euronews</li>
<li>Are AI companies scanning and destroying millions of books, including rare titles? | Snopes.com</li>
<li><a href="https://arstechnica.com/ai/2025/06/anthropic-destroyed-millions-of-print-books-to-build-its-ai-models/">Anthropic destroyed millions of print books to build its AI models</a></li>

</ul>
</details>

**Tags**: `#Artificial Intelligence`, `#Anthropic`, `#LLM Training Data`, `#Data Acquisition`

---

<a id="item-tech-news-9"></a>
### [Tencent Releases and Open-Sources Hy4.1 Flash Model](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent has released and open-sourced Hy4.1 flash, a multimodal mixture-of-experts model with 220 billion total parameters, 12 billion active parameters per token, and a 1-million-token context window. Designed for office productivity, frontend development, and computer-use agent tasks, the model achieves a 74.9% task success rate on the OSWorld 2.1 benchmark, marking a 6.8 percentage point increase over its predecessor. Tencent retained the same API pricing as Hy4 flash while updating its flagship Hy4 model to curb excessive thinking and decrease token usage at existing rates.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** In November 2026, Tencent launched the original Hy4 flash model, establishing the lightweight MoE architecture with 12 billion active parameters and a 1-million-token context window for low-cost, high-speed deployments.

**「Impact」** Developers building GUI automation and computer-use agents can adopt improved agent performance on OSWorld tasks without incurring higher token inference costs than the previous flash generation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tencent.com/tencent-launches-hy4-flash-to-power-high-speed-cost-efficient-ai-deployment-for-everyday-workflows/">Tencent Launches Hy4 flash to Power High-Speed, Cost ...</a></li>

</ul>
</details>

**Tags**: `#Artificial Intelligence`, `#Large Language Models`, `#Open Source AI`, `#Computer Use Agents`

---

## Financial News

<a id="item-finance-news-1"></a>
### [US and China Extend Trade Truce by Six Months](https://www.ft.com/content/07d20f82-4e8e-45da-98a8-cd3a722f23c5?syn-25a6b1a6=1) ⭐️ 8.0/10

The United States and China have agreed to extend their bilateral trade truce under the Busan Agreement by six months to July, according to US Treasury Secretary Scott Bessent.

rss · Financial Times - Global Economy · Dec 24, 05:28

**「Background」** The extension postpones the expiration date to July 10, 2027, just weeks before the framework was scheduled to lapse.

**「Impact」** The pact keeps existing tariff rates capped and maintains eased export restrictions, temporarily shielding cross-border businesses and supply chains from sudden trade barriers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnn.com/2026/12/23/business/us-china-extend-trade-truce">US and China extend trade truce by another six months - CNN</a></li>
<li><a href="https://www.theguardian.com/us-news/2026/dec/23/us-china-extend-trade-truce">US and China agree to extend trade truce for another six ...</a></li>
<li><a href="https://www.reuters.com/world/china/us-china-agree-6-month-extension-busan-trade-pact-2026-12-23/">US and China agree on 6-month extension of Busan trade pact</a></li>
<li><a href="https://www.theguardian.com/us-news/2026/dec/23/us-china-extend-trade-truce">US and China agree to extend trade truce for another six ...</a></li>

</ul>
</details>

**Tags**: `#US-China relations`, `#trade policy`, `#tariffs`, `#global trade`

---

<a id="item-finance-news-2"></a>
### [Tokyo Core Inflation Hits 18-Month High](https://www.channelnewsasia.com/business/core-inflation-in-japans-capital-hits-1-12-year-high-cements-case-more-boj-hikes-6736606) ⭐️ 7.0/10

Core consumer inflation in Tokyo accelerated to an 18-month high in December, strengthening expectations for further interest rate hikes by the Bank of Japan.

rss · Channel NewsAsia \(CNA\) · Dec 24, 23:41

**「Background」** Tokyo price figures serve as a leading indicator of nationwide inflation, with annual price growth now exceeding the central bank's 2% target for four consecutive months.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/markets/asia/core-inflation-japans-capital-accelerates-cements-case-more-boj-hikes-2026-12-24/">Core inflation in Japan&#x27;s capital hits 1-1/2 year high ...</a></li>

</ul>
</details>

**Tags**: `#Japan Economy`, `#Bank of Japan`, `#Inflation`, `#Monetary Policy`, `#Tokyo CPI`

---

<a id="item-finance-news-3"></a>
### [Trump Plans to Sign Bill Restricting AI Chip Exports to China](https://www.channelnewsasia.com/world/trump-sign-bill-restricting-chinas-access-ai-chips-beijing-warns-countermeasures-6736406) ⭐️ 7.0/10

President Donald Trump announced he will sign legislation restricting China's access to advanced artificial intelligence chips rather than vetoing it, despite warning that the measure will cause problems amid a fragile trade truce.

rss · Channel NewsAsia \(CNA\) · Dec 24, 23:08

**「Background」** Congress moved to tighten export controls following bipartisan concern that sensitive American semiconductor designs and equipment were being improperly diverted to China.

**「Impact」** China's embassy in Washington warned that Beijing will enact resolute countermeasures if the United States weaponizes technology trade controls.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/24/trump-china-chip-crackdown-cuba-military">Trump says he will approve crackdown on Chinese ... | The Guardian</a></li>
<li><a href="https://finance.yahoo.com/markets/article/trump-says-he-will-sign-sweeping-ai-chips-export-bill-report-183342997.html">Trump says he&#x27;ll sign sweeping AI chips export bill : Report</a></li>
<li><a href="https://www.investing.com/news/stock-market-news/trump-to-sign-chip-export-controls-into-law-soon-nbc-news-reports-5103996">Trump to sign bill restricting China ’s access to AI chips ; Beijing ...</a></li>

</ul>
</details>

**Tags**: `#Semiconductors`, `#US-China Relations`, `#Trade Policy`, `#Artificial Intelligence`

---

<a id="item-finance-news-4"></a>
### [ASML to Lobby U.S. Congress Over Proposed China Chip Equipment Curbs](https://www.cnbc.com/2026/12/23/asml-ai-chip-export-bill-china.html) ⭐️ 7.0/10

Dutch semiconductor equipment maker ASML plans to lobby the U.S. Congress to ease proposed curbs under the MATCH Act, seeking to preserve case-by-case export licenses and maintain chipmaking machines in China worth up to $100 million each.

telegram · xhqcankao · Dec 24, 04:32

**「Background」** The MATCH Act is proposed U.S. legislation intended to tighten multilateral export controls on advanced artificial-intelligence and semiconductor manufacturing hardware sold to China.

**「Impact」** If enacted in its current form, the legislation threatens to penalize international equipment suppliers like ASML and Japan's Tokyo Electron unless their home countries align with U.S. trade restrictions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/14/asml-match-act-g20-nvidia.html">Dutch oppose proposed U.S. chip curbs on ASML at G20 - CNBC</a></li>
<li><a href="https://sitem.co/public/summary/10271/the-match-act-a-geopolitical-tinderbox-for-semiconductor-allies-and-china">The MATCH Act : A Geopolitical Tinderbox for Semiconductor... | SiteM</a></li>

</ul>
</details>

**Tags**: `#Semiconductors`, `#ASML`, `#Export Controls`, `#Trade Policy`, `#US-China Relations`

---

<a id="item-finance-news-5"></a>
### [Dreame Shelves IPO and Cuts 10,000 Jobs Amid JD.com Bailout](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Chinese smart appliance maker Dreame has shelved its planned 2027 Hong Kong initial public offering—following an earlier valuation of about 70 billion yuan—and turned to e-commerce firm JD.com for a bailout, Reuters reported citing people familiar with the matter. Over the past four months, the company reportedly reduced its workforce by roughly 10,000 to around 13,000 employees while shutting down ventures in automotive, satellite, and aviation technology.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Dreame's rapid expansion had been funded largely by 14.2 billion yuan in pledges across 23 local-government-backed investment funds, but municipal capital dried up and triggered debt collections after state-level fund approval rules tightened in mid-2026.

<details><summary>References</summary>
<ul>
<li>Exclusive-How China&#x27;s Dreame went from $2 billion in state pledges to bailout</li>

</ul>
</details>

**Tags**: `#Dreame`, `#Venture Capital`, `#Corporate Restructuring`, `#IPO`, `#JD.com`

---

