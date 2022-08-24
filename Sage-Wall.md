### Creating the Wall<br>
The wall is made up of five SageWallComp objects organized within a blueprint made from the cpp object.<br>
The SageWallComp objects are simple UStaticMesh that have an added health value and functions to get/set it.<br>

```C++
USageWallComp::USageWallComp() {
	Health = 100;
	wallMesh = CreateDefaultSubobject<UStaticMesh>(TEXT("WallMesh"));
}
```
The wall itself has an array that is filled in with these objects and are made children of the <br>
scene object.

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
### Wall's growth animation<br>

The wall's upward growth is achieved through a timeline component that plays when the wall is <br>
spawned. This timeline component is linked to the wall's Z scale so while the timeline increases, <br>
so does the height of the wall.

```C++
void ASageWall_Ability::UpdateTimelineComp(float Output)
{
	FVector prevScale = this->SceneComponent->GetRelativeScale3D();
	prevScale.Z = Output;
	this->SceneComponent->SetRelativeScale3D(prevScale);
}
```
![Alt Text](https://media.giphy.com/media/qrsb6iHklCshnvYycj/giphy.gif)
![Alt Text](https://media.giphy.com/media/7iKyxBxU32ESwmyb8r/giphy-downsized.gif)


### Calculating wall placement while holding/using<br>
The hardest and most interesting part of this portion of the project is wall placement. <br>
To stay true to how the wall works within VALORANT I need to make sure that there is a maximum placement <br>
distance from the player. To achieve this I first make a trace from the lookAt vector of the player out. <br>
If there is no hit, I set a point 800 units in front of the player. Also the same if the hit was more than 800 <br>
units in a 2D distance. This hit location is taken and another trace is made with the point 3000 units below the <br>
hit/made point. This trace is to find the point on the floor below the hit. (AActor::Findfloor() was attempted but I <br>
couldn't get it to work). If the point isn't found, the wall is placed under the player.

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

![Alt Text](https://media.giphy.com/media/5iy28JQBIKtlAESbTJ/giphy.gif)
![Alt Text](https://media.giphy.com/media/wKSupgmw5KXo2zqUnq/giphy-downsized.gif)

### Destroying the Wall<br>

The destructible nature of the wall is achieved by a simple trace using a new channel. I made <br>
this new channel before I was aware of how channels work and would have probably just made it <br>
destructible instead of making a unique one. This will be a necessary change to cut down on traces <br>
for multiple breakable objects.
```C++
if (bHitWall) {
	DrawDebugBox(GetWorld(), HitWall.ImpactPoint, FVector(5, 5, 5), FColor::Emerald, false, 2.0f);
	USageWallComp* wallHit = (USageWallComp*)HitWall.GetComponent();
	if (wallHit) {
		wallHit->setHealth(wallHit->getHealth() - _CurrentWeapon->baseDamage);
	}
}
```



![Alt Text](https://media.giphy.com/media/48dvctjGugbk2sMYJz/giphy.gif)
![Alt Text](https://media.giphy.com/media/FUozOCMMI9XXdU3WVZ/giphy-downsized.gif)








