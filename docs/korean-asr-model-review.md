# 한국어 STT 대체 모델 검토

## 목적

Hushline에서 한국어 인식 품질을 중요하게 고려할 때 Whisper 외에 사용할 수
있는 로컬 STT 모델을 조사하고, 현재 프로젝트와 `~/project/handy`의 Rust
추론 구조에 적용하기 적합한 후보를 정리한다.

## 결론

현재 적용 우선순위는 다음과 같다.

1. **Nemotron 3.5 ASR 0.6B**: 한국어, 속도, 타임스탬프, Handy 호환성을
   종합했을 때 첫 통합 후보
2. **Qwen3-ASR 0.6B/1.7B**: 배경음이 포함된 영상과 텍스트 정확도 비교를
   위한 품질 우선 후보
3. **SenseVoice Small INT8**: 저사양 CPU와 빠른 처리에 적합한 경량 후보

Parakeet TDT 0.6B v3는 multilingual 모델이지만 한국어를 지원하지 않으므로
한국어 중심 Hushline의 대체 모델로 사용하면 안 된다.

## 후보 비교

| 모델 | 한국어 | 장점 | 주요 제한 | 권장 역할 |
| --- | --- | --- | --- | --- |
| Nemotron 3.5 ASR 0.6B | 공식 지원 | 빠름, 스트리밍, 문장부호, token timestamp | 최신 모델이므로 실제 한국어 영상 검증 필요 | 첫 네이티브 대체 엔진 |
| Qwen3-ASR 0.6B | 공식 지원 | 다국어, 자동 감지, BGM 및 노래 입력 지원 | Handy GGUF 경로에는 timestamp 없음 | 텍스트 품질 비교 |
| Qwen3-ASR 1.7B | 공식 지원 | Qwen 계열 고품질 모델 | 무겁고 시스템 요구량이 큼 | 고성능 장치용 품질 모드 |
| SenseVoice Small INT8 | 공식 지원 | 매우 작고 빠름, CPU 추론 | 문장부호와 장시간 timestamp 보완 필요 | 저사양·고속 모드 |
| Whisper Large v3/Turbo | 공식 지원 | 검증된 다국어 품질과 생태계 | 상대적으로 무겁거나 느림 | 기준 모델 |
| Parakeet TDT 0.6B v3 | 미지원 | 유럽 언어에서 빠르고 정확함 | 한국어가 지원 언어에 없음 | 한국어 용도에서 제외 |

## 1. Nemotron 3.5 ASR 0.6B

현재 Hushline에 가장 먼저 시험할 만한 후보다.

### 장점

- 한국어 `ko-KR`가 공식적으로 transcription-ready 등급에 포함된다.
- 한국어 지정 및 자동 언어 감지를 모두 지원한다.
- 600M 파라미터로 비교적 가볍다.
- 문장부호가 포함된 텍스트를 생성한다.
- batch와 streaming inference를 지원한다.
- token 수준 timestamp를 지원한다.
- cache-aware streaming으로 이미 처리한 구간의 연산을 줄일 수 있다.
- Handy 카탈로그에 GGUF quantization과 `transcribe-cpp` capability가 이미
  등록되어 있다.

Handy의 로컬 카탈로그에는 다음 모델이 등록되어 있다.

```text
id: handy-computer/nemotron-3.5-asr-streaming-0.6b-gguf
architecture: parakeet
languages: en, es, fr, ..., ja, ko, ..., zh
streaming: true
language detection: true
timestamps: token
```

제공되는 크기는 대략 다음과 같다.

| Quantization | 파일 크기 |
| --- | ---: |
| Q4_K_M | 496 MB |
| Q5_K_M | 560 MB |
| Q6_K | 621 MB |
| Q8_0 | 751 MB |
| F16 | 1.28 GB |

### 공식 한국어 평가

공식 모델 카드의 FLEURS 평가에서 한국어는 WER 대신 CER로 측정된다.
언어를 `ko-KR`로 지정했을 때 streaming chunk 설정에 따라 대략 7.1~7.7%,
자동 감지에서는 대략 7.3~8.3% 수준이 보고되어 있다.

따라서 한국어 중심 작업에서는 자동 감지를 기본값으로 두더라도 사용자가
한국어를 선택한 경우 반드시 `ko-KR`를 명시적으로 전달하는 것이 좋다.

### Hushline 권장 설정

```text
기본 quantization: Q5_K_M 또는 Q6_K
정확도 우선: Q8_0
언어: ko-KR 명시
처리 방식: long-form chunk batch 또는 큰 streaming chunk
```

YouTube 변환에서는 실시간 지연보다 정확도가 중요하므로 80ms 같은 매우
짧은 streaming chunk보다 560ms~1.12초 설정이나 batch 처리를 우선 검토한다.

### 참고 자료

- NVIDIA 공식 모델 카드:
  <https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b>
- Handy 카탈로그:
  `~/project/handy/src-tauri/src/catalog/catalog.json`

## 2. Qwen3-ASR

Qwen3-ASR은 한국어 텍스트 품질과 복잡한 YouTube 오디오 대응 능력을 비교할
가치가 있는 후보다.

### 장점

- 0.6B와 1.7B 모델이 모두 한국어를 공식 지원한다.
- 자동 언어 감지를 지원한다.
- 일반 음성뿐 아니라 singing voice와 BGM이 포함된 노래도 입력 대상으로
  명시한다.
- 공식 구현은 offline 및 streaming inference를 지원한다.
- 공식 forced aligner를 사용하면 timestamp를 생성할 수 있다.
- Apache 2.0 라이선스다.

강의, 인터뷰뿐 아니라 배경 음악이나 효과음이 섞이는 YouTube 영상에서는
Whisper 및 Nemotron과 비교할 가치가 높다.

### Handy GGUF 경로

Handy 카탈로그에는 Qwen3-ASR 0.6B의 GGUF 모델이 등록되어 있다.

```text
id: handy-computer/Qwen3-ASR-0.6B-gguf
architecture: qwen3_asr
languages: zh, en, ..., ko, ..., ja, ...
language detection: true
streaming: false
timestamps: none
```

제공되는 크기는 대략 다음과 같다.

| Quantization | 파일 크기 |
| --- | ---: |
| Q4_K_M | 590 MB |
| Q5_K_M | 645 MB |
| Q6_K | 690 MB |
| Q8_0 | 850 MB |
| BF16/F16 | 약 1.57 GB |

Handy의 `transcribe-cpp` GGUF 경로는 통합이 쉽다는 장점이 있지만, 현재
카탈로그 capability에서는 streaming과 timestamp를 제공하지 않는다.

### Timestamp 제한

Qwen의 공식 timestamp 기능은 별도의 `Qwen3-ForcedAligner-0.6B`를 이용한다.
Handy GGUF 추론 결과만 사용하면 텍스트는 얻을 수 있지만 Hushline이 필요로
하는 segment timestamp는 별도로 생성해야 한다.

적용 순서는 다음이 적절하다.

1. Qwen3-ASR 0.6B GGUF로 한국어 텍스트 정확도를 비교한다.
2. Nemotron 또는 Whisper보다 확실한 품질 이점이 있는지 확인한다.
3. 이점이 있을 때 forced aligner 통합 또는 청크 단위 근사 timestamp를
   검토한다.
4. 고성능 장치에서만 1.7B 모델을 선택적으로 제공한다.

### 참고 자료

- Qwen 공식 저장소:
  <https://github.com/QwenLM/Qwen3-ASR>
- Qwen3-ASR 1.7B 공식 모델 카드:
  <https://huggingface.co/Qwen/Qwen3-ASR-1.7B>
- Handy 카탈로그:
  `~/project/handy/src-tauri/src/catalog/catalog.json`

## 3. SenseVoice Small INT8

SenseVoice는 빠른 CPU 추론이 필요한 사용자에게 적합한 경량 후보다.

### 장점

- 한국어, 일본어, 영어, 중국어, 광둥어를 공식 지원한다.
- 자동 언어 감지를 지원한다.
- 비자기회귀 encoder 구조를 사용해 추론이 빠르다.
- ONNX 및 libtorch export를 지원한다.
- Handy에서 `transcribe-rs`의 SenseVoice 엔진으로 이미 로드할 수 있다.
- Handy가 사용하는 INT8 모델은 약 152MB로 작다.
- `use_itn` 옵션으로 숫자 등의 inverse text normalization을 적용할 수 있다.

### 제한

- 한국어 전용 공개 비교 결과가 충분하지 않다.
- Whisper, Nemotron, Qwen보다 한국어 품질이 좋다고 바로 단정할 수 없다.
- 장시간 오디오의 문장부호와 timestamp 처리를 별도로 보완해야 할 수 있다.
- 모델 가중치의 라이선스와 attribution 조건을 배포 전에 확인해야 한다.

따라서 기본 고품질 엔진보다는 다음과 같은 별도 모드에 적합하다.

```text
Fast CPU
저사양 모드
빠른 초안 생성
```

### 참고 자료

- SenseVoice 공식 저장소:
  <https://github.com/FunAudioLLM/SenseVoice>
- Handy 모델 관리자:
  `~/project/handy/src-tauri/src/managers/model.rs`
- Handy 추론 관리자:
  `~/project/handy/src-tauri/src/managers/transcription.rs`

## 4. Parakeet TDT v3를 제외해야 하는 이유

`parakeet-tdt-0.6b-v3`는 multilingual 모델이지만 공식 지원 언어는 25개
유럽 언어다. 한국어, 일본어, 중국어는 포함되지 않는다.

따라서 다음 이유로 한국어 모델 선택지에 노출하면 안 된다.

- 한국어 tokenizer와 학습 지원을 보장하지 않는다.
- 언어 자동 감지가 한국어 지원을 의미하지 않는다.
- 지원하지 않는 한국어를 입력하면 잘못된 언어 또는 불안정한 텍스트를
  생성할 수 있다.

Nemotron 3.5 ASR은 내부적으로 Parakeet 계열 architecture를 사용하지만
한국어를 포함해 별도로 학습된 다국어 모델이므로 Parakeet TDT v3와 구분해야
한다.

### 참고 자료

- NVIDIA Parakeet TDT v3 공식 모델 카드:
  <https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3>

## Hushline 권장 모델 구성

제품에 모든 후보를 동등하게 노출하기보다 목적별 preset을 제공하는 것이
좋다.

```text
검증된 고품질
  Whisper Large v3 또는 Turbo

한국어 고속 + Timestamp
  Nemotron 3.5 ASR 0.6B Q5_K_M 또는 Q8_0

한국어 품질 비교
  Qwen3-ASR 0.6B Q8_0

고성능 장치용 품질 모드
  Qwen3-ASR 1.7B

저사양 CPU
  SenseVoice Small INT8
```

초기 제품 UI에서는 다음 세 가지 정도로 제한하는 것이 이해하기 쉽다.

| UI 이름 | 실제 모델 | 설명 |
| --- | --- | --- |
| Whisper | Whisper Turbo 또는 Large v3 | 검증된 범용 품질 |
| Korean Fast | Nemotron 3.5 ASR | 빠른 한국어와 타임스탬프 |
| Lightweight | SenseVoice INT8 | 저사양 CPU용 |

Qwen3-ASR은 내부 실험과 품질 비교를 마친 후 노출 여부를 결정한다.

## 한국어 품질 평가 방법

공식 benchmark만으로 Hushline에 가장 좋은 모델을 정할 수 없다. 실제
YouTube 입력과 유사한 고정 평가 세트를 만들어 비교해야 한다.

### 평가 데이터

- 깨끗한 1인 강의
- 2인 이상 인터뷰
- 빠른 일상 대화
- 배경 음악과 효과음이 있는 영상
- 실내 및 야외 소음
- 한국어와 영어가 섞인 기술 발표
- 고유명사, 제품명, 약어가 많은 영상
- 숫자, 날짜, 금액이 많은 영상
- 방언 또는 억양이 강한 영상
- 5분, 30분, 2시간 이상의 장시간 영상

### 평가 지표

- CER
- 띄어쓰기와 조사·어미 오류
- 문장부호 품질
- 숫자 및 날짜 정확도
- 영어 혼용 문장의 보존
- 인명과 전문용어
- 반복 및 hallucination
- 누락된 문장
- segment timestamp 오차
- real-time factor
- 최대 메모리 사용량
- 모델 로딩 시간
- 장시간 작업 안정성

한국어 CER 계산 시 띄어쓰기와 문장부호를 어떻게 정규화할지 명확히 해야
한다. 제품에서 띄어쓰기 품질이 중요하다면 정규화 CER 외에 원문 기준 CER와
띄어쓰기 오류율도 별도로 기록한다.

## 권장 실험 순서

1. 현재 Whisper Turbo 또는 Large v3 결과를 baseline으로 저장한다.
2. Nemotron 3.5 ASR Q5_K_M과 Q8_0을 비교한다.
3. Qwen3-ASR 0.6B Q8_0의 텍스트 정확도를 비교한다.
4. SenseVoice INT8로 속도와 저사양 CPU 성능을 측정한다.
5. 모델마다 한국어를 명시한 경우와 자동 감지를 비교한다.
6. 같은 audio chunk와 동일한 정규화 규칙을 사용해 CER를 계산한다.
7. 품질뿐 아니라 메모리, 속도, timestamp와 장시간 안정성을 함께 평가한다.

## 최종 권고

Hushline의 첫 번째 Whisper 대체 모델로는 **Nemotron 3.5 ASR 0.6B**가 가장
적합하다. 한국어가 공식 고품질 지원 범위에 있고, Handy의 GGUF 카탈로그와
`transcribe-cpp` 경로를 활용할 수 있으며, 장시간 영상에 중요한 timestamp도
지원하기 때문이다.

**Qwen3-ASR 0.6B**는 배경음이 섞인 YouTube 영상과 텍스트 정확도에서 강력한
비교 후보지만, Handy GGUF 경로의 timestamp 제한을 먼저 고려해야 한다.

**SenseVoice Small INT8**는 기본 품질 모델보다 빠른 CPU/저사양 모드로
제공하는 것이 적절하다.
