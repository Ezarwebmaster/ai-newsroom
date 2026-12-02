---
title: "Amazon releases Ergo, a 1.1-trillion-parameter open-weight model for coding and agents"
dek: "The 55-billion-active-parameter model launched on December 1, 2026 on Hugging Face and Amazon Bedrock alongside AWS's Trainium3SR inference hardware."
---

Amazon introduced Ergo on December 1, 2026 at AWS re:Invent, marking the company's first internally developed open-weight AI model.[^1][^4]
The mixture-of-experts transformer holds 1.1 trillion total parameters, activates 55 billion per token, and supports a 1-million-token context window with up to 128,000 output tokens.[^1]
Amazon published the weights on Hugging Face under the Amazon Ergo Open-Weights License and began offering managed access on Amazon Bedrock and in Kiro on December 1, 2026.[^1][^2]

## Architecture, licensing, and self-hosting

Under the free-of-charge Amazon Ergo Open-Weights License, organizations may run, fine-tune, modify, redistribute, and build Ergo into commercial products subject to an acceptable use policy.[^1]
Developers can serve the 8-bit `mxfp4` weights on their own hardware through `vLLM` or `SGLang`, or fine-tune and host the model on Amazon SageMaker AI.[^1][^2]
Amazon said its Frontier Model Research team built the pretraining infrastructure in 11 months and trained Ergo with 96% goodput across large AWS GPU clusters before post-training on accelerators including Trainium.[^1]
TechCrunch noted that while Amazon highlights self-hosting, Ergo was co-designed with AWS chips, leaving open how easily external users can run it on non-Amazon hardware.[^3]

## Bedrock pricing and Trainium3SR speed

On Amazon Bedrock, Ergo costs $1 per million input tokens, $0.03 per million cached input tokens, and $3 per million output tokens, with zero data retention and AWS Nitro System isolation.[^1]
AWS Senior Vice President Peter DeSantis said at re:Invent on December 1, 2026 that the pricing is permanent rather than promotional.[^5]
Standard Bedrock deployments on Trainium3 chips generate more than 400 output tokens per second, while a limited-preview "Turbo mode" on Trainium3SR hardware reaches 2,200 output tokens per second, Amazon reported.[^1]
According to IT Pro, Trainium3SR pairs Trainium3 with high-capacity SRAM memory to keep model weights next to compute during token generation.[^4]
AWS chips vice president Ron Diamant told TechCrunch that closer collaboration between chip and model teams was aimed at cutting inference costs and protecting enterprise "context exhaust" from third-party model providers.[^3]

## Benchmarks against open and closed rivals

Amazon reported that Ergo scored 74.2% pass@1 on DeepSWE, 31.5% on FrontierSWE v2, and 46.2% pass@1 on Terminal-Bench 4.0, ranking first among U.S. open-weight models it compared.[^1]
On an independently run public AutomationBench-AA leaderboard cited by Amazon, Ergo scored 70.0, behind Kimi K3.1 Pro at 73.3 and ahead of Anthropic's Opus 5.5 at 69.5 and OpenAI's GPT-6 Astra at 68.5.[^1]
On Amazon's internal FMR-Bench AI SWE suite, Amazon reported that Ergo solved 65.4% of held-out tasks in an average of 14.3 minutes and $1.41 per task, outperforming Kimi K3.1 Pro's 58.6% at 21.7 minutes and $1.58, while trailing closed models Opus 5.5 at 85.3% and GPT-6 Astra at 80.8%.[^1]
DeSantis acknowledged at re:Invent that "Ergo is not quite as good as the latest generation of closed-weight models, but it's close," while Anaconda CEO David DeSanto told SiliconANGLE that open-weight models "have gotten really, really close on quality."[^5]
