# Hugging Face로 시작하는 언어모델: Decision Model 편

책 「Hugging Face로 시작하는 언어모델: Decision Model 편」의 예제 노트북입니다. 단어를 세는 간단한 분류기에서 시작해 BERT를 파인튜닝하고, 토크나이저와 BERT를 처음부터 학습시키고, Jev와 Kev까지 써 봅니다.

지은이: 황윤구, 이지혜, 이현정, 임소영, 임지원, 유창민, 염민혁, 박선진, 조은기

## 실행 방법

1. 아래 표에서 Colab 버튼을 누르면 그 장의 노트북이 열립니다. 구글 계정만 있으면 됩니다.
2. 1, 2, 3, 5, 10장은 GPU 없이 실행됩니다. 나머지 장은 Colab 메뉴의 런타임, 런타임 유형 변경에서 T4 GPU를 고릅니다.
3. 결과만 보려면 "실행 결과"의 노트북을 엽니다. 끝까지 실행해 출력을 남겨 둔 것입니다.

노트북은 대부분 10분 안에 끝까지 실행됩니다. 11장은 55분쯤, 14장은 30분쯤 걸립니다. 13장에서 Jev를 부를 때는 OpenRouter의 API 키가 필요하고 노트북 전체에 0.015달러쯤 듭니다.

## 챕터별 변화추적표

| 장 | 제목 | Colab | 실행 결과 | 모델 | 데이터 |
|---|---|---|---|---|---|
| 1 | [단어 세기와 TF-IDF](decision/01_tfidf/01_tfidf.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/01_tfidf/01_tfidf.ipynb) | [보기](executed/decision/01_tfidf.ipynb) | (TF-IDF) | Yelp 5,000 샘플 |
| 2 | [로지스틱 회귀를 이용한 긍정·부정 분류](decision/02_sklearn_binary/02_sklearn_binary.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/02_sklearn_binary/02_sklearn_binary.ipynb) | [보기](executed/decision/02_sklearn_binary.ipynb) | LogReg | Yelp 이진화 (별 4·5개는 1, 별 1·2개는 0, 별 3개 제외) |
| 3 | [softmax와 별점 분류](decision/03_sklearn_multiclass/03_sklearn_multiclass.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/03_sklearn_multiclass/03_sklearn_multiclass.ipynb) | [보기](executed/decision/03_sklearn_multiclass.ipynb) | LogReg (multinomial 자동) | Yelp 5클래스 (별점 0-4) |
| 4 | [사전학습된 BERT와 pipeline](decision/04_bert_pipeline/04_bert_pipeline.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/04_bert_pipeline/04_bert_pipeline.ipynb) | [보기](executed/decision/04_bert_pipeline.ipynb) | DistilBERT (추론) | 간단 영어 예시 문장 |
| 5 | [토크나이저와 datasets](decision/05_tokenizer_datasets/05_tokenizer_datasets.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/05_tokenizer_datasets/05_tokenizer_datasets.ipynb) | [보기](executed/decision/05_tokenizer_datasets.ipynb) | DistilBERT (추론) | Yelp (datasets 라이브러리 해부) |
| 6 | [BERT 파인튜닝](decision/06_bert_binary_softmax/06_bert_binary_softmax.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/06_bert_binary_softmax/06_bert_binary_softmax.ipynb) | [보기](executed/decision/06_bert_binary_softmax.ipynb) | DistilBERT 파인튜닝 | Yelp 이진화 |
| 7 | [BERT를 이용한 별점 분류](decision/07_bert_multiclass/07_bert_multiclass.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/07_bert_multiclass/07_bert_multiclass.ipynb) | [보기](executed/decision/07_bert_multiclass.ipynb) | DistilBERT 파인튜닝 | Yelp 5클래스 |
| 8 | [한국어 BERT 파인튜닝](decision/08_ko_binary/08_ko_binary.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/08_ko_binary/08_ko_binary.ipynb) | [보기](executed/decision/08_ko_binary.ipynb) | klue/bert-base | NSMC (네이버 영화 리뷰) |
| 9 | [한국어 뉴스 주제 분류](decision/09_ko_multiclass/09_ko_multiclass.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/09_ko_multiclass/09_ko_multiclass.ipynb) | [보기](executed/decision/09_ko_multiclass.ipynb) | klue/bert-base | KLUE-YNAT (뉴스 7분류) |
| 10 | [토크나이저 학습](decision/10_tokenizer_training/10_tokenizer_training.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/10_tokenizer_training/10_tokenizer_training.ipynb) | [보기](executed/decision/10_tokenizer_training.ipynb) | (토크나이저 학습 전용) | NSMC text subset |
| 11 | [BERT 사전학습](decision/11_ko_bert_pretrain/11_ko_bert_pretrain.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/11_ko_bert_pretrain/11_ko_bert_pretrain.ipynb) | [보기](executed/decision/11_ko_bert_pretrain.ipynb) | 작은 BERT (직접, scratch) | 한국어 Wikipedia 문단 50만 개 (`wikimedia/wikipedia` 20231101.ko), NSMC 리뷰를 섞은 말뭉치와 비교 |
| 12 | [직접 만든 BERT의 파인튜닝](decision/12_ko_bert_classify/12_ko_bert_classify.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/12_ko_bert_classify/12_ko_bert_classify.ipynb) | [보기](executed/decision/12_ko_bert_classify.ipynb) | 11장 사전학습 BERT (Hub 에서 내려받음) + 분류 헤드 | NSMC 이진, 본체 3가지(사전학습 없음, 위키백과, 위키백과+리뷰)를 8장의 `klue/bert-base`와 비교 |
| 13 | [생성 모델을 이용한 분류 (Jev와 Kev)](decision/13_kev_decision/13_kev_decision.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/13_kev_decision/13_kev_decision.ipynb) | [보기](executed/decision/13_kev_decision.ipynb) | Jev (OpenRouter API), Kev-0.8B (Qwen3.5 + LoRA, 불러와 쓰기만) | Yelp 이진 804건, NSMC 1,000건 (학습 없이 판정) |
| 14 | [LoRA를 이용한 Kev 추가 학습](decision/14_kev_finetune/14_kev_finetune.ipynb) | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yoon-gu/hf-lang-101-decision-model/blob/main/decision/14_kev_finetune/14_kev_finetune.ipynb) | [보기](executed/decision/14_kev_finetune.ipynb) | Kev-0.8B 추가 학습 (LoRA와 포인터 헤드만 학습) | NSMC 5,000건으로 학습, 13장과 같은 문제로 평가, 온도 다시 맞추기 |

