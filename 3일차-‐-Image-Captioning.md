## Image Captioning!

⇒ 이미지를 입력받아, 해당 내용을 설명하는 문장을 생성하는 기술

⇒ 컴퓨터 비전 + 자연어 처리

- CV :  컴퓨터가 이미지와 비디오를 이해하고 해석하는 기술
- NLP : 컴퓨터가 인간의 언어(텍스트, 음성)를 이해하고 생성하는 기술

< 핵심 기술 >

- 이미지 특징 추출(Image Feature Extraction)
    
    ⇒ CNN(Convolutional Neural Network)을 사용하여 이미지의 중요한 특징을 추출합니다.
    
- 문장 생성(Sequence Generation)
    
    ⇒ RNN(Recurrent Neural Network) 계열 모델을 사용하여 특징을 기반으로 문장을 생성합니다.
    
- 어텐션 메커니즘(Attention Mechanism, 선택 사항)
    
    ⇒ 이미지의 특정 부분에 집중하여 문장을 더 정확하게 생성하기 위해 사용됩니다.
    
    [[밑바닥부터 이해하는 어텐션 메커니즘(Attention Mechanism)](https://glee1228.tistory.com/3)](https://glee1228.tistory.com/3)
    
- Transformer 기반 모델
    
    ⇒ 문장의 모든 단어를 한 번에 처리하고 가장 중요한 단어 간의 관계를 찾아내는 아키텍처
    
    [[트랜스포머 모델이란 무엇인가? (1) | NVIDIA Blog](https://blogs.nvidia.co.kr/blog/what-is-a-transformer-model/)](https://blogs.nvidia.co.kr/blog/what-is-a-transformer-model/)
    

## Azure Computer Vision

⇒ 비교적 자세한 술어 표현 cf ) Google, Amazon

⇒ 상세한 API 문서

[[Image Analysis - REST API (Azure Azure AI Services)](https://learn.microsoft.com/en-us/rest/api/computervision/image-analysis?view=rest-computervision-v4.0-preview%20(2023-04-01))](https://learn.microsoft.com/en-us/rest/api/computervision/image-analysis?view=rest-computervision-v4.0-preview%20(2023-04-01))

1. key와 endpoint 발급
    
![11](https://github.com/user-attachments/assets/176c9f0a-ee40-4630-81a0-2feba5e15914)

    
2. Request
    1. Image URL
    2. features
        
        ⇒ 어떤 기능을 사용할 것인지 → denseCaptions
        
    3. language
    4. gender-neutral-caption 
        
        ⇒ 성별을 특정할 것인지
        
3. Response
    
    ```kotlin
    "denseCaptionsResult": {
        "values": [
          {
            "text": "a man driving a tractor in a farm",
            "confidence": 0.535620927810669,
            "boundingBox": {
              "x": 0,
              "y": 0,
              "w": 850,
              "h": 567
            }
          },
          {
          ...
    ```
    
4. 결과

![성공](https://github.com/user-attachments/assets/e2761368-08ac-4de8-bc27-a0a43f402c34)

