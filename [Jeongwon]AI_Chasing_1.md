# Melee_Attact_Monster
[**Source Reference**](https://www.unrealengine.com/marketplace/en-US/product/paragon-minions) - *Paragon:  Minions ( includes the character models, animations, and FX )*

![pargon_minions](https://user-images.githubusercontent.com/54656129/100258415-67e53900-2f8a-11eb-94dd-43b4f9bf802f.PNG)

# Idle & Chase

"AIController.h"를 받는 몬스터의 **컨트롤러**를 만들어주었다.    
  
[**"NPC_AIController.h"**](https://github.com/Pistol97/ProjectBreakfast/blob/garden/monster/Source/ProjectBreakfast/NPC_AIController.h)   
[**"NPC_AIController.cpp"**](https://github.com/Pistol97/ProjectBreakfast/blob/garden/monster/Source/ProjectBreakfast/NPC_AIController.cpp) 

  
  몬스터 AI를 만들기 위해 **BehaviorTree**를 추가하였다
  
![image](https://user-images.githubusercontent.com/54656129/100259096-2dc86700-2f8b-11eb-9697-18d5adce41e4.png)  


  
1. 몬스터가 플레이어를 마주치지 못했을 경우 임의의 좌표를 찍어서 이동한다.   
[**"FindRandomLocation.h"**](https://github.com/Pistol97/ProjectBreakfast/blob/garden/monster/Source/ProjectBreakfast/FindRandomLocation.h)  
[**"FindRandomLocation.cpp"**](https://github.com/Pistol97/ProjectBreakfast/blob/garden/monster/Source/ProjectBreakfast/FindRandomLocation.cpp)
  
2. 그 지점에 도착하면 잠시 멈춘후, 임의의 좌표를 찾는다.
  
3. 배회중 플레이어를 마주치게 되면 플레이어를 쫓아간다.  
[**"FindPlayerLocation.h"**](https://github.com/Pistol97/ProjectBreakfast/blob/garden/monster/Source/ProjectBreakfast/FindPlayerLocation.h)  
[**"FindPlayerLocation.cpp"**](https://github.com/Pistol97/ProjectBreakfast/blob/garden/monster/Source/ProjectBreakfast/FindPlayerLocation.cpp)
  
4. 플레이어 추격 중 플레이어를 놓치게 되면 임의의 좌표로 이동한다.

# UAISenseConfig_Sight

[UAISenseConfig_Sight](https://docs.unrealengine.com/en-US/API/Runtime/AIModule/Perception/UAISenseConfig_Sight/index.html)를 사용해서 몬스터의 시야를 설정해주었다.

```C#
class UAISenseConfig_Sight* sight_config;
void setup_perception_system();
```

```C#
void ANPC_AIController::setup_perception_system()
{
	// 시각관련 객체 생성 & 초기화
	sight_config = CreateDefaultSubobject<UAISenseConfig_Sight>(TEXT("Sight Config"));
	SetPerceptionComponent(*CreateDefaultSubobject<UAIPerceptionComponent>(TEXT("Perception Component")));
	sight_config->SightRadius = 500.0f; // 대상을 볼 수 있는 시거리
	sight_config->LoseSightRadius = sight_config->SightRadius + 50.0f; //이미 본 대상을 또 볼 수 있는 시거리
	sight_config->PeripheralVisionAngleDegrees = 90.0f;//최대 시야각
	sight_config->SetMaxAge(5.0f);//잊는데 걸리는 시간
	sight_config->AutoSuccessRangeFromLastSeenLocation = 900.0f;//잊는데 필요한 거리
	sight_config->DetectionByAffiliation.bDetectEnemies = true;
	sight_config->DetectionByAffiliation.bDetectFriendlies = true;
	sight_config->DetectionByAffiliation.bDetectNeutrals = true;
	

	// 인식에 시각 요소 추가
	GetPerceptionComponent()->SetDominantSense(*sight_config->GetSenseImplementation());
	GetPerceptionComponent()->OnTargetPerceptionUpdated.AddDynamic(this, &ANPC_AIController::on_target_detected);
	GetPerceptionComponent()->ConfigureSense(*sight_config);
	
}
```

  
## Melee_Attact_Monster To Do list
|상태    |기능                                     |구현 날짜       |구현 자료                           |
|:----------------:|------------------------------|:-----------------------------:|:-----------------------------:|
|**스탯**|"AI_HP = 15"," AI_Dmp = 10", "AI_Attack_speed = 유동적"," AI_speed = 유동적"|미구현|
|**대기**|근접 적은 지정된 장소를 정찰하거나 대기합니다|2020/11/25 -> 랜덤 좌표로 만듬 & 수정필요|[**"FindRandomLocation.h"**](https://github.com/Pistol97/ProjectBreakfast/blob/garden/monster/Source/ProjectBreakfast/FindRandomLocation.h)[**"FindRandomLocation.cpp"**](https://github.com/Pistol97/ProjectBreakfast/blob/garden/monster/Source/ProjectBreakfast/FindRandomLocation.cpp)[**[Jeongwon]AI_Chasing_1**](https://github.com/Pistol97/ProjectBreakfast/wiki/%5BJeongwon%5DAI_Chasing_1)|
|**추격**|플레이어가 근거리 적의 추격범위 내에 진입했을 시 플레이어를 따라옵니다.|2020/11/25|[**"FindPlayerLocation.h"**](https://github.com/Pistol97/ProjectBreakfast/blob/garden/monster/Source/ProjectBreakfast/FindPlayerLocation.h)[**"FindPlayerLocation.cpp"**](https://github.com/Pistol97/ProjectBreakfast/blob/garden/monster/Source/ProjectBreakfast/FindPlayerLocation.cpp)[**[Jeongwon]AI_Chasing_1**](https://github.com/Pistol97/ProjectBreakfast/wiki/%5BJeongwon%5DAI_Chasing_1)||
|**공격**|플레이어가 공격범위 내에 있는지 판단한다. 그 후 공격범위 안에 들어왔을시 공격 애니메이션을 호출한다.|미구현|
|**사망**|사망 시 사망 애니메이션을 호출하고 애니메이션이 끝나면 지운다.|미구현|