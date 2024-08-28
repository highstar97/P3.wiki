# UI

#### ✔️ 받은 데미지 표시 Widget
* 일정 수의 위젯을 미리 생성 및 재사용하는 방식으로 구현
    * 받은 데미지 Widget은 특성 상 생성과 삭제가 빈번함 -> 생성과 삭제가 아닌 보여짐과 숨겨짐으로 변경
        ```
        // BeginPlay()
        for (int32 i = 0; i < 5; ++i)    // 캐릭당 5개 미리 생성
        {
	        UP3DamageNumberWidget* DamageNumberWidget;
	        if (IsPlayerControlled())
	        {
		        DamageNumberWidget = CreateWidget<UP3DamageNumberWidget>(Cast<AP3HeroController>(Controller), DamageNumberWidgetClass);
	        }
	        else
	        {
	    	DamageNumberWidget = CreateWidget<UP3DamageNumberWidget>(GetWorld(), DamageNumberWidgetClass);
	        }

    	    if (DamageNumberWidget != nullptr)
    	    {
    		DamageNumberWidgetArray.Add(DamageNumberWidget);
    		DamageNumberWidget->SetVisibility(ESlateVisibility::Hidden);
    		DamageNumberWidget->AddToViewport();
    	    }
        }

        // ShowDamageNumber(float NewDamageNumber)
        if (DamageNumberWidgetArray.Num() < 1) return;

        APlayerController* CharacterController = UGameplayStatics::GetPlayerController(GetWorld(), 0);
        if (!ensure(CharacterController != nullptr)) return;

        FVector2D WidgetPosition;
        UGameplayStatics::ProjectWorldToScreen(CharacterController, GetActorLocation(), WidgetPosition);

        // 사용할 Widget = 마지막 사용 다음 번호 Widget
        UP3DamageNumberWidget* CurrentDamageNumberWidget = DamageNumberWidgetArray[DamageNumberWidgetIndex++];
        if (DamageNumberWidgetIndex == DamageNumberWidgetArray.Num())
        {
	       DamageNumberWidgetIndex = 0;
        }

        CurrentDamageNumberWidget->SetPositionInViewport(WidgetPosition);
        CurrentDamageNumberWidget->SetDamageNumber(NewDamageNumber);
        CurrentDamageNumberWidget->SetVisibility(ESlateVisibility::Visible);
        ``` 
    * Widget의 Animation
        ![image](https://github.com/user-attachments/assets/cce289e1-b444-421f-b55d-23109593d0a6)
        * Fade out 효과 적용
        * 효과 종료 시, Visibility::Hidden으로 설정
    
#### ✔️ 아이템 및 버프 사용에 따른 UI 표시
* Delegate를 통한 아이템 및 버프 사용 시, UI 전달