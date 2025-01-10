## **1️⃣ Git Commit**

- 일관된 커밋 메시지 작성 규칙을 준수

<aside>

- **[refactor]** 코드 리팩토링
- [**fix]** 버그 수정
- **[docs]** 문서 수정
- **[feat]** 새로운 기능 추가
- **[style]** 코드 스타일 변경 (기능 변화 없음)
- **[test]** 테스트 추가 및 수정
- **[chore]** 기타 자잘한 작업 (빌드, 패키지 매니저 설정 등)
</aside>

- 커밋 옆에 연관된 이슈 번호를 작성

```
feat/#120-where-what

(또는)

feat/#120-what

(또는)

feat/#120-where
```

## **2️⃣ 코드 리뷰**

- 모든 PR(Pull Request)은 최소 2명 이상의 리뷰어가 승인해야 머지
- 리뷰는 48시간 이내에 완료하는 것을 목표
- 하나의 코드리뷰에 최소 2가지 질문

## **3️⃣ PR Convention**

- 작업 내용 자세하게 작성
- 오직 Rebase and Merge를 준수
- 브랜치 전략

<aside>

- main : 안정적인 배포 버전
- develop : 개발 중인 최신 상태
- feature/이름 : 기능 개발 브랜치
- fix/이름 : 버그 수정 브랜치
- refactor/이름 : 긴급 수정 브랜치
</aside>

## 4️⃣ Issue Convention

- (#번호) 할 일
- 프로젝트에 연결