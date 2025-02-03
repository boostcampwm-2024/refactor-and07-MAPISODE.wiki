### 참고 링크

[How to bring your AI Model to Android devices](https://android-developers.googleblog.com/2024/10/bring-your-ai-model-to-android-devices.html)

[Vision Studio](https://portal.vision.cognitive.azure.com/gallery/featured)

[GitHub - openai/CLIP: CLIP (Contrastive Language-Image Pretraining),  Predict the most relevant text snippet given an image](https://github.com/openai/CLIP?tab=readme-ov-file)

## Ai 기능 추가

⇒ 사용자가 등록한 사진들을 기반으로 하나의 에피소드( 이야기 )를 만들어주는 기능.

1️⃣ 사진 속 상황에 대한 설명 텍스트 추출

2️⃣ 추출된 텍스트와 장소, 시간 정보를 바탕으로 LLM을 사용하여 이야기 도출

### 1️⃣ 이미지에서 상황에 대한 텍스트 생성

- ~~Google AI 에서 제공하는 Framework 인 Media Pipe를 사용~~
    
    ⇒ 안드로이드 on-Device AI 를 지원해줌
    
- API 통신 ( Azure, MS )
- OpenSource( CLIP ) → api 뚫기

> Media Pipe → API 통신 → OpenSource 순으로 구현해보고 괜찮은 결과 선택!
> 

### 2️⃣ 텍스트를 넣어서 에피소드를 만들어주는 LLM

- Media Pipe 활용
- API 통신

> Media Pipe → API 통신 순으로 구현해보고 괜찮은 결과 선택!
> 

## 0203 활동

<aside>
💡

Media Pipe의 Object Detection을 사용하여 온디바이스 AI를 사용하려고 했으나, 

⇒ 낮은 정확도로 **기각**!

→ 여러 모델을 써봤지만 온디바이스의 한계가 명확했음.

→ 사진에 있는 명사 뿐만 아니라 동사도 뽑아야 하는데 이를 구현하는데 시간이 부족하다고 판단

</aside>

[Create the task](https://ai.google.dev/edge/mediapipe/solutions/vision/object_detector/android)

- 파싱
    
    <img width="376" alt="1" src="https://github.com/user-attachments/assets/0d3364ff-9f19-4a2f-be40-8420717c81df" />

    
    ```kotlin
    // 파싱 결과 객체
    data class Animal(
        val name: String,
        val score: Float,
        val left: Double,
        val top: Double,
        val right: Double,
        val bottom: Double
    )
    
    // 파서
    fun parse(str: String) : List<Animal>{
        val answer = mutableListOf<Animal>()
    
        val a = str.split("Detection").drop(1)
        val scoreRegex = Regex("\\d+\\.\\d+,\\s*\\d+\\.\\d+,\\s*\\d+\\.\\d+,\\s*\\d+\\.\\d+")
        val categoryRegex = Regex("""<Category\s+"([^"]+)"\s+\(displayName=\s*score=([\d.]+)""")
    
        for(st in a){
            val categoryMatch = categoryRegex.find(st)
            if(categoryMatch != null) {
                val (name, score) = categoryMatch.destructured
                val matches = scoreRegex.findAll(st)
                val dot = matches.first().value.split(", ").map { it.toDouble() }
                val animal = Animal(name, score.toFloat(), dot[0], dot[1], dot[2], dot[3])
                println(animal)
                answer.add(animal)
            }
        }
        return answer
    }
    ```
    
- 결과 이미지
    
    <img width="200" alt="2" src="https://github.com/user-attachments/assets/a5b2758b-62b2-4d31-b722-93e7abe716f2">
    <br><br>

    - 네 발 달린 동물의 score가 낮을 때, cow로 오판하는 경향성이 있음
    - 동물이 아닌 것들도 동물로 판단하는 경우가 있었음.
    - 무생물에 대한 판단의 정확도는 더 낮았음.

    <br>
    <img width="200" alt="3" src="https://github.com/user-attachments/assets/775577be-b14f-4212-b31e-510de85a7c90">
    <br><br>

    [참고 : Result 문자열](https://ai.google.dev/edge/mediapipe/solutions/vision/object_detector/android#create_the_task)

    <br>
    <img width="787" alt="4" src="https://github.com/user-attachments/assets/b4db7cae-a109-48e6-b68a-fab809f3e4e7" />
