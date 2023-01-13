### Creating the Smoke<br>
The Smoke is another object created from the ability class. The object itself has a few timer handles and variables<br>
exposed to the blueprint to be adjusted easily. It also needs collision detection to know when it hits a solid object so<br>
that it can expand.
```C++
		void Kill();

		void Expand();

		bool isExpanded;

		FTimerHandle LifetimeExpandedHandle;

		FTimerHandle MaximumTravelHandle;

		FVector currDir;

		UPROPERTY(EditAnywhere, BlueprintReadWrite)
			float MissleSpeed;

		UPROPERTY(EditAnywhere, BlueprintReadWrite)
			float SmokeLifetime;

		UPROPERTY(EditAnywhere, BlueprintReadWrite)
			float maximumTravelTime;

		UFUNCTION()
			void OnOverlapBegin(class UPrimitiveComponent* OverlappedComp, class AActor* OtherActor, class UPrimitiveComponent* OtherComp,
				int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult);

		UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Properties")
			UStaticMeshComponent* SmokeBall;

		UPROPERTY(EditAnywhere)
			UBoxComponent* Hitbox;
```
The functions within the smoke are pretty simple. Just set a timer for its travel time and if it doesn't <br>
collide before, expand it. Once it does expand, set a timer to destroy it after a set amount of time.

```C++
void AJettSmoke_Ability::Expand() {
	if (GetWorld()->GetTimerManager().IsTimerActive(MaximumTravelHandle)) {
		GetWorld()->GetTimerManager().ClearTimer(MaximumTravelHandle);
	}
	SmokeBall->SetCollisionEnabled(ECollisionEnabled::NoCollision);
	//GEngine->AddOnScreenDebugMessage(1, 3, FColor::White, "IWD");
	SmokeBall->SetSimulatePhysics(false);
	SmokeBall->SetEnableGravity(false);
	SmokeBall->SetWorldScale3D(FVector(7.0, 7.0, 7.0));
	isExpanded = true;
	GetWorld()->GetTimerManager().SetTimer(LifetimeExpandedHandle, this, &AJettSmoke_Ability::Kill, SmokeLifetime, false);
}
```
### Smoke Movement<br>
The most interesting part of creating the smoke was the guided missile esc movement that Jett's smoke has. <br>
If the player holds the smoke button, it travels lazily in that direction (not straight towards it). If they <br>
let go of the button, the smoke acts like a normal object under the effect of gravity. To achieve the lazy guided <br>
missile behavior, I took the lookAt vector of the player, found a point 30000 units in front of it, and used the <br>
function VInterpTo() to interpolate the last stored point and the current stored point. This works well because <br>
interpolate will give a point closer to the new point when the distance is greater, and less so when not, creating <br>
the same lazy flying behavior of Jett's smoke. I first thought that Jett's smoke followed a hit point based on a trace of <br>
the lookAt vector. After testing it in-game it seems much more likely that it follows the end point of the lookAt <br>
vector. This changes the behavior from inconsistent sharp turns based on the distance of the smoke to the hit point <br>
into a more reliable pattern that doesn't change based on the environment.
```C++
void APlayerCharacter::UpdateSmokePos()
{
	if (!this->_AbilityTwo->isExpanded) {
		FVector NextShotVector = FirstPersonCameraComponent->GetForwardVector();
		FVector Start = FirstPersonCameraComponent->GetComponentLocation();



		FVector End = ((NextShotVector * 30000) + Start);


		FVector newEnd = (UKismetMathLibrary::VInterpTo(this->_AbilityTwo->currDir, End, GetWorld()->DeltaTimeSeconds, 5.0f));
		this->_AbilityTwo->currDir = newEnd;
		FVector dirGoing = newEnd - this->_AbilityTwo->GetActorLocation();
		if (dirGoing.Normalize()) {
			dirGoing *= _AbilityTwo->MissleSpeed;
			this->_AbilityTwo->SetActorLocation(this->_AbilityTwo->GetActorLocation() + dirGoing);
		}
	}
	else {
		HoldingSmoke = false;
	}
}
```
![Alt Text](https://media.giphy.com/media/50931RcqHDPBbOOBEE/giphy.gif)
![Alt Text](https://media.giphy.com/media/knfDrxTGKP0evlbWYW/giphy-downsized.gif)

To make the smoke continue on its path and have gravity affect it, I simply enable the physics and gravity for <br>
the smoke once the player releases the smoke button.
```C++
	if (!this->_AbilityTwo->isExpanded) {
		this->_AbilityTwo->SmokeBall->SetSimulatePhysics(true);
		this->_AbilityTwo->SmokeBall->SetEnableGravity(true);
	}
```
![Alt Text](https://media.giphy.com/media/0ke27XWN5FXqaJsoe3/giphy.gif)
![Alt Text](https://media.giphy.com/media/VHGDb1B1lGLsOLhndU/giphy-downsized.gif)