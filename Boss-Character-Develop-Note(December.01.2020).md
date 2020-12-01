# 주요 개발 사항

## 보스 캐릭터 추격 및 공격 구현 [1523548](https://github.com/Pistol97/ProjectBreakfast/commit/152354815d8da306526aa7eba4c997d99445d643)

### 추격

플레이어가 일정 범위내로 들어올 때 까지 플레이어를 향해 이동한다.   
플레이어가 위치를 이동하더라도 시야에서 놓치지 않고 추격한다.

<img src="https://imgur.com/iVA7xwH.gif" width="50%">

### 공격

플레이어가 일정 범위내로 들어오게 될 시, 플레이어를 향해 기본 공격을 실행한다.   
공격은 2초마다 진행된다.

<img src="https://imgur.com/vv7fvEg.gif" width="50%">

### Behavior Tree를 사용한 AI패턴 구현

플레이어가 일정거리 내에 있을 경우 Chase에서 Boss Primary Attack으로 전환되도록 구현됨.   

<img src="https://i.imgur.com/gONK3hB.png" width="50%">

# 미구현 사항

## 보스 행동 패턴 추가
다양한 패턴 연구 및 추가 필요

## 사운드
효과음이 미구현 상태로 진행

# 기타
발사된 탄환이 제대로 충돌되는지 검증 필요