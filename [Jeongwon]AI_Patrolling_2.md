# AI Attack
*순회중인 NPC가 플레이어와 일정거리 안에 있으면 공격하게 해주었다.*  

![image](https://user-images.githubusercontent.com/54656129/101245026-54d22600-374d-11eb-8023-b80c3e68fb39.png)  

## Is Player in Attack Range
[**"isPlayerInMeleeRange.cpp"**](https://github.com/Pistol97/ProjectBreakfast/blob/9414acb3179ea70a48935117eec3272fb3271bc6/Source/ProjectBreakfast/IsPlayerInMeleeRange.cpp)
 ```C#
...
	// 플레이어와의 거리가 가까우면 참 아니면 거짓 반환
	cont->get_blackboard()->SetValueAsBool(bb_keys::player_is_in_melee_range, npc->GetDistanceTo(player) <= melee_range);
...

``` 
## MeleeAttack
[**"MeleeAttack.cpp"**](https://github.com/Pistol97/ProjectBreakfast/blob/9414acb3179ea70a48935117eec3272fb3271bc6/Source/ProjectBreakfast/MeleeAttack.cpp)
 ```C#
...
	AAIController* const cont = owner_comp.GetAIOwner();

	if (ANPC* const npc = Cast<ANPC>(cont->GetPawn()))
	{
		if (montage_has_finished(npc))
		{
			npc->melee_attack();
		}
	}
}
...

``` 
## Play montage
[**"NPC.cpp"**](https://github.com/Pistol97/ProjectBreakfast/blob/9414acb3179ea70a48935117eec3272fb3271bc6/Source/ProjectBreakfast/NPC.cpp)
 ```C#
...
void ANPC::melee_attack()
{
	if (montage)
	{
		PlayAnimMontage(montage);
	}
}

``` 

![npc_attack](https://user-images.githubusercontent.com/54656129/101245374-c7dc9c00-374f-11eb-94a2-2f8e1fea8717.gif)

## Melee_Attact_Monster To Do list
|상태           |기능                          |구현 자료                           |
|:----------------:|------------------------------|:-----------------------------:|
|**스탯**|"AI_HP = 15"," AI_Dmp = 10", "AI_Attack_speed = 유동적"," AI_speed = 유동적"|
|**대기**|근접 적은 지정된 장소를 정찰하거나 대기합니다|[**[Jeongwon]AI_Chasing_1**](https://github.com/Pistol97/ProjectBreakfast/wiki/%5BJeongwon%5DAI_Chasing_1),  [**[Jeongwon]AI_Patrolling_1**](https://github.com/Pistol97/ProjectBreakfast/wiki/%5BJeongwon%5DAI_Patrolling_1)|
|**추격**|플레이어가 근거리 적의 추격범위 내에 진입했을 시 플레이어를 따라옵니다.|[**[Jeongwon]AI_Chasing_1**](https://github.com/Pistol97/ProjectBreakfast/wiki/%5BJeongwon%5DAI_Chasing_1), [**[Jeongwon]AI_Chasing_2,3**](https://github.com/Pistol97/ProjectBreakfast/wiki/%5BJeongwon%5DAI_Chasing_2,3)|
|**공격**|플레이어가 공격범위 내에 있는지 판단한다. 그 후 공격범위 안에 들어왔을시 공격 애니메이션을 호출한다.|[**[Jeongwon]AI_Patrolling_2**](https://github.com/Pistol97/ProjectBreakfast/wiki/%5BJeongwon%5DAI_Patrolling_2)|
|**사망**|사망 시 사망 애니메이션을 호출하고 애니메이션이 끝나면 지운다.|