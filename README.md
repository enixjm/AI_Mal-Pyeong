# 2025 국립국어원 AI 말평 경진대회 · 한국문화 질의응답

**KUNLP · 가 유형 1위 (75.51점) · 대상(문화체육관광부 장관상) 및 KT 특별상**

한국문화 질의응답 과제에 제출한 KUNLP 팀의 추론 코드입니다. [Midm-2.0-Base-Instruct-KorQA](https://huggingface.co/GYJeong/Midm-2.0-Base-Instruct-KorQA)를 사용하며, 문항 유형에 따라 답변 후보를 선별하거나 설명문을 생성합니다.

[대회 안내](https://kli.korean.go.kr/taskOrdtm/taskList.do?clCd=END_TASK&subMenuId=sub01&taskOrdtmId=180) · [공식 리더보드](https://kli.korean.go.kr/taskOrdtm/taskLeaderBoard.do?clCd=END_TASK&subMenuId=sub04&taskOrdtmId=180) · [수상 결과](https://kli.korean.go.kr/benchmark/taskBoardsOrdtm/boardsOrdtm/noticeView.do?boardOrdtmId=&recordId=472) · [실험 상세](https://enixjm.github.io/projects/korean-culture-qa/) · [KUNLP 원본 저장소](https://github.com/KUNLP/AI_Mal-Pyeong)

## 문항 유형별 추론

[main.py](main.py)는 입력 JSON의 `input.question_type`에 따라 처리 모듈을 선택합니다. 아래 점수는 대회 최종 평가 394문항에 대한 결과입니다.

| 유형 | 추론 방식 | 평가 지표 | 점수 |
| --- | --- | --- | ---: |
| [선다형](processors/multiple_choice_processor.py) | 5개 응답에서 선택된 보기만 남겨 재추론합니다. 최다 득표가 동률이면 해당 보기끼리 다시 비교합니다. | Accuracy | 87.56 |
| [단답형](processors/short_answer_processor.py) | 5개 후보 중 생성 확률이 평균 이상인 답을 추려 최종 답을 선택합니다. 배열·나열 문항은 순서를 별도로 추론합니다. | Exact Match | 78.43 |
| [서술형](processors/descriptive_processor.py) | GRPO로 학습한 모델에 분야, 세부 영역, 주제어와 답변 예시를 함께 제시합니다. | 세 지표 평균 | 60.54 |

## 실행 방법

Python 3.12, [uv](https://github.com/astral-sh/uv), CUDA 지원 GPU를 기준으로 합니다. [model_handler.py](model_handler.py)는 처음 실행할 때 Hugging Face에서 모델을 내려받고 `bitsandbytes`로 8비트 양자화해 불러옵니다.

```bash
git clone https://github.com/enixjm/AI_Mal-Pyeong.git
cd AI_Mal-Pyeong
uv sync --locked --python 3.12
mkdir -p data/outputs
uv run main.py
```

기본 설정으로 실행하면 [검증 문항 98개](data/inputs/korean_culture_qa_V1.0_dev+.json)를 읽고 각 문항의 `output.answer`에 예측값을 담아 새 JSON 파일로 저장합니다.

| 옵션 | 설명 | 기본값 |
| --- | --- | --- |
| `-i`, `--input` | 입력 JSON | `./data/inputs/korean_culture_qa_V1.0_dev+.json` |
| `-o`, `--output` | 예측 결과 JSON | `./data/outputs/predicts.json` |
| `-d`, `--device` | GPU 번호 | `0` |

시험 문항을 처리하려면 입력과 출력 경로를 지정합니다.

```bash
uv run main.py \
  -i data/inputs/korean_culture_qa_V1.0_test+.json \
  -o data/outputs/test_predictions.json \
  -d 0
```

## 서술형 답변 비교 실험

대회에서 제공한 589문항은 학습 491문항과 검증 98문항으로 나뉩니다. 서술형 학습 문항 110개 중 5개를 프롬프트 예시로 사용하고 나머지 105개로 [verl](https://github.com/verl-project/verl)에서 GRPO 학습을 진행했습니다.

서술형 검증 23문항에서 GRPO와 프롬프트 개선을 함께 적용했을 때 세 지표 평균이 57.82점에서 **61.73점**으로 3.91점 상승했습니다.

| 설정 | ROUGE-1 | BERTScore | BLEURT | 평균 |
| --- | ---: | ---: | ---: | ---: |
| Base | 44.87 | 72.95 | 55.63 | 57.82 |
| Base + Prompt | 47.54 | 73.44 | 55.54 | 58.84 |
| GRPO | 47.26 | 74.22 | 57.13 | 59.54 |
| **GRPO + Prompt** | **50.30** | **75.57** | **59.34** | **61.73** |

이 저장소에는 추론 코드와 입력 데이터가 담겨 있습니다. GRPO 학습 스크립트는 포함하지 않았습니다.
