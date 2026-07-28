# Handy STT 구현 적용 검토

## 목적

이 문서는 Rust 내부에서 Whisper 및 여러 API를 이용해 STT를 수행하는
`~/project/handy` 프로젝트와 Hushline의 현재 구현을 비교하고, Hushline에
적용할 가치가 있는 구조와 기능을 우선순위별로 정리한다.

조사 기준은 로컬에 있는 다음 코드다.

- Hushline: `~/project/youtube-whisper-stt`
- Handy: `~/project/handy`

## 요약

Hushline은 현재 Python `whisper` 또는 외부 `whisper-cli` 프로세스를 실행해
STT를 수행한다. 구현이 단순하다는 장점이 있지만 Python 설치, 실행 파일
탐색, 환경 변수, CLI 출력 형식에 강하게 의존한다.

Handy는 다음 기능을 Rust 애플리케이션 내부에서 관리한다.

- `transcribe-cpp`를 이용한 Whisper 계열 네이티브 추론
- `transcribe-rs`를 이용한 Parakeet, Moonshine, SenseVoice 등의 ONNX 추론
- 모델 카탈로그, 다운로드, 무결성 검증, 취소 및 재개
- 모델 로딩 상태와 메모리 수명 관리
- 모델별 언어 감지, 번역, 스트리밍 capability 관리
- OpenAI 호환 API와 로컬 모델 등을 이용한 선택적 후처리

Hushline에는 다음 순서로 적용하는 것이 적절하다.

1. 실행 중 작업 취소
2. 안전한 모델 다운로드와 저장
3. 추론 포트 분리
4. `transcribe-cpp` 기반 네이티브 Whisper
5. 장시간 오디오 청크 처리
6. 모델 capability와 카탈로그
7. 대체 STT 엔진과 선택적 AI 후처리

Handy는 짧은 마이크 녹음을 중심으로 설계되어 있으므로 전체 PCM을
`Vec<f32>`로 읽는 batch 처리와 VAD 파이프라인을 장시간 YouTube 영상에
그대로 이식해서는 안 된다.

## 현재 구현과 Handy의 차이

| 영역 | Hushline | Handy |
| --- | --- | --- |
| Whisper 실행 | Python `whisper` 또는 외부 `whisper-cli` | Rust 내부 `transcribe-cpp` |
| 대체 STT | 없음 | Parakeet, Moonshine, SenseVoice 등 |
| GPU 가속 | 설치된 외부 도구 설정에 의존 | macOS Metal, Windows/Linux Vulkan |
| 모델 관리 | Python Whisper 캐시에 간접 위임 | 앱 내부 카탈로그와 모델 관리자 |
| 무결성 검증 | 없음 | SHA-256 검증 |
| 다운로드 재개 | 없음 | `.partial`과 HTTP Range 사용 |
| 작업 취소 | 대기 큐 항목 제거만 가능 | 다운로드 및 스트리밍 취소 상태 관리 |
| 모델 재사용 | 프로세스마다 로드 | 로드된 세션 재사용 및 유휴 시 해제 |
| capability | 고정 모델 이름 목록 | 언어, 번역, 자동 감지, 스트리밍 등 |
| 후처리 | 없음 | LLM/API 및 Apple Intelligence |

## 우선순위

| 우선순위 | 항목 | 기대 효과 |
| --- | --- | --- |
| P0 | 실행 중 작업 취소 | 긴 다운로드와 STT를 안전하게 중단 |
| P0 | 모델 다운로드 관리자 | 중단, 손상, 중복 다운로드 방지 |
| P1 | `InferencePort`와 네이티브 Whisper | Python/CLI 의존 제거와 GPU 가속 |
| P1 | 장시간 오디오 청크 처리 | 제한된 메모리, 정확한 진행률과 타임스탬프 |
| P1 | 모델 카탈로그와 capability | 여러 엔진과 모델을 일관되게 표현 |
| P2 | Parakeet 등 대체 엔진 | CPU 환경을 위한 빠른 선택지 |
| P2 | AI 후처리 | 문장 정리, 요약, 번역 등 파생 결과 생성 |

## 1. 실행 중 작업 취소

현재 `process_video`는 Tauri의 `spawn_blocking` 안에서 메타데이터 조회,
다운로드, 오디오 변환, STT를 순차 실행한다. 프런트엔드에서 대기 중인 큐
항목은 제거할 수 있지만, 이미 시작한 백엔드 작업을 중단할 방법은 없다.

다음 구조를 권장한다.

```text
JobRegistry
  └─ JobId
      ├─ CancellationToken
      ├─ Stage
      └─ Option<Child>
```

- 큐 항목 생성 시 백엔드 `JobId`도 함께 생성한다.
- `yt-dlp`, FFmpeg, 외부 Whisper를 실행할 때 `Child`를 등록한다.
- 취소 요청이 오면 cancellation token을 설정하고 실행 중인 child process를
  종료한다.
- 다운로드, 추론, 결과 저장의 각 경계에서 취소 여부를 확인한다.
- 정상 완료, 오류, 취소 등 모든 종료 경로에서 작업 상태를 정리한다.
- 네이티브 엔진으로 전환한 이후에도 동일한 작업 API를 유지한다.

Handy의 cancellation token과 RAII cleanup guard는 이 상태 관리에 참고할
가치가 높다.

## 2. 안전한 모델 다운로드

현재 Hushline은 Python에서 `whisper.load_model()`을 실행해 모델 다운로드를
간접적으로 유발한다. 따라서 앱이 다운로드 파일, 네트워크 요청, 검증,
취소를 직접 통제하지 못한다.

Handy에서 참고할 기능은 다음과 같다.

- 완성 파일과 별도의 `.partial` 파일 사용
- HTTP Range를 이용한 중단 다운로드 재개
- 서버가 Range 요청을 무시하면 부분 파일을 제거하고 처음부터 재시작
- 응답의 Content-Length와 실제 파일 크기 비교
- 카탈로그에 기록된 SHA-256 체크섬 검증
- 검증 완료 후 최종 경로로 원자적 rename
- 진행 이벤트를 약 100ms 간격으로 제한
- 취소할 때 부분 파일을 보존해 다음 요청에서 재개
- 오류나 조기 반환에서도 다운로드 상태를 정리하는 RAII guard

모델은 Python Whisper 공용 캐시를 직접 조작하기보다 Hushline의 앱 데이터
디렉터리에서 독립적으로 관리하는 편이 안전하다. 사용자 제공 모델과 앱이
관리하는 모델도 구분해야 한다.

## 3. 백엔드 포트 분리

현재 `ToolchainPort`에는 동영상 다운로드, 파일시스템, 모델 관리, STT가
함께 포함되어 있다. 네이티브 엔진과 여러 모델 소스를 추가하기 전에
책임별 포트로 분리하는 것이 좋다.

```text
VideoSourcePort
  ├─ metadata
  └─ download_audio

AudioPreparationPort
  ├─ probe
  ├─ normalize
  └─ split

InferencePort
  ├─ load_model
  ├─ unload_model
  ├─ transcribe_chunk
  └─ capabilities

ModelRepositoryPort
  ├─ catalog
  ├─ download
  ├─ cancel_download
  ├─ verify
  └─ delete

ResultRepositoryPort
  ├─ find
  └─ save
```

기존 Python/CLI 구현을 첫 번째 `InferencePort` 어댑터로 옮기고,
`transcribe-cpp` 구현을 두 번째 어댑터로 추가하면 점진적으로 전환할 수
있다.

## 4. Rust 네이티브 Whisper

`transcribe-cpp`를 이용한 네이티브 어댑터를 추가하면 다음 의존성을 줄일
수 있다.

- Python 환경
- `openai-whisper` 패키지
- 별도 `whisper-cli`
- CLI 로그 문자열 파싱
- `WHISPER_MODEL_PATH` 환경 변수

플랫폼별 backend는 Handy와 같은 방향을 검토할 수 있다.

- macOS: Metal
- Windows x86_64: Vulkan 및 동적 CPU backend
- Linux: Vulkan 및 동적 CPU backend
- 지원되지 않는 환경: portable CPU fallback

동일한 모델로 큐 항목을 연속 처리할 때는 모델과 세션을 메모리에 유지하고,
다음 경우에만 다시 로드하는 것이 좋다.

- 사용자가 모델을 변경한 경우
- 모델이 삭제된 경우
- 추론 엔진이 panic 또는 복구 불가능한 오류를 낸 경우
- 설정된 유휴 시간이 지난 경우
- 메모리 절약 모드가 활성화된 경우

Handy처럼 엔진 호출의 panic을 격리하고 손상 가능성이 있는 세션을 다시
사용하지 않는 방어도 고려할 수 있다.

## 5. 장시간 오디오 처리

Handy의 batch API는 전체 PCM을 `Vec<f32>`로 전달한다. 짧은 받아쓰기에는
적합하지만 장시간 영상에서는 메모리 사용량이 커지고, 후반부 실패 시 전체
작업을 다시 해야 한다.

Hushline에는 별도의 long-form pipeline이 필요하다.

```text
YouTube URL
  → 16 kHz mono 오디오
  → 고정 길이 청크 또는 음성 구간
  → 청크별 네이티브 추론
  → 원본 시간축을 기준으로 segment 병합
  → 부분 결과 checkpoint
  → 최종 transcript 및 JSON
```

구체적인 권장 사항은 다음과 같다.

- 전체 오디오를 Rust 메모리에 올리지 않는다.
- 30~60초 단위 청크와 짧은 overlap을 사용한다.
- overlap 구간에서 중복 문장을 제거한다.
- 청크의 시작 시간을 segment timestamp에 더한다.
- 완료한 청크 결과를 즉시 checkpoint 파일에 저장한다.
- 실패하거나 앱을 재시작해도 완료된 청크 이후부터 재개한다.
- 청크 수와 오디오 시간을 이용해 실제 STT 진행률을 계산한다.
- 최종 결과에는 문자열 timestamp가 아니라 숫자 `start_ms`, `end_ms`를
  저장한다.

Silero VAD는 연산량을 줄이는 데 도움이 될 수 있지만 침묵을 단순 삭제하면
원본 영상 타임스탬프가 틀어진다. VAD 구간과 원본 시간축의 매핑을 유지할
수 있을 때만 적용해야 한다.

## 6. 모델 카탈로그와 capability

현재 모델은 `tiny`, `base`, `small`, `medium`, `large` 문자열 목록으로
고정되어 있다. 다음 필드를 가진 모델 카탈로그로 확장하는 것이 좋다.

```rust
struct ModelDescriptor {
    id: String,
    display_name: String,
    engine: EngineType,
    source: ModelSource,
    files: Vec<ModelFile>,
    supported_languages: Vec<String>,
    supports_language_detection: bool,
    supports_language_selection: bool,
    supports_translation: bool,
    timestamp_granularity: TimestampGranularity,
    speed_score: Option<f32>,
    accuracy_score: Option<f32>,
    recommended: bool,
}
```

모델의 실제 capability를 기준으로 UI를 구성해야 한다.

- 자동 감지를 지원하지 않으면 `자동 감지`를 숨기거나 fallback 언어를
  선택한다.
- 번역을 지원하는 모델에만 번역 옵션을 노출한다.
- 모델이 지원하는 언어만 선택할 수 있게 한다.
- 모델별 timestamp 수준을 결과 형식에 반영한다.
- 다운로드 크기, quantization, 권장 시스템 환경을 표시한다.

현재 `whisper-cli` 분기에서는 UI에서 선택한 모델 이름을 사용하지 않고
단일 `WHISPER_MODEL_PATH`를 참조한다. 이 경우 사용자가 선택한 모델과 실제
모델이 달라도 결과 JSON에는 선택한 모델 이름이 기록될 수 있다. 네이티브
전환 전이라도 모델별 경로를 명시적으로 매핑해야 한다.

## 7. 대체 STT 엔진

Handy는 `transcribe-rs`를 통해 여러 ONNX 기반 엔진을 지원한다. Hushline은
처음부터 모든 모델을 노출하기보다 다음 순서가 적절하다.

1. Whisper GGML/GGUF와 `transcribe-cpp`
2. Parakeet V3
3. 실제 사용자 요구가 확인된 언어 특화 모델

Parakeet은 CPU 환경에서 빠른 선택지가 될 수 있다. 다만 모델마다 자동
언어 감지, 언어 선택, 번역, 타임스탬프 지원 여부가 다르므로 멀티엔진
추가보다 capability 구조가 먼저 구현되어야 한다.

## 8. AI 후처리

Handy는 OpenAI 호환 API, OpenRouter, Anthropic 계열 설정, 로컬 Ollama
호환 endpoint, Apple Intelligence 등을 이용한 후처리를 제공한다.

Hushline에서는 원본 STT와 분리된 선택적 파생 결과로 다음 기능을 제공할 수
있다.

- 문장부호, 띄어쓰기 및 오탈자 정리
- 문단 분리
- 강의 노트 또는 회의록 생성
- 챕터와 요약 생성
- 번역본 생성
- 구조화된 JSON 생성

장시간 transcript 전체를 한 번에 API로 보내면 context limit과 비용 문제가
생기므로 다음과 같은 계층적 처리가 필요하다.

```text
segment 묶음별 후처리
  → 중간 요약
  → 전체 요약 및 챕터 병합
```

구현 시 다음 사항을 지켜야 한다.

- AI 후처리는 명시적인 opt-in으로 제공한다.
- 원본 transcript를 덮어쓰지 않는다.
- provider, model, prompt, 생성 시각을 결과 메타데이터에 기록한다.
- API 키는 일반 설정 JSON보다 OS keychain에 저장한다.
- HTTP timeout, rate limit, 재시도 정책을 둔다.
- 로컬 처리와 외부 전송의 개인정보 차이를 UI에 명확히 표시한다.

Handy의 provider 구조는 참고할 수 있지만 API별 요청 형식 차이와 secret
저장 방식은 별도로 검증해야 하므로 그대로 복사하지 않는다.

## 현재 구조에서 함께 개선할 항목

### 캐시 식별자

현재 저장 결과 조회는 사실상 URL만 비교한다. 같은 URL이라도 모델, 언어,
엔진 또는 추론 옵션이 다르면 별도의 결과가 되어야 한다.

권장 cache key:

```text
URL 또는 video ID
+ audio identity
+ engine ID와 버전
+ model ID와 checksum
+ language
+ transcription options
+ result schema version
```

강제 재실행 여부와 별개로 여러 설정의 결과를 함께 보존할 수 있도록
`result_id`를 만드는 것이 좋다.

### 원자적 결과 저장

JSON을 최종 파일에 직접 쓰면 앱 종료나 디스크 오류로 파일이 일부만 저장될
수 있다.

```text
result.tmp에 기록
  → flush
  → 필요 시 sync
  → result.hushline.json으로 rename
```

부분 청크 checkpoint도 같은 방식으로 저장한다.

### 로그 메모리 제한

현재 child process의 stdout과 stderr 전체를 메모리에 모은다. 긴 영상에서는
불필요하게 증가할 수 있으므로 오류 보고에 필요한 최근 로그만 고정 크기
ring buffer에 보관하는 것이 좋다.

### 구조화된 transcript segment

현재 transcript 이벤트는 CLI 출력에서 파싱한 문자열 timestamp를 전달한다.
네이티브 엔진 도입 시 다음과 같은 구조로 전환하는 것이 좋다.

```rust
struct TranscriptSegment {
    id: String,
    start_ms: u64,
    end_ms: u64,
    text: String,
    language: Option<String>,
    confidence: Option<f32>,
    chunk_index: u32,
    tentative: bool,
}
```

프런트엔드는 숫자 시간을 원하는 표시 형식으로 변환하고, SRT/VTT/JSON
export에서도 같은 데이터를 재사용할 수 있다.

### Python Whisper 설정

현재 Python Whisper 실행에는 `--fp16 False`가 항상 전달된다. 네이티브
엔진 전환 전까지 Python backend를 유지한다면 장치 탐지와 실제 지원 여부에
따라 fp16 또는 실행 장치를 선택해야 한다.

## 제안 구현 단계

### 1단계: 안정성

- `JobId`와 backend job registry 추가
- 실행 중 작업 취소 명령 추가
- child process 종료와 상태 정리
- atomic result write
- 캐시 식별자 개선
- bounded log tail 적용

### 2단계: 모델 관리

- `ModelRepositoryPort` 분리
- 모델 카탈로그 도입
- `.partial` 다운로드와 재개
- Content-Length 및 SHA-256 검증
- 다운로드 취소
- 앱 데이터 디렉터리 기반 모델 저장

### 3단계: 네이티브 Whisper

- `InferencePort` 분리
- 기존 Python/CLI 어댑터 이전
- `transcribe-cpp` 어댑터 추가
- 플랫폼별 Metal/Vulkan/CPU backend 설정
- 모델 session 재사용 및 유휴 해제
- 엔진 오류와 panic 격리

### 4단계: Long-form STT

- 오디오 probe와 청크 reader
- overlap 및 segment 병합
- 청크 기반 진행 이벤트
- checkpoint와 작업 재개
- 숫자 timestamp 기반 결과 schema
- Python/CLI와 네이티브 엔진의 품질 및 속도 비교

### 5단계: 확장

- Parakeet V3 검토
- 모델별 capability UI
- SRT/VTT export
- 선택적 AI 후처리
- 후처리 provider secret과 개인정보 설정

## 검증 기준

네이티브 엔진을 기본값으로 전환하기 전에 동일한 테스트 오디오 세트로 기존
Python Whisper와 비교해야 한다.

- 한국어, 영어 및 혼합 언어 정확도
- 자동 언어 감지
- 고유명사와 숫자
- 음악이나 배경 소음이 있는 영상
- 5분, 30분, 2시간 이상 영상
- Metal/Vulkan/CPU별 real-time factor
- 최대 메모리 사용량
- segment timestamp 오차
- 취소 응답 시간
- 중단 다운로드와 STT 재개
- 모델 손상 및 checksum 불일치 처리
- 앱 재시작 후 상태 복구

## 최종 권고

가장 높은 투자 대비 효과를 내는 순서는 다음과 같다.

```text
취소 가능한 작업
  → 안전한 모델 관리
  → transcribe-cpp 네이티브 Whisper
  → 장시간 청크 처리
  → capability 기반 멀티엔진
  → 선택적 AI 후처리
```

Handy의 모델 관리자와 엔진 수명주기 패턴은 적극적으로 참고하되, 마이크
받아쓰기용 전체 PCM/VAD 파이프라인은 Hushline의 장시간 영상 특성에 맞게
재설계해야 한다.
