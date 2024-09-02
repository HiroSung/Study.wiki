LLM finetunning (24.09.02~03) / 김형욱 강사

# LLM fine-tune
## Revisit LLMs
 - 대부분의 llm은 Transformer 기반 아키텍처 (2017년 부터~. 구글 개발. 번역모델 개발하기 위해서. RNL계열 . sequence to sequence)
 - GPT 계열(문장 생성), 
   BERT  계열 (문장 맥락 이해. 분류. 입력된 단어의 embedding 방식)

## BERT

### Tokenization & Embedding
- Tockenization : 텍스트를 의미있는 토큰 단위로 나누고 고유한 인덱스번호로 변환
   [CLS] this is a input . [SEP]
   스페설 토큰 ... 인덱스 번호
   단어사전의 규모는 5만개 이상임. ==> 정수코딩. 인덱스 코딩.
- Embedding : Input Layer

## GPT
- 사전학습을 하지만 Decoder기반 언어 모델
- 각각의 time step 으로 레이블 하여 예측의 단어를 분류하여 Vocab 사전에서 단어를 선택하게 됨. 



# 참고자료
	Huggingface 하위 프로젝트
	Transformer
	https://huggingface.co/docs/transformers/index
	PEFT
	https://huggingface.co/docs/peft/v0.10.0/en/index
	https://github.com/huggingface/peft/blob/main/README.md
	유용한 아티클
	The Ultimate Guide to Fine-Tune LLaMA 2, With LLM Evaluations
	https://www.confident-ai.com/blog/the-ultimate-guide-to-fine-tune-llama-2-with-llm-evaluations
	How to fine-tune an LLM part1 : Preparing Dataset for Instruction Tuning
	https://newsletter.ruder.io/p/instruction-tuning-vol-1
	https://newsletter.ruder.io/p/instruction-tuning-vol-2
	https://medium.com/aiguys/reinforcement-learning-from-human-feedback-instructgpt-and-chatgpt-693d00cb9c58
	Generating a Clinical Instruction Dataset in Portuguese with Langchain and GPT-4
	https://solano-todeschini.medium.com/generating-a-clinical-instruction-dataset-in-portuguese-with-langchain-and-gpt-4-6ee9abfa41ae
	How to Generate Instruction Datasets from Any Documents for LLM Fine-Tuning
	https://towardsdatascience.com/how-to-generate-instruction-datasets-from-any-documents-for-llm-fine-tuning-abb319a05d91)
	Github source
	https://github.com/mlabonne/llm-course
	https://github.com/ashishpatel26/LLM-Finetuning
	https://github.com/tatsu-lab/stanford_alpaca
	https://github.com/Instruction-Tuning-with-GPT-4/GPT-4-LLM?tab=readme-ov-file#how-good-is-the-data
	https://github.com/Eladlev/AutoPrompt
