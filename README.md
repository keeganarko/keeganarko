# Keegan Choudhury

I build evaluations for language models and agents. I’m especially interested in how to tell whether a model made a mistake or the test did.

At Microsoft I built the Excel formula repair scoring harness, coauthored [FoRepBench](https://arxiv.org/abs/2508.11715), and co-invented two methods for [guided conversations](https://www.keegan.ai/patent/). I’m now a product manager at Capital One. The code below is my independent, open-source work.

### Three experiments you can inspect

**[Can a spreadsheet formula pass for the wrong reason?](https://github.com/keeganarko/forepbench-eval)**  
I changed the inputs and ran the formulas again. On one task, all four models had looked up the wrong cell. The same investigation led to [16 errors in the benchmark’s reference formulas](https://github.com/microsoft/prose-benchmarks/issues/27).

**[Does a second review improve an agent’s answers?](https://github.com/keeganarko/guided-conversations-eval)**  
I replayed 576 conversations with four review configurations. One GPT-4.1 mini review step cut the exact pass rate by 4.9 percentage points compared with skipping review.

**[How much does a JSON parser change a model’s score?](https://github.com/keeganarko/jsonschemabench-eval)**  
On 1,531 schemas, Gemini 3.5 Flash scored 43.9% when the entire response had to be valid JSON and 99.2% when the parser also accepted one Markdown code block. Same outputs, different grading rules.

[Website](https://www.keegan.ai/) · [Résumé](https://www.keegan.ai/assets/Keegan-Choudhury-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/keeganarko) · [Email](mailto:keeganarko@gmail.com)
