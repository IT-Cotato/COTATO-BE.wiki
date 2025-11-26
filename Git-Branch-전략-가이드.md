## 브랜치 전략

백엔드는 기본적으로는 Git flow를 전략으로 사용하고 있습니다.

[[우린 Git-flow를 사용하고 있어요 | 우아한형제들 기술블로그](https://techblog.woowahan.com/2553/)](https://techblog.woowahan.com/2553/)

- main 브랜치: 실제 유저에게 운영이 되고 있는 브랜치
- release 브랜치: 실제 유저에게 배포 이전에 작업 내용을 반영해 QA를 진행하는 브랜치
    - 실제 운영환경에서 테스트를 진행하는게 부담스러운 경우엔 해당 Release 브랜치를 기준으로 배포된 사이트에서 테스트를 진행함
- develop 브랜치: 개발이 진행 중인 브랜치, 작업하고 있는 내용을
- feature 브랜치

## PR머지 전략

작업을 마친 이후 `feature → develop` 브랜치로 pull request를 날리는데요

github에서는 기본적으로 3가지 전략을 제공합니다.

<img width="644" height="442" alt="image" src="https://github.com/user-attachments/assets/1a951dae-f22e-47c5-9e2f-122e063d9158" />


- create a merge commit: 분기한 시점을 기준으로 추가된 커밋을 develop에 추가하고, merge했다는 커밋을 새로 생성해 추가한다.
    - 단, 이 경우에는 web editor로 충돌을 해결하게 되면 역방향 머지가 일어난다는 단점이 있어요
        1. develop 브랜치에 다른 사람이 작업한 내용 반영
        2. feature 브랜치에 1에서 추가된 내용이 반영 (역반영)
        3. 최종적으로 feature 브랜치에는 내가 작업한 내용 뿐만 아닌 **`새로운 작업`**이 추가됨
- Squash and merge: 지금까지 작업한 내용을 **하나의 새로운 커밋**으로 합치고 이를 develop 브랜치에 추가하는 방식
- Rebase and merge: 추가된 커밋을 분기 시점이 아닌 현재 develop의 헤드를 base로 삼고 추가하는 방식

### 1. feature → develop : Squash and merge 사용

작업 분배를 티켓 또는 피쳐로 구분, 해당 피쳐를 구현하기 위해 필요한 작업 단위를 작게 분리한다.

하나의 작업 브랜치가 생성되면 해당 브랜치는 1인의 작업자만 작업을 진행함

커밋 컨벤션이 존재하지만, 커밋을 끊는 단위가 각자 다르고

ex) 모집 알림 기능 개발

- 모집 알림 테이블 추가
- 모집 알림 신청 API 구현
- 모집 알림 발송 API 구현

최대한 작업을 작은 단위로 구분 후 하나의 PR을 스쿼시 머지한다.

### 2. develop → release or release → main :

1. rebase and merge 사용
2. cherry-pick 사용

## QnA

1. 하나의 브랜치가 아닌 여러 브랜치에서 작업한 내용을 스쿼시 머지하면 어떻게 되나요?
