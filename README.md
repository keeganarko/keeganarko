# Keegan Choudhury

I build evaluations for language models and agents. I’m especially interested in how to tell whether a model made a mistake or the test did.

At Microsoft I built the Excel formula repair scoring harness, coauthored [FoRepBench](https://arxiv.org/abs/2508.11715), and co-invented two methods for [guided conversations](https://www.keegan.ai/patent/). I’m now a product manager at Capital One. The code below is my independent, open-source work.

### Three experiments you can inspect

**[Can a spreadsheet formula pass for the wrong reason?](https://github.com/keeganarko/forepbench-eval)**  
I tested four models on 178 Excel tasks. Nine of 712 repairs matched the answer key on the original sheet but diverged after input changes. Two faulty references explained five of those mismatches. I [reported 16 suspected reference errors](https://github.com/microsoft/prose-benchmarks/issues/27) across two audits.

**[Does a second review improve an agent’s answers?](https://github.com/keeganarko/guided-conversations-eval)**  
I replayed 576 conversations across 48 scenarios. With one GPT-4.1 mini review protocol, the number of forms matching every expected field fell [from 527 to 499](https://github.com/keeganarko/guided-conversations-eval/blob/main/docs/AUDIT.md#exact-matches-before-and-after-review).

**[How much does a JSON parser change a model’s score?](https://github.com/keeganarko/jsonschemabench-eval)**  
On 1,531 schemas, Gemini 3.5 Flash scored 43.9% when the entire response had to be valid JSON and 99.2% when the parser also accepted one Markdown code block. Same outputs, different grading rules.

[Website](https://www.keegan.ai/) · [Résumé](https://www.keegan.ai/assets/Keegan-Choudhury-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/keeganarko) · [Email](mailto:keeganarko@gmail.com)
