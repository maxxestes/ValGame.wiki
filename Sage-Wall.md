### Creating the Wall<br>
The wall is made up of five SageWallComp objects organized within a blueprint made from the cpp object.<br>
The SageWallComp objects are simple UStaticMesh that have an added health value and functions to get/set it.<br>

```C++
USageWallComp::USageWallComp() {
	Health = 100;
	wallMesh = CreateDefaultSubobject<UStaticMesh>(TEXT("WallMesh"));
}
```

![Alt Text](https://media.giphy.com/media/5iy28JQBIKtlAESbTJ/giphy.gif)
![Alt Text](https://media.giphy.com/media/qrsb6iHklCshnvYycj/giphy.gif)
![Alt Text](https://media.giphy.com/media/48dvctjGugbk2sMYJz/giphy.gif)

```C++
ASageWall_Ability::ASageWall_Ability() {

	this->SceneComponent = CreateDefaultSubobject<USceneComponent>(TEXT("SceneComponent"));
	SetRootComponent(this->SceneComponent);
	this->_wallArray.SetNum(5);
	rot = false;

	for (int i = 0; i < 5; i++) {
		//USageWallComp newSegment = USageWallComp();
		this->_wallArray[i] = CreateDefaultSubobject<USageWallComp>(TEXT("WallMesh" + i));
		this->_wallArray[i]->AttachTo(SceneComponent);
	}
	
	WallTimelineComp = CreateDefaultSubobject<UTimelineComponent>(TEXT("DoorTimelineComp"));
	
}
```

```C++
void ASageWall_Ability::UpdateTimelineComp(float Output)
{
	FVector prevScale = this->SceneComponent->GetRelativeScale3D();
	prevScale.Z = Output;
	this->SceneComponent->SetRelativeScale3D(prevScale);
}
```




```C++
void APlayerCharacter::UpdateWallPos()
{
	FHitResult Hit;
	FVector NextShotVector = FirstPersonCameraComponent->GetForwardVector();
	FVector Start = FirstPersonCameraComponent->GetComponentLocation();
	FVector End = ((NextShotVector * 10000) + Start);
	FCollisionQueryParams CollisionParams;
	CollisionParams.bTraceComplex = true;
	CollisionParams.AddIgnoredActor(this);
	bool bHit = GetWorld()->LineTraceSingleByChannel(Hit, Start, End, ECC_Visibility, CollisionParams);

	if (bHit) {
		float dist = FVector::Dist2D(Start, Hit.ImpactPoint);
		End = Hit.ImpactPoint;
		if (dist > 800) {
			End = ((NextShotVector * 800) + Start);
		}
	}
	else {
		End = ((NextShotVector * 800) + Start);
	}

	FVector DownVec = End;
	DownVec.Z -= 3000;
	bool downHit = GetWorld()->LineTraceSingleByChannel(Hit, End, DownVec, ECC_Visibility, CollisionParams);

	if (downHit) {
		_AbilityOne->SetActorLocation(Hit.ImpactPoint, false, 0, ETeleportType::None);
	}
	else {
		DownVec = Start;
		DownVec.Z -= 3000;
		downHit = GetWorld()->LineTraceSingleByChannel(Hit, Start, DownVec, ECC_Visibility, CollisionParams);
		_AbilityOne->SetActorLocation(Hit.ImpactPoint, false, 0, ETeleportType::None);
	}


	FRotator playerLook = FirstPersonCameraComponent->GetForwardVector().Rotation();
	playerLook.Pitch = 0.f;
	_AbilityOne->SetActorRotation(playerLook);

		if (!_AbilityOne->rot) {
			_AbilityOne->AddActorLocalRotation(FRotator(0.f, 90.f, 0.f));
		}
	
}
```