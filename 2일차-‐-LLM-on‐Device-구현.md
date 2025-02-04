### 모델 다운로드

⇒ 우선 최신 모델을 사용 → 이후에 다양한 모델을 비교할 예정!

<img width="1041" alt="1" src="https://github.com/user-attachments/assets/7298f998-75c8-408e-92b8-598e3dad097a" />


### Dependency 추가

1. **Gradle com.google.mediapipe:tasks-genai 라이브러리 추가**
 
<img width="395" alt="2" src="https://github.com/user-attachments/assets/4bc9850e-ffd3-47d4-b53a-3a31190694be" />

2. **Manifest native OpenCL 라이브러리 추가**
    
<img width="733" alt="3" src="https://github.com/user-attachments/assets/2975a3ae-7a3e-4c6e-8371-152787ac0e93" />
    

- 참고
    
    [LLM Inference guide for Android  |  Google AI Edge  |  Google AI for Developers](https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference/android#dependencies)
    

### LLM Model ( gemma 2 ) Device 저장

⇒ 모델의 크기가 매우 크기 때문에, `adb` 명령어를 사용하여 테스트 디바이스에 모델을 삽입해야함!

⇒ 배포 시에는 서버에 있는 모델을 호스트하여 런타임에 다운로드

<img width="889" alt="4" src="https://github.com/user-attachments/assets/b1271335-10a1-4b65-ad23-d0c8221c5975" />


<aside>

💡**ADB란?**

ADB( **Android Debug Bridge** ) : **Android 기기와 컴퓨터 간의 통신을 돕는 명령줄 도구**

</aside>

- ADB 의 push 명령어를 통해 컴퓨터에 존재하는 LLM 모델을 테스트 기기로

<img width="318" alt="5" src="https://github.com/user-attachments/assets/e47f9357-6fb6-4611-9892-02ffe9daf81d" />


- HomeBrew 를 통해 `adb` CLI 를 갖는 툴킷 다운로드

```bash
brew install android-platform-tools
```

- adb CLI 를 통해 laptop 에 존재하는 모델을 테스트 디바이스에 전달

```bash
% adb push /Users/ryu/Desktop/gemma2-2b-it-gpu-int8.bin /data/local/tmp/llm/gemma2-2b-it-gpu-int8.bin
[  0%] /data/local/tmp/llm/gemma2-2b-i...2-04 오전 11.25.15.png: 73%
```
<img width="1004" alt="6" src="https://github.com/user-attachments/assets/23b8739f-8897-4312-99a4-a80645286d76" />



- GPU 모델 실행 결과

<img width="771" alt="7" src="https://github.com/user-attachments/assets/16d5ad79-43f5-4c8a-a3fe-e8d18f9d30f4" />

⇒ `generateResponseAsync` 함수 사용시에 문제가 있었음

→ `generateResponse` 함수로 대체 → 어떤 문제가 있었는지 아직 파악 x

### 결과

1. 한국어로 해달라고 하지 않으면 영어로 답변
2. 한국어 요청과 영어 요청의 퀄리티 차이가 큼
    
    → 결과를 번역하거나 
    
    → 번역을 위한 툴을 추가해야 
    
    - `LoRA`를 사용하는 것도!
3. 다른 모델들도 실험해봐야 할 것 같다!


    <img src="https://github.com/user-attachments/assets/eb95e21d-c2e5-45ef-9f8f-36b26d06f38d" width=500 />
  
    <img src="https://github.com/user-attachments/assets/a0a44a90-32ce-431c-8d75-3288b25761a0" width=500  />
    <img src="https://github.com/user-attachments/assets/bef70f52-3f74-4eb1-9cb9-e429396f9213" width=500 />
  

    <img src="https://github.com/user-attachments/assets/5e2f003c-2dea-474f-bd20-b73da7afe72f" width=500  />

