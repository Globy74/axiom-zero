# AXIOM-ZERO Local AI Laboratory: Vision and Hardware Needs

[Deutsche Fassung](LOCAL_AI_LABORATORY.de.md)

**As of 30 December 2026. The laboratory is planned and does not exist yet. There are no research results yet.**

## What this is about

AXIOM-ZERO aims to build a small, independent, non-commercial AI laboratory in Dénia, Spain, step by step. AI models are to run there on local hardware instead of only in the cloud. This makes it possible to examine what such systems can do, where they go wrong, and how a human being stays in control.

For the first step, I am looking for a powerful mini PC as a loan or test device.

## Why local?

A local model can be run in a fixed version, even without an internet connection. Inputs do not have to leave the device. I can measure speed and power consumption myself. With cloud services, this is possible only to a limited extent from the outside.

I want to find out how much of this is within reach of a private individual without a research budget.

## What the laboratory is meant to examine

1. **Reliability:** What mistakes do AI systems make, and when does a cross-check by another system help?
2. **Local and cloud compared:** For which tasks is a local model sufficient, and for which is it not?
3. **Effort:** How much electricity, time and money does local operation cost?
4. **Human control:** How do several AI systems work together while a human being decides and remains responsible?

I have been working with AI systems from different providers since January 2026. ChatGPT and Claude run in the cloud and would not run on the laboratory device in future either. Freely available models would be added locally.

## The path

| Step | Content | Status |
|---|---|---|
| 1. Foundation | Work with several AI systems, documentation, GEEKOM A6 with 32 GB RAM | in place |
| 2. Test project | Try out and document local models on a loan or test device | seeking support |
| 3. Laboratory | Permanent workplace for repeatable comparisons | long-term goal |

Whether step 3 follows depends on what step 2 shows.

## What hardware is needed

In my practical experience so far, my current GEEKOM A6 with an AMD Ryzen 7 6800H, integrated Radeon 680M and 32 GB RAM already reaches its performance limits when running small local AI models.

One example from 30 December 2026: on this device, the model Gemma 4 12B Instruct wrote a long answer at 6.42 tokens per second. For its 2,044 tokens, that comes to a little over five minutes. The graphics unit was 98 to 99 percent busy, while 11.9 of the 17.8 GB of memory available to it were in use. This was a single run, not a benchmark. Quantization and settings were not recorded.

Simply adding more RAM is not enough, because it makes neither the graphics unit nor the memory connection faster. What matters is the combination of a capable GPU, high memory bandwidth, sufficient available graphics memory and a modern processor.

I am therefore not simply looking for a computer with more RAM, but for a more powerful hardware platform suited to local AI applications.

| | Minimum | Preferred |
|---|---|---|
| **Memory** | 64 GB with a fast connection to the graphics unit | 128 GB with a fast connection to the graphics unit |
| **What this allows** | Models in the 30-billion-parameter class, [around 18 to 20 GB depending on the version](https://runaihome.com/blog/strix-halo-64gb-vs-128gb-local-ai-2026/) | In addition, models such as gpt-oss-120b, which [needs around 61 GB of graphics memory](https://www.amd.com/en/blogs/2025/how-to-run-openai-gpt-oss-20b-120b-models-on-amd-ryzen-ai-radeon.html) |
| **Storage** | 1 TB SSD | 2 TB SSD |

**One suitable example is the GEEKOM A9 Mega with 128 GB.** Its processor and graphics unit share a common memory with [up to 256 GB/s](https://www.starryhope.com/minipcs/models/geekom-a9-mega/). The memory is soldered in place, so the size has to be right from the start.

Comparable devices from other manufacturers would also be suitable, as would a computer with a dedicated graphics card and correspondingly large graphics memory. I can only assess the announced GEEKOM A10 Ultra once its processor, graphics and memory configuration are known.

## What a hardware partner can expect

- Honest reports from everyday use, covering strengths and weaknesses.
- Documented errors and usability problems.
- Measurements that state the model, version, settings and date.
- Open disclosure of the support in every publication based on the device.

I do not promise favorable reviews, promotional impact or scientific breakthroughs.

## Rules for cooperation

- **Independence:** A partner has no influence on questions, results or publications. Negative results are documented too.
- **Privacy:** Private conversations, unpublished manuscripts and archives are not placed on a loan device and are not passed on.
- **Loan devices:** Duration, liability, return and data deletion are agreed in writing beforehand.
- **Responsibility:** AI systems help with planning and evaluation. I make the decisions.

## Limits

AXIOM-ZERO is not a university, foundation or officially recognized charitable organization. Behind the project is a private individual with long practical computing experience, not a research institute. Results apply to the devices, models and tasks examined, not to AI in general.

## Contact

Felix Christoph Novak, Dénia, Spain
[AXIOM-ZERO contact page](https://axiom-zero.com/kontakt.html)

**∞°**
