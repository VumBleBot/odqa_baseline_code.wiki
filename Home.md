# ✍️ Welcome to the odqa_baseline_code wiki!
# Contributors
| ![스크린샷 2021-05-20 오후 6.05.18](https://i.imgur.com/9rYpzjS.png) | ![스크린샷 2021-05-20 오후 6.04.55](https://i.imgur.com/HYpUp39.png) | ![스크린샷 2021-05-20 오후 6.05.30](https://i.imgur.com/b265tZk.png) | ![스크린샷 2021-05-20 오후 6.05.40](https://i.imgur.com/sD2dhts.png) | ![스크린샷 2021-05-20 오후 6.05.06](https://i.imgur.com/XLqm43F.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| [김종헌](https://github.com/olenmg)                          | [구건모](https://github.com/ggm1207)                         | [김성익](https://github.com/SeongIkKim)                      | [이수연](https://github.com/sooyounlee)                      | [신지영](https://github.com/ebbunnim)                        |



# VumbleBot 소개

![범블봇](https://user-images.githubusercontent.com/46434838/118967865-2f0ca680-b9a6-11eb-9975-e5bd6ff793c0.gif)


`Open-Domain Question Answering` 다양한 주제에 대한 문서 집합으로부터 자연어 질의에 대한 답변을 찾아오는 task입니다. 이때 사용자 질의에 답변하기 위해 주어지는 지문이 따로 존재하지 않습니다. 따라서 사전에 구축되어있는 Knowledge Resource(본 글에서는 한국어 Wikipedia)에서 질문에 대답할 수 있는 문서를 찾는 과정이 필요합니다.     

VumbleBot은 ODQA 문제를 해결하기 위해 설계되었습니다. 질문에 관련된 문서를 찾아주는 **Retriever**, 관련된 문서를 읽고 간결한 답변을 내보내 주는 **Reader**가 구현되어 있습니다. 이 두 단계를 거쳐 만들어진 VumbleBot은 어떤 어려운 질문을 던져도 **척척 답변을 해주는 질의응답 시스템**입니다.     



# Project Readme
본 Repository를 활용하기 위한 가이드(Simple Use) 및 파일 트리(File Structure)에 관한 설명에 담겨있습니다. 
### [Fancy Readme](https://github.com/VumBleBot/odqa_baseline_code/blob/main/README.md)


# [EDA](https://github.com/VumBleBot/Group-Activity/tree/main/documents/EDA)
60612개의 한국어 wikipedia 데이터를 EDA한 노트북 파일들입니다.
![pic](https://i.imgur.com/WfJNbFA.png)

[1. 위키피디아 메타 정보 분석](https://github.com/VumBleBot/Group-Activity/blob/main/documents/EDA/wikidocs_eda.ipynb)

[2. 위키피디아 내부 중복 데이터 확인](https://github.com/VumBleBot/Group-Activity/blob/main/documents/EDA/wiki_duplication_EDA_EM.ipynb)

[3. 데이터 시각화](https://github.com/VumBleBot/Group-Activity/blob/main/documents/EDA/01-data_eda.ipynb)

[4. 예측값 후처리](https://github.com/VumBleBot/Group-Activity/blob/main/documents/EDA/prediction_post_processing.ipynb)

[5. 문서와 사용자 질의에 등장한 단어들의 상관관계 분석](https://github.com/VumBleBot/Group-Activity/blob/main/documents/EDA/%EC%A7%88%EB%AC%B8%EB%B0%8F%EC%A7%80%EB%AC%B8%EA%B0%84_%EB%8B%A8%EC%96%B4%EB%B9%88%EB%8F%84_%EC%83%81%EA%B4%80%EA%B4%80%EA%B3%84.md)

[6-1. 예측값 프로파일링1](https://github.com/VumBleBot/Group-Activity/blob/main/documents/EDA/predict_checker.ipynb)

[6-2. 예측값 프로파일링2](https://github.com/VumBleBot/Group-Activity/blob/main/documents/EDA/prediction_eda.ipynb)

[7. 예측과 정답 간의 상관관계 분석](https://github.com/VumBleBot/Group-Activity/blob/main/documents/EDA/predict_checker.ipynb)

# 논문 정리
Open Domain Question Answering에 필요한 논문들을 정리했습니다.

[1-1. DrQA(2017)_1](https://github.com/VumBleBot/Group-Activity/blob/main/documents/Paper%20Review/DrQA(2017)/Reading%20Wikipedia%20to%20Answer%20Open-Domain%20Questions%20ee1d0a87f67b4279a6638877d660c768.md)

[1-2. DrQA(2017)_2](https://github.com/VumBleBot/Group-Activity/blob/main/documents/Paper%20Review/DrQA(2017)/review.md)

[2. Cluster-Former(2020)](https://github.com/VumBleBot/Group-Activity/blob/main/documents/Paper%20Review/Cluster-Former(2020)/Cluster-Former%20Clustering-based%20Sparse%20Transformer%20e4271d1c0ad74d38b4374d31aab82336.md)

# [모델 아키텍처 조사](https://github.com/VumBleBot/Group-Activity/tree/main/documents/further_reading)
[1. Transformer](https://github.com/VumBleBot/Group-Activity/blob/main/documents/further_reading/0428_transformer.ipynb)

[2. Albert & Roberta](https://github.com/VumBleBot/Group-Activity/blob/main/documents/further_reading/0429_RoBERTa.ipynb)

[3. Bert & Elmo](https://github.com/VumBleBot/Group-Activity/blob/main/documents/further_reading/0427_bert_bart.md)

# [이슈 관리](https://github.com/VumBleBot/odqa_baseline_code/issues)
![zenhub를 통한 이슈관리](https://i.imgur.com/UDPFxw6.png)

# [Milestone](https://github.com/VumBleBot/odqa_baseline_code/milestones)
![마일스톤](https://i.imgur.com/vMq605g.png)
