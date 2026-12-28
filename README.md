# Keegan Choudhury

I build graders and agent runtimes to investigate why language models pass or fail.

At Microsoft, I designed and helped code the FoRepBench evaluation suite for Excel formula repairs. I coauthored the [paper](https://arxiv.org/abs/2508.11715) and co-invented two methods for [guided conversations](https://www.keegan.ai/patent/). The open-source implementations below are my independent work.

### Evaluation tools

**[Can a spreadsheet formula pass for the wrong reason?](https://github.com/keeganarko/forepbench-eval)**  
I tested four models on 178 Excel tasks. Nine of 712 repairs matched the answer key on the original sheet but diverged after input changes. My [offline investigator](https://github.com/keeganarko/forepbench-eval#isolating-a-disagreement-offline) isolated one input for each disagreement. I traced five to two faulty references. The other four involve an ambiguous lookup. I [reported 16 suspected reference errors](https://github.com/microsoft/prose-benchmarks/issues/27) across two audits.

**[Does a second review improve an agent’s answers?](https://github.com/keeganarko/guided-conversations-eval)**  
I replayed 576 conversations across 48 scenarios. With one GPT-4.1 mini review protocol, the number of forms matching every expected field fell [from 527 to 499](https://github.com/keeganarko/guided-conversations-eval/blob/main/docs/AUDIT.md#exact-matches-before-and-after-review).

**[How much does a JSON parser change a model’s score?](https://github.com/keeganarko/jsonschemabench-eval)**  
I built a [validator](https://github.com/keeganarko/jsonschemabench-eval/blob/main/jsonschemabench_eval/_worker.py) that scores each response twice. One parser requires raw JSON. The other also accepts a single Markdown code block. Both validate against the same schema.

[Website](https://www.keegan.ai/) · [Résumé](https://www.keegan.ai/assets/Keegan-Choudhury-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/keeganarko) · [Email](mailto:keeganarko@gmail.com)
