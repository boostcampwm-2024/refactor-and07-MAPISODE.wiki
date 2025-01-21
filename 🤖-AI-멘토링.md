### AI 기능 추가 관련 논의

- AI 기능을 추가하는 것이 필요에 의한 것인지 아니면 외부적인 요구 때문인지 검토가 필요
- AI를 활용하는 것이 프로젝트의 핵심 기능인지, 보조 기능인지 판단하여 적절한 방향을 설정

### Mapisode와 유사한 서비스

- 포스퀘어(Foursquare)
    
    ![9B45A70F-A921-4F2D-B1C4-DB6F16D7D1EE](https://github.com/user-attachments/assets/7013270f-345a-403b-8922-de3dc4a23a19)
    
    - 포스퀘어(Foursquare) - [Foursquare](https://ko.wikipedia.org/wiki/%ED%8F%AC%EC%8A%A4%ED%80%98%EC%96%B4)
    - 사용자의 위치 기반으로 장소를 추천하는 서비스
    - 체크인 기능을 제공하여 사용자들의 방문 기록을 남김
    - Mapisode의 사진 공유 개념과는 차이가 있지만, 위치 기반 서비스라는 점에서 참고

### 유해 이미지 차단 서비스의 비용 문제

- 유해 이미지 판별 AI 모델을 도입할 경우, 사용자가 많아질수록 비용 증가가 예상
- AI 기반 콘텐츠 필터링은 API를 활용할 경우 트래픽에 따라 비용이 기하급수적으로 상승할 가능성이 있음
- 자체적인 온디바이스(On-Device) AI 모델을 활용하면 비용 절감 가능하지만, 성능과 정확도를 유지

### AI 서비스 활용과 실무적인 경험

- AI API를 사용하는 것만으로는 개발 실력 향상에 큰 도움이 되지 않음
    - 예: 단순히 프롬프트를 입력하고 결과를 받아오는 형태는 개발적 기여도가 낮음
- API와 SDK 활용
    - 기존 AI API와 SDK를 적용하는 것만으로는 커스텀 모델을 다루는 능력이 부족할 수 있음
    - AI를 깊이 이해하려면 모델 튜닝과 같은 세부적인 영역까지 학습이 필요

### 딥러닝 & 머신러닝 학습 여부

- 딥러닝/머신러닝을 깊이 있게 공부하려면 파이썬부터 시작하여 전반적인 모델 학습 및 튜닝 과정을 거쳐야 함
    - 그러나 이 과정은 상당한 시간이 필요하며, 석사 수준의 지식이 요구될 수 있음
- 대안
    - AI 모델을 직접 개발하는 것이 아니라, 기존 모델을 커스터마이징하고 튜닝하는 방향으로 접근
    - 온디바이스 AI 모델을 활용하여 워크플로우 구성 및 최적화를 목표

### 온디바이스 AI 모델 활용 및 연결

- LLAMA 및 기타 온디바이스 모델을 활용하여 AI 워크플로우 구성
    - AI 모델을 클라우드 API가 아닌 로컬 환경에서 실행하면 비용 절감 및 데이터 프라이버시 유지 가능.
- Text-to-Text 모델을 온디바이스에서 활용
    - 구글 연구팀의 [Text-to-Text Transfer Transformer](https://github.com/google-research/text-to-text-transfer-transformer) 모델을 활용하여 텍스트 기반 AI 시스템을 구축 가능.
    - [Text-to-Text Transfer Transformer](https://github.com/google-research/text-to-text-transfer-transformer)

### 온디바이스 AI 모델 및 오픈소스 도구

- 오픈소스 AI 모델 및 플랫폼 활용을 고려
    - [Dify.AI](https://dify.ai/) – 온디바이스에서 AI 모델 학습 가능
    - [n8n.io](https://n8n.io/) – 오픈소스 자동화 및 워크플로우 구축
    - [Ollama](https://ollama.com/) – 온디바이스에서 LLM(대형 언어 모델) 실행 가능
    - [Jan AI](https://jan.ai/) – 100% 오프라인 실행 가능한 AI 대체 모델
    - [Google Gemma 2](https://ai.google.dev/gemma/docs/model_card_2?hl=ko) – Google AI 모델 활용 가능
    - [Android용 LLM 추론 가이드](https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference/android?hl=ko) – 안드로이드에서 직접 AI 모델 실행하는 방법

### 비개발자 대상 자동화 API 생성 서비스

- AI 기술을 활용하여 비개발자도 쉽게 API를 생성할 수 있는 플랫폼
    - [Make.com](https://www.make.com/en) – 다양한 앱과 API를 자동으로 연결하여 워크플로우 구축 가능
    - 이러한 기술을 활용하면 비개발자도 API를 설정하고 활용할 수 있는 환경 구축 가능

### 안드로이드 개발의 한계와 대안

- 안드로이드 개발만으로는 장기적으로 개발자로서의 지속 가능성이 낮아질 가능성 존재
    - 모바일 앱 개발 외에도 AI 서비스 등으로 확장하는 것이 필요
- 온디바이스 AI를 활용한 앱 개발. 차별화된 기능 제공

### AI 사용 학습

- 최신 AI 모델 및 기술 동향 학습 필요
    - Microsoft Phi-4 – 마이크로소프트의 최신 소형 언어 모델
        - [Phi-4 소개](https://techcommunity.microsoft.com/blog/aiplatformblog/introducing-phi-4-microsoft%E2%80%99s-newest-small-language-model-specializing-in-comple/4357090)
        - [Phi-4 튜토리얼](https://www.datacamp.com/tutorial/phi-4-microsoft)

### 오픈소스 AI 모델의 역할

- 오픈소스 AI 모델은 기본적인 뇌 역할을 담당하는 기초 모델
    - 특정한 페르소나(persona) 설정을 통해 목표에 맞는 텍스트를 생성하도록 최적화 가능
    - 예: 텍스트 생성 모델에서 사용자 요청에 맞는 특정 스타일의 응답을 생성

### 온디바이스 AI 이미지 인식

- AI를 활용하여 이미지를 분석하고 해당 이미지가 무엇인지 판별하는 기능
    - 유해 이미지 필터링, 이미지 태깅 등의 기능 구현 가능
- 추가적으로 고려할 사항
    - AI 모델을 온디바이스에서 실행하여 개인정보 보호 강화 및 운영 비용 절감
    - 예: Google의 MediaPipe Solutions를 활용한 온디바이스 이미지 처리

---

- AI 기능 추가 여부는 비즈니스적 필요성과 비용 문제를 고려하여 결정해야 함
- 유해 이미지 필터링 기능을 AI 기반으로 구현하면 비용 증가가 예상되므로 온디바이스 AI 모델 활용 염두
- AI API를 단순히 호출하는 것은 실력 향상에 도움되지 않음
→ 온디바이스 AI 모델을 활용한 커스텀 워크플로우 구성
- 안드로이드 개발 외에도 AI 및 자동화 기술을 학습하여 지속 가능한 개발자로 성장할 필요 있음

---

### 💡결론

온디바이스 AI + 오픈소스 모델을 활용한 자동화