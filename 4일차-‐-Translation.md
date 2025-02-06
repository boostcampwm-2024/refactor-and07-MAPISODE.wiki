# 4일차 - Translation

날짜: 2025/02/06

## 후보

1. TranslationManager

[TranslationManager  |  Android Developers](https://developer.android.com/reference/android/view/translation/TranslationManager)

<img width="832" alt="스크린샷_2025-02-05_오후_1 29 47" src="https://github.com/user-attachments/assets/cd6ffb83-d4bb-4f42-a465-2ffc272cceae" />


2. ML Kit

[ML Kit  |  Google for Developers](https://developers.google.com/ml-kit)

- 이미 정의된 모델을 바탕으로 번역!
- 언어 쌍마다 다른 번역 모델 사용
- NMT 아키텍처 + Transformer
    - Encoder-Decoder 구조
        
        → 입력된 문자을 벡터로 변환
        
        → 변환된 벡터를 자연어로!
        
    - Attention 메커니즘
        
        → 어떤 부분에 집중할지 결정
        
    - Transformer
        
        → 단어들 간의 관계를 동시에! 고려!
        

## ML Kit - translation

- 옵션 설정
    
    ⇒ 옵션을 설정하면 그에 맞는 모델을 다운 받는다!
    
    ```kotlin
    val options = TranslatorOptions.Builder()
        .setSourceLanguage(TranslateLanguage.ENGLISH)
        .setTargetLanguage(TranslateLanguage.KOREAN)
        .build()
    val englishKoreanTranslator = Translation.getClient(options)
    ```
    
- Model 설정
    
    ⇒ 설정된 option을 바탕으로 모델을 다운받음!
    
    - 모델이 다운로드 되지 않은 상황에서 translate하게 되면 오류 발생!
    - model을 사용한 후에는 해제시켜야!!
    - downloadModelIfNeeded
        
        → 모델이 이미 있다면 다운로드 X
        
        → 오프라인 번역도 가능!!
        
    
    ```kotlin
    var conditions = DownloadConditions.Builder()
        .requireWifi()
        .build()
    englishGermanTranslator.downloadModelIfNeeded(conditions)
        .addOnSuccessListener {
        }
        .addOnFailureListener { exception ->
        }
    ```
    

### 결과

![Screenshot_2025-02-06_at_5 17 12_PM](https://github.com/user-attachments/assets/88ee39ad-42fd-4b5c-8808-5c213a50242b)


- 의미 없는 A
- 들고하는 → 들고 있는

![Screenshot_2025-02-06_at_5 28 33_PM](https://github.com/user-attachments/assets/ed8e3494-341f-4bc9-a8db-48f3d425d156)

- Character → 문자

### 번역 품질 올릴 방안

1. 문장 전처리
    - 대문자와 마침표
    - 불필요한 공백 제거
    - 문장 단위로 넣어주기
2. LLM을 이용한 문장 다듬기
3. 문단 혹은 문장 단위로 나눠서 번역하기
4. confidence 낮은 문장 제거하기
