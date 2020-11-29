# Waypoints patrol  
*지정된 장소를 순회하는 NPC를 만들었다.*  

![image](https://user-images.githubusercontent.com/54656129/100548799-23231000-32b2-11eb-855e-b454694b5a93.png)

## Patrol path
**actor**를 부모클래스로 하는 [**PatrolPath**](https://github.com/Pistol97/ProjectBreakfast/blob/bd0dfcca50d67f78f14e3425d167e2dedfb777ce/Source/ProjectBreakfast/PatrolPath.h) C++ 클래스를 만들었다

 ```C#
...
    // patrol point 백터
	private:
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "AI", meta = (MakeEditWidget = "true", AllowPrivateAccess = "true"))
	TArray<FVector> patrol_points;

``` 
  ![image](https://user-images.githubusercontent.com/54656129/100549097-4353ce80-32b4-11eb-8c0d-13b7c17775f0.png)

## Increment Path Index
patrol points 인덱스를 증가/감소 시키는 [**IncrementPathIndex**](https://github.com/Pistol97/ProjectBreakfast/blob/bd0dfcca50d67f78f14e3425d167e2dedfb777ce/Source/ProjectBreakfast/IncrementPathIndex.h)   C++ 클래스를 만들었다 

 ```C#
...
    	if (index >= max_index && direction == EDirectionType::Forward)
	{
			direction = EDirectionType::Reverse;
	}
	else if (index == min_index && direction == EDirectionType::Reverse)
	{
		direction = EDirectionType::Forward;
	}

	//앞으로 가는 중이면 인덱스 늘리기, 아니면 줄이기
	controller->get_blackboard()->SetValueAsInt(bb_keys::patrol_path_index,
		(direction == EDirectionType::Forward ? std::abs(++index) : std::abs(--index)) % no_of_points);

``` 

[**[Jeongwon]AI_Patrolling_1**](https://github.com/Pistol97/ProjectBreakfast/wiki/%5BJeongwon%5DAI_Patrolling_1)




## Melee_Attact_Monster To Do list
|상태           |기능                          |구현 자료                           |
|:----------------:|------------------------------|:-----------------------------:|
|**스탯**|"AI_HP = 15"," AI_Dmp = 10", "AI_Attack_speed = 유동적"," AI_speed = 유동적"|
|**대기**|근접 적은 지정된 장소를 정찰하거나 대기합니다|[**[Jeongwon]AI_Chasing_1**](https://github.com/Pistol97/ProjectBreakfast/wiki/%5BJeongwon%5DAI_Chasing_1),  [**[Jeongwon]AI_Patrolling_1**](https://github.com/Pistol97/ProjectBreakfast/wiki/%5BJeongwon%5DAI_Patrolling_1)|
|**추격**|플레이어가 근거리 적의 추격범위 내에 진입했을 시 플레이어를 따라옵니다.|[**[Jeongwon]AI_Chasing_1**](https://github.com/Pistol97/ProjectBreakfast/wiki/%5BJeongwon%5DAI_Chasing_1), [**[Jeongwon]AI_Chasing_2,3**](https://github.com/Pistol97/ProjectBreakfast/wiki/%5BJeongwon%5DAI_Chasing_2,3)|
|**공격**|플레이어가 공격범위 내에 있는지 판단한다. 그 후 공격범위 안에 들어왔을시 공격 애니메이션을 호출한다.|
|**사망**|사망 시 사망 애니메이션을 호출하고 애니메이션이 끝나면 지운다.|