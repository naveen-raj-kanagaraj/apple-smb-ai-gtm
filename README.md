# AI That Never Leaves the Room

**On-device AI for confidential professional work: a go-to-market strategy for Apple silicon, starting with small law firms.**
Product marketing case study by Naveen Raj Kanagaraj.

**[Deck (PDF)](Apple-SMB-AI-GTM.pdf)** · **[Written case study (PDF)](On-Device-AI-Case-Study.pdf)**

> Independent case study, not affiliated with or endorsed by Apple. Product claims use public information, every assumption is labeled, and the recommendations are my own.

![Cover](thumb-cover.png)

## In 30 seconds

- **Problem:** Lawyers are bound by confidentiality, so the professionals who most need AI can least send client files to a cloud chatbot. Solo lawyers use AI at about a third of the rate of the largest firms.
- **Insight:** Whether AI can run privately is decided by **memory**. A Mac with 64 GB or more runs a capable open-weight model entirely on the machine, so client files never leave the firm.
- **Product:** one package in three layers: a higher-memory Mac, an open-weight model sized to it, and a confidential AI workspace app for legal work, installed by the firm's IT provider.
- **Customer:** The **managing partner** of a firm with fewer than six lawyers decides and pays. The **outside IT provider** installs it. **Lawyers** use it.
- **Market:** ~450K U.S. law firms → ~340K small → ~48K Mac-first → **~2,400 Phase-1 firms** (5% assumption).
- **Proof:** A five-firm, 60-day pilot. North Star: **recurring confidential workflows per firm.**

## The product: one package, three layers

![The product](thumb-product.png)

Apple's win is the hardware, the partner's is the app, and the IT provider's is the service. No model is hard-coded: each release is picked by a fixed test of ~50 legal tasks.

## How it works

![How it works](thumb-how-it-works.png)

1. **Sync:** a read-only copy of matter files from Clio, NetDocuments, Dropbox or OneDrive.
2. **Index:** files are split into passages and indexed on the Mac.
3. **Run:** MLX or llama.cpp loads the model with the relevant passages.
4. **Answer:** a review, summary or draft, cited to file and page.

Every step after the sync runs on the firm's own Mac. Private Cloud Compute stays off unless the firm opts in.

## Why memory decides it

| Mac memory | Model that fits (4-bit) | Good for |
|---|---|---|
| 16 GB | Up to ~8B | Short summaries and emails |
| 32–36 GB | ~14–24B | Questions across a matter's files, first-draft letters |
| **64 GB** | ~32B; 70B with short context | **Contract review, multi-document summaries (product starts here)** |
| **128 GB** | 70B with long documents | **Strongest local option; one office Mac serves several lawyers** |

Approximate, not benchmarks. A 70B model needs about 40 GB at 4-bit.

## Who buys

![Who buys](thumb-buyers.png)

IT providers already know a Mac can run a local model. What they lack is a **supported, tested package** they can install the same way at every client, and earn setup and support revenue from.

## Beachhead sizing

![Beachhead](thumb-beachhead.png)

| Step | Figure | Basis |
|---|---|---|
| U.S. law firms | ~450K | Census County Business Patterns, Statista (~438K–464K) |
| Fewer than six lawyers | ~340K | ~75% of firms, industry estimate |
| Mac as primary computer | ~48K | ABA 2023 TechReport: 16% of solos, 12% of 2–9 lawyer firms |
| Phase-1 adopters | ~2,400 | Assumption: 5% of the Mac-first base |

Sizing logic, not a forecast. Phase 1 is small on purpose (about $8.6M–$25.9M of hardware at an assumed $1,200 per device): its job is to prove the category.

## What's in the deck

24 slides: the opportunity · why now · the memory case · the product · how it works · use cases · architecture vs policy · beachhead and buyer · buying map · competitive landscape · positioning and messaging · go-to-market, channels and pricing · pilot and metrics · risks · what I'd validate next · sources.

## Sources

- [Cisco 2024 Data Privacy Benchmark Study](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2024/m01/organizations-ban-use-of-generative-ai-over-data-privacy-security-cisco-study.html): 27% of organizations had banned GenAI, at least temporarily
- [ABA 2024 Artificial Intelligence TechReport](https://www.americanbar.org/groups/law_practice/resources/tech-report/2024/2024-artificial-intelligence-techreport/): AI tool use of 17.7% among solos vs 47.8% at 500+ lawyer firms
- [ABA 2023 Solo & Small Firm TechReport](https://www.americanbar.org/groups/law_practice/resources/tech-report/2023/2023-solo-and-small-firm/): primary operating system by firm size
- [ABA Formal Opinion 512 (2024)](https://www.lawnext.com/wp-content/uploads/2024/07/aba-formal-opinion-512.pdf): lawyers' duties when using generative AI
- [ABA National Lawyer Population Survey (2025)](https://www.americanbar.org/content/dam/aba/administrative/news/2025/2025-natl-lawyer-population-survey.pdf): ~1.37M U.S. lawyers
- [IBM Cost of a Data Breach Report, 2025](https://www.ibm.com/think/x-force/2025-cost-of-a-data-breach-navigating-ai): $10.22M average U.S. breach cost
- [Statista: number of U.S. law firms](https://www.statista.com/statistics/822025/us-legal-services-market-law-firms/)
- [Apple Newsroom, June 2026: next-generation Apple Intelligence](https://www.apple.com/newsroom/2026/06/apple-intelligence-brings-powerful-ai-capabilities-into-everyday-experiences/)
- [Apple Newsroom, August 2026: Mac Studio with M5 Max and M5 Ultra](https://www.apple.com/newsroom/2026/08/apple-introduces-new-mac-studio-with-m5-max-and-m5-ultra/)
- Microsoft Copilot+ PC requirements; NVIDIA DGX Spark and AMD Ryzen AI Max+ public specifications

Pricing for the app and IT-provider setup are assumptions, not quotes.

## Files

| File | What it is |
|---|---|
| `Apple-SMB-AI-GTM.pdf` | The full 24-slide deck |
| `On-Device-AI-Case-Study.pdf` | The written case study (6 pages) |
| `thumb-*.png` | Slide previews used in this README |
