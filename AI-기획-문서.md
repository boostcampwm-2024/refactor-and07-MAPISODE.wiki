<aside>
💡

사용자가 제공한 사진을 바탕으로 이야기를 만들어주는 기능

</aside>

## 1. 기능 기획 배경

- '에피소드( 이야기, 추억 ) 저장'이라는 본래의 정체성을 강화
    
    → 이미지의 저장을 넘어 서사를 저장
    
- 사용자의 기록 부담을 완화

## 2. 핵심 기능

### AI 텍스트 추천 기능

1. 컨텐츠 입력
    - 사진 업로드 (갤러리/카메라)
    - 위치 정보 자동 수집
    - 시간 정보 추출
2. Image Caption 생성
    - Vision AI 활용 이미지 분석
    - 장면 묘사 텍스트 생성
3. 스토리 텍스트 생성
    - 수집된 정보 통합 분석
    - 문맥에 맞는 스토리 제안
    - 사용자 취향 학습 및 반영

## 3. 기술 구현 세부사항

- Image Caption
    - ~~Google Cloud Vision~~
    - Azure Computer Vision
    - ~~Media Pipe~~
- LLM for Story
    - Media Pipe - Gemma
- Translation API
    - ML Kit
    - ~~Android TranslationManager~~

## 4. 기대 효과

- 사용자 기록 부담 감소
- 앱 정체성 강화
- 사용자 참여도 증가
- 콘텐츠 품질 향상

## 5. 향후 계획

- 프롬프트 리팩토링
- 다양한 문체 옵션 제공
- 모델 학습