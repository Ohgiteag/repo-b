# Escape from Duckov 시스템 분석 및 언리얼 프로젝트 적용 가이드

> **작성 목적**: Team Soda의 *Escape from Duckov*(이하 **EfD**)의 핵심 게임 시스템을 시니어 게임 클라이언트 개발자 관점에서 분해하고, 언리얼 엔진 5(UE5) 기반 본 프로젝트("온리얼")에 **선별 적용**하기 위한 의사결정 자료를 제공한다.
>
> **작성 범위**: 카메라/입력, 전투, AI, 맵/추출, 인벤토리/서바이벌, 상태 시스템.
> **작성 기준**: 1차 자료(나무위키, 공식 위키, Steam 토론, 게임 리뷰 매체) 교차 검증. 직접 플레이 기반이 아니므로 일부 수치는 추정 또는 출처 명시.
> **언리얼 버전 가정**: UE 5.3+ (Enhanced Input, GAS, AI Perception, World Partition 사용 가능).

---

## 0. Executive Summary

EfD는 **"PvP 스트레스 없는 Tarkov"** 를 탑다운 시점으로 재해석한 1인용 익스트랙션 슈터다. 핵심 가치 제안은 다음 세 가지로 요약된다:

1. **밀도 높은 탄도/장비 시뮬레이션** + **단순한 입력**의 결합
2. **PvE AI**가 PvP의 긴장감을 대체 — *Tarkov의 두려움 = Duckov의 AI 디자인*
3. **레이드 루프**(준비 → 침투 → 루팅 → 탈출)가 모든 시스템의 중심

본 프로젝트 적용 시 가장 가치가 높은 부분은 **(1) 카메라/조준 모델, (2) 모듈식 무기/탄도 시스템, (3) 청각 중심 AI 인지 모델**이다. **인벤토리 테트리스**, **5종 맵 풀**, **트레이더 경제**는 본 프로젝트의 스코프에 따라 후순위 또는 단순화 권장.

---

## 1. 게임 정체성 & 디자인 필러

| 필러 | EfD의 구현 방식 | 시니어 관점 평가 |
|------|-----------------|------------------|
| **위험-보상 곡선** | 깊이 들어갈수록 좋은 루트, 그러나 탈출 실패 시 전부 손실 | ✅ 단일 시스템(추출)이 모든 의사결정의 게이트키퍼 역할. 매우 효율적. |
| **시각적 가독성** | 탑다운 + 카툰 셰이딩으로 적/탄/엄폐 즉시 식별 | ✅ 탑다운의 정보 손실을 셰이딩으로 보완. 본받을 만한 절제. |
| **시뮬레이션 깊이** | 탄종/관통/장갑 티어/사거리 감쇠/관성 | ⚠️ Tarkov 대비 70% 정도. 적당히 얕다 — 의도된 트레이드오프. |
| **AI 다양성** | 적군 진영 시스템 + 시야/청각 분리 + 보스별 패턴 | ✅ 청각이 시각보다 우선이라는 디자인 결정이 탑다운의 시야 한계를 메움. |
| **루프 길이** | 10~25분 1라운드 | ✅ 모바일/캐주얼 친화적이면서 깊이 유지. |

**시니어 코멘트**: EfD의 가장 큰 디자인 결정은 **"카메라를 탑다운으로 잠그면서 잃은 정보를 청각 AI와 사운드 디자인으로 회복"** 한 것이다. 본 프로젝트가 어떤 카메라를 채택하든, 이 *"시점의 한계 → 다른 채널로 보상"* 원칙은 그대로 차용 가능하다.

---

## 2. 카메라 & 시점 시스템

### 2.1 EfD 현황 분석

- **기본**: 고정 회전 탑다운(쿼터뷰가 아닌 거의 정탑다운). 카메라 회전 불가가 기본값.
- **토글**: `Y` 키로 "수직 시점(vertical view)" 전환 — 살짝 각도가 다른 보조 시점으로 보임.
- **줌**: 기본은 고정 줌, 모드(`DashPlus`)로 자유 줌 가능.
- **회전**: 공식적으로 카메라 회전 미지원. 커뮤니티 모드(`Camera Rotation Control`)가 등장할 만큼 사용자 요구가 크다.
- **알려진 결함**: 캐릭터 기준 위/아래(Y축) 적 인지가 좌우(X축)보다 불리. 탑다운의 본질적 한계로, 모드/UI 보조 없이는 해결 어려움.

**핵심 설계 결정**: 카메라 회전을 막아 **사운드/UI 인디케이터로 사방 정보를 전달** → 입력 단순화 + 멘탈 모델 단일화.

### 2.2 시니어 관점 평가

✅ **장점**
- 입력 학습 곡선 완만(WASD = 월드 방향 직결).
- 카메라 흔들림으로 인한 모션 시크니스 없음.
- 자산 LOD/오클루전 단순화(카메라 각도 고정).

❌ **단점**
- 수직축 정보 결핍.
- 실내 진입 시 천장/벽 처리 별도 시스템 필요(EfD는 자산 단위로 처리 추정).
- 카메라 무빙으로 연출하는 시네마틱 표현 제약.

### 2.3 언리얼 구현 권장

```
APawn (DuckovCharacter)
 ├── USpringArmComponent  ─ Length: 1200~1800uu, Rotation: (-65, 0, 0) 고정
 │     └── UCameraComponent ─ Orthographic 또는 FOV 35~45 (원근 살짝)
 └── USceneComponent (AimTarget) ─ 마우스 월드 위치 추적
```

**구현 포인트**:

1. **카메라 모드**
   - 시니어 권장: `Perspective FOV 40`. 완전 직교(`Orthographic`)는 그림자/머터리얼/포스트프로세스에서 자잘한 이슈가 많다. 카메라를 충분히 멀리(1500uu↑) 두고 FOV를 좁혀 *"가짜 직교"* 룩을 만드는 게 안정적.
2. **마우스 → 월드 평면 투사**
   - `APlayerController::DeprojectMousePositionToWorld`로 ray를 얻고, 캐릭터의 머리/어깨 높이 `Plane`과 교차시켜 조준점 산출. 지형 충돌이 아닌 **고정 높이 평면 교차**가 안정적이다(언덕에서 조준점이 튀지 않음).
3. **카메라-캐릭터 오프셋(Look Ahead)**
   - 마우스 위치/이동 방향으로 카메라를 살짝(±150uu) 끌어주면 진행 방향 가시성↑.
   - `FInterpTo`로 부드럽게 보간, `MaxOffset`은 화면 1/6 이내.
4. **벽 페이드(인테리어)**
   - 카메라-캐릭터 사이의 콜리전 트레이스 → 가로지르는 액터의 머터리얼 `Opacity` 또는 별도 디더링 머터리얼로 페이드아웃. UE의 `PrimitiveComponent::SetRenderCustomDepth` + 포스트프로세스 머터리얼 조합이 가장 깔끔.
5. **수직축 보조 UI**
   - 화면 밖 적/소리 발생을 가장자리 디렉셔널 인디케이터로 표시. 사운드 발생점 → `UWidgetComponent` 또는 HUD 캔버스에 방향 그라디언트.

**선별 적용 권고**: 본 프로젝트가 탑다운을 채택할 경우 위 구조 전체 차용. 탑다운이 아닐 경우 **"카메라가 보여주지 못하는 정보를 UI/사운드로 전달"** 원칙만 가져갈 것.

---

## 3. 입력 & 이동 시스템

### 3.1 EfD 현황 분석

| 입력 | 동작 | 상세 |
|------|------|------|
| `WASD` | 8방향 이동 | 월드 절대 좌표 기준 |
| `Mouse` | 조준 방향 결정 | 캐릭터가 마우스를 향해 회전 |
| `LMB` | 사격 | 무기별 발사 모드 적용 |
| `RMB` | 정밀 조준(ADS 유사) | 산탄 감소, 이동속도 감소 |
| `Shift` | 달리기 | 스태미너 소모, 소음 증가 |
| `Ctrl` | 웅크리기 | 정확도↑, 시야 차단 회피 |
| `Space` | 대쉬 | 짧은 즉시 회피 |
| `C` | 무기 홀스터 | 이동속도 보정(무기별 계수 적용) |
| `R` | 재장전 | 탄종 선택 가능 |
| `1~3` | 무기 슬롯 | 주/보조/근접 |
| `Q` | 빠른 사용(약/그레네이드) | 컨텍스트 의존 |
| `Y` | 시점 토글 | |
| `N` | 페이스 기어 토글 | 야간투시경 빠른 탈/장착 |

**핵심 메커닉**:
- **이동 관성(Inertia)**: 방향 전환 시 미끄러짐 존재. 커뮤니티에서 제거 모드(`DashPlus`)가 인기.
- **무기 이동속도 계수(Movement Speed Coefficient)**: 무기별 고유값. 홀스터 시 100% 회복.
- **하중(Weight) 상태**:
  - `Lightweight` (≤25%): 이동속도 +13%
  - `Normal` (25~75%)
  - `Overweight` (75~100%): 이동속도 −33%, 수분/에너지 추가 소모
  - `Overburdened` (>100%): 이동속도 −100%(사실상 정지)

### 3.2 시니어 관점 평가

✅ **장점**
- 키 매핑이 직관적이고 한 손(왼손)에 집중.
- 하중 시스템이 *"루팅 vs 기동성"* 의사결정 텐션을 만든다.
- 홀스터 메커닉이 *"전투 vs 이동"* 모드 전환을 강제 — 매우 영리한 설계.

⚠️ **주의점**
- 관성 시스템에 대한 호불호가 강함. 모드로 제거하는 유저가 많다는 것은 **튜닝 실패 신호**.
- `Q`(빠른 사용)의 컨텍스트 의존성이 종종 의도와 다른 아이템을 소모.

### 3.3 언리얼 구현 권장

**Enhanced Input System 사용**(UE 5.1+).

```
Input Mapping Context: IMC_Combat
 ├── IA_Move          (Axis2D)     ─ WASD
 ├── IA_AimLocation   (Axis2D)     ─ Mouse XY (스크린 좌표)
 ├── IA_Fire          (Digital)    ─ LMB
 ├── IA_ADS           (Digital)    ─ RMB (Hold)
 ├── IA_Sprint        (Digital)    ─ LShift (Hold)
 ├── IA_Crouch        (Digital)    ─ LCtrl (Toggle)
 ├── IA_Dash          (Digital)    ─ Space (Tap)
 ├── IA_Holster       (Digital)    ─ C (Toggle)
 ├── IA_Reload        (Digital)    ─ R
 └── IA_QuickUse      (Digital)    ─ Q
```

**구현 포인트**:

1. **Modifier 기반 데드존**: 게임패드 지원 시 `EnhancedInput`의 `DeadZone` 모디파이어 사용.
2. **이동 관성의 분리된 변수화**
   - `UCharacterMovementComponent`의 `BrakingFrictionFactor`, `MaxAcceleration`, `GroundFriction`을 **데이터 에셋**으로 빼서 디자이너가 튜닝하게 할 것. EfD가 모드 의존도가 높아진 이유는 **하드코딩된 관성값**일 가능성이 높다.
3. **하중 상태 머신**
   ```cpp
   UENUM() enum class EWeightState : uint8 { Light, Normal, Overweight, Overburdened };
   // FloatCurve로 weight ratio → speed multiplier 매핑
   ```
   `UCharacterMovementComponent::MaxWalkSpeed`에 곱 적용. **이벤트 기반**으로 상태 전이 시 사운드/UI/스태미너 회복률 동시 갱신.
4. **홀스터 시스템**
   - 무기는 `USkeletalMeshComponent` + `UAnimMontage`. 홀스터/언홀스터는 몽타주 슬롯 분리(`UpperBody`).
   - 이동 속도 보정은 **무기 데이터 에셋**(`UWeaponDefinition`)의 `MovementSpeedCoefficient` 필드. 홀스터 상태에서 1.0으로 강제.
5. **대쉬**
   - `ULaunchCharacter` 또는 커스텀 `Velocity` 직접 주입. 무적 프레임 필요 시 `UCapsuleComponent::SetCollisionResponseToChannel`로 일시 해제.

**선별 적용 권고**: **하중 상태 시스템과 홀스터 메커닉은 그대로 차용 가치 높음**. 관성은 본 프로젝트의 톤(빠른 액션 vs 묵직한 시뮬)에 맞춰 결정.

---

## 4. 전투 시스템

### 4.1 EfD 현황 분석

#### 4.1.1 조준 모델

- **마우스 조준**: 캐릭터는 항상 마우스 방향을 바라봄. 사격 시 총구 라인 = 캐릭터 → 마우스 월드 위치.
- **힙파이어 vs ADS**: RMB로 정밀 조준 시 **확산(spread) 감소** + **이동속도 감소**.
- **사거리 감쇠**: 무기별 유효 사거리 절반을 초과하면 **데미지 50%**까지 떨어짐. 즉 *"스코프 ≠ 만능"* 디자인.

#### 4.1.2 탄도 & 관통

**아머 페너트레이션 효율표** (출처: Steam 토론)

| 탄 관통 레벨 vs 갑옷 티어 | T0 | T1 | T2 | T3 | T4 | T5 |
|---------------------------|----|----|----|----|----|----|
| 효율 계수                 | 1.0| 1.0|0.67|0.5 |0.4 |0.33|

- **데미지 공식**: `Damage = RawDamage × GunDmgMultiplier × ArmorEffectiveness`
- 핵심 통찰: **관통이 갑옷 티어와 일치할 때 가장 비용 효율적**. 초과 관통은 비싸기만 함 → 플레이어가 *"탄 매칭"* 의사결정을 하게 만드는 영리한 곡선.

#### 4.1.3 스코프 & 사거리

- 8배율 스코프조차 유효 사거리 +10%만 제공.
- 배율↑ → 반동↑, 시야 좁아짐.
- 메타: **2~4배율이 가장 실용적** (디자이너 의도된 sweet spot).

#### 4.1.4 부착물 시스템

- 슬롯: 광학, 총열, 그립, 탄창, 머즐(서프레서/컴펜세이터), 스톡, 레일, 레이저, 손전등 등.
- 일부 부착물은 **데미지 + 관통 레벨 + 사속**을 동시에 변동.
- 무기 + 부착물 조합으로 *"내 빌드"* 정체성 부여.

### 4.2 시니어 관점 평가

✅ **장점**
- 탄도 모델이 *"이해 가능한 복잡도"*. Tarkov의 도탄/파편화는 빼고 핵심(관통-티어 매칭)만 남김.
- 스코프 페널티 디자인이 *"좋은 무기 = 무조건 좋다"* 함정을 피함.
- 부착물 시스템이 콘텐츠 부피 + 빌드 다양성을 동시에 확보.

⚠️ **주의점**
- 부착물 표 자체가 거대 — 데이터 에셋 관리 시스템이 잘 안 잡히면 콘텐츠 부풀리기에 발목 잡힌다.
- 데미지 공식이 게임 내 노출되지 않으면 플레이어가 "왜 안 죽지?" 좌절. **UI에서 효율 시각화** 필수.

### 4.3 언리얼 구현 권장

#### 4.3.1 아키텍처

```
UWeaponDefinition (UPrimaryDataAsset)
 ├── BaseDamage : float
 ├── FireRate : float
 ├── RecoilCurve : UCurveFloat
 ├── SpreadModel : FSpreadModel
 ├── DefaultAttachments : TMap<ESlot, UAttachmentDef>
 └── CompatibleAttachments : TArray<UAttachmentDef>

UAttachmentDefinition (UPrimaryDataAsset)
 ├── Slot : ESlot
 ├── StatModifiers : TArray<FStatModifier>  // Add/Mul/Override
 └── MeshOverride : USkeletalMesh

AWeaponActor (런타임)
 ├── UWeaponDefinition* Def
 ├── TMap<ESlot, UAttachmentDefinition*> EquippedAttachments
 └── FRuntimeStats CachedStats   // 부착물 변경 시 재계산
```

#### 4.3.2 데미지 계산 (GAS 권장)

Gameplay Ability System(GAS) 사용 시:

```
GameplayEffect: GE_BulletDamage
 ├── Magnitude: SetByCaller(Damage)
 ├── Modifier:
 │    Attribute: Health
 │    Op: Add (negative)
 │    Magnitude: ScalableFloat × ArmorEffectiveness
 └── Custom Execution: UDuckovDamageExec
       - GetSource: Bullet.Penetration
       - GetTarget: Armor.Tier
       - Compute: 위 효율표 적용
```

직접 구현 시:
```cpp
float ComputeFinalDamage(const FBulletData& Bullet, const FArmorData& Armor)
{
    static const float Efficiency[6] = {1.0f, 1.0f, 0.67f, 0.5f, 0.4f, 0.33f};
    const int32 Diff = FMath::Clamp(Armor.Tier - Bullet.PenetrationLevel + 1, 0, 5);
    return Bullet.RawDamage * Bullet.WeaponMultiplier * Efficiency[Diff];
}
```

#### 4.3.3 사거리 감쇠

```cpp
float DamageAtDistance(float BaseDamage, float Distance, float EffectiveRange)
{
    const float HalfRange = EffectiveRange * 0.5f;
    if (Distance <= HalfRange) return BaseDamage;
    // 절반 사거리부터 두 배 사거리까지 50%로 선형 감쇠
    const float t = FMath::Clamp((Distance - HalfRange) / HalfRange, 0.f, 1.f);
    return FMath::Lerp(BaseDamage, BaseDamage * 0.5f, t);
}
```

#### 4.3.4 반동/확산

- **반동**: 화면 위로의 카메라 임펄스 + 패턴 곡선. 탑다운에서는 *"조준점이 무기 방향에서 이격되는 양"* 으로 시각화.
- **확산**: 발사 시마다 `Spread` 누적, 가만히 있으면 회복. 이동/사격/자세별 가중치.
- 시니어 권고: **`UCurveFloat` 기반** + **랜덤 시드 결정론** (리플레이/안티치트 대비).

#### 4.3.5 히트 검증

- 클라이언트 단일 플레이라면 단순 `LineTraceByChannel`로 충분.
- 부위별 데미지 필요 시 **PhysicsAsset의 본별 콜리전** + `FHitResult::BoneName`으로 부위 분기.

**선별 적용 권고**:
- **부착물 시스템과 관통-티어 매칭은 100% 차용 가치**. 본 프로젝트의 코어 루프가 빌드 다양성과 연결된다면 필수.
- **사거리 감쇠 + 스코프 페널티 곡선** 차용 가치 매우 높음 — *"메타 비대"* 방지.
- 5종 이상의 부착물 슬롯은 초기에는 **3슬롯(광학/머즐/탄창)** 으로 축소 시작 권장.

---

## 5. AI 시스템

### 5.1 EfD 현황 분석

#### 5.1.1 인지 모델

- **시야**: 전방에 넓은 시야각(추정 90~120°), 측후방은 매우 좁음. **각도 의존성이 큰 비대칭 콘**.
- **청각이 시각보다 우선**: 플레이어가 움직이는 순간 인지 시작. *"스텔스는 사격이 아니라 이동에서 시작된다"* — 디자이너 인터뷰가 아닌 게임 가이드의 정설.
- **사운드 발생원**: 발걸음(달리기/걷기/웅크리기별 반경 다름), 사격(서프레서로 감소), 환경 상호작용(문/유리).

#### 5.1.2 진영(Affiliation) 시스템

- 적 NPC는 **소속이 있다**. 다른 소속끼리 마주치면 **서로 싸운다**.
- 이미 어그로된 적은 **자신을 친 대상보다 원래 어그로 대상 우선**.
- 플레이어가 *"두 진영을 충돌시키는"* 메타게임이 가능.

#### 5.1.3 보스/엘리트

| 보스 | 위치 | 특성 |
|------|------|------|
| **Lordon** | Warehouse | 저격수형. 장거리에서 1~2발로 위협. 패트롤. |
| **Barricade** | J-Lab | 캡처 시 Storm 진입 자격증 부여 → **진행 게이트키퍼**. |
| **(기타)** | 각 맵 | 미확인된 보스 다수 — 본 분석 범위 외 |

#### 5.1.4 적 유형(추정)

- 일반 패트롤(낮은 갑옷)
- 중장 보병(중간 갑옷, 탄종 매칭 요구)
- 저격(원거리, 사거리 + 정확도↑)
- 돌격(근접/샷건, 빠른 이동)
- 스텔스(투명 또는 저시인성) — J-Lab 후반에 존재 거론됨

### 5.2 시니어 관점 평가

✅ **장점 (디자인 측면)**
- **청각 우선 인지**가 탑다운의 시각 한계를 완벽히 보완 — *"플레이어가 직접 안 봐도 사운드로 위협 위치를 알 수 있다"*.
- **진영 시스템**은 단일 적군 풀로 무한한 상황 다양성을 만드는 비용 효율적 트릭.
- 보스가 *"이벤트가 아니라 환경의 일부"* (패트롤) — 매번 다른 경험.

❌ **단점**
- 스텔스 적의 존재가 *"인지 시스템의 일관성"* 을 깬다는 커뮤니티 불만 존재.
- 패트롤 경로가 학습되면 *"길 외워 통과"* 가 메타가 되어 긴장감 손실 — 패트롤 랜덤화 필요.

### 5.3 언리얼 구현 권장

#### 5.3.1 아키텍처

```
AAIController (DuckovAIController)
 ├── UAIPerceptionComponent
 │     ├── AISenseConfig_Sight       (전방 콘 비대칭 처리)
 │     ├── AISenseConfig_Hearing     (반경 + 데시벨 모델)
 │     └── AISenseConfig_Damage      (피격 자극)
 ├── UBehaviorTreeComponent          (BT_DuckovEnemy)
 └── UBlackboardComponent
       ├── TargetActor : AActor*
       ├── LastKnownLocation : FVector
       ├── ThreatLevel : float
       ├── HomePost : FVector
       └── Faction : FGameplayTag
```

#### 5.3.2 비대칭 시야 콘 구현

`AISenseConfig_Sight`의 `PeripheralVisionAngleDegrees`만으로는 **비대칭 콘**(전방 넓고, 측방 매우 좁음)을 표현할 수 없다. 두 가지 방법:

**방법 A (간단)**: 두 개의 `AISenseConfig_Sight`를 운영.
- `Sight_Forward`: SightRadius=2500, Angle=60°
- `Sight_Peripheral`: SightRadius=600, Angle=180°
- BT에서 *"누가 자극했는가"* 로 위협도 분기.

**방법 B (커스텀)**: `UAISense_Sight`를 상속하여 거리-각도 함수로 가시성 결정.
- 권장: 콘 모양을 `UCurveFloat`(Angle → MaxDistance)로 정의.

#### 5.3.3 청각 모델

**핵심**: 모든 사운드 발생을 `UAIPerceptionSystem::OnNoiseHeard`로 통일. 사운드는 *"이벤트"* 가 아니라 *"발생점 + 라우드니스"* 로 표현.

```cpp
void ADuckovCharacter::EmitNoise(float Loudness, FName Tag)
{
    UAISense_Hearing::ReportNoiseEvent(this, GetActorLocation(), Loudness, this, 0.f, Tag);
}
```

라우드니스 표 (예시):
| 동작 | Loudness |
|------|----------|
| 웅크리기 이동 | 0.2 |
| 걷기 | 0.5 |
| 달리기 | 1.0 |
| 사격(무소음) | 0.3 |
| 사격(무서프레서) | 2.0 |
| 유리 깨짐 | 1.5 |

AI별로 `HearingRange`를 데이터 에셋에 정의 → `Range × Loudness`가 거리 이내일 때 인지.

#### 5.3.4 진영 시스템

```cpp
UENUM() enum class EFaction : uint8 { Player, Scav, Raiders, Lab, Hostile };

// AIController에서:
ETeamAttitude::Type GetTeamAttitudeTowards(const AActor& Other) const override
{
    const IGenericTeamAgentInterface* OtherTeam = Cast<IGenericTeamAgentInterface>(&Other);
    return FactionRules.GetAttitude(MyFaction, OtherTeam->GetFaction());
}
```

`FactionRules`는 `UDataTable` 또는 매트릭스로 관리. 진영 간 관계는 *"디자이너 튜너블 매트릭스"* 로 노출.

#### 5.3.5 BT 권장 구조

```
Selector
 ├── [HasTarget && InRange] → Combat Subtree
 │     ├── Sequence: TakeCover → ReturnFire → Reposition
 │     └── Sequence: SuppressFire if pinned
 ├── [LastKnownLocation valid] → Investigate Subtree
 │     ├── MoveTo(LKP)
 │     ├── Wait(2s) + Look
 │     └── PatrolNearby(Radius=600) for 8s
 └── Patrol Subtree
       ├── Random POI selection (weighted)
       └── MoveTo + Wait + EmitAmbientSound
```

**시니어 팁**: BT는 *"공유 라이브러리 + 적별 ConditionDecorator"* 패턴으로 짜라. 적 유형별로 BT를 따로 짜면 유지보수 폭망한다. 7가지 적이라면 1개 BT + 7개 `UAIPerceptionConfig` + 7개 `UAttributeSet`이 정답.

#### 5.3.6 보스 패턴

보스는 *"BT + 페이즈 머신"* 의 혼합 권장.
- 페이즈 머신: HP 또는 누적 데미지 트리거로 전환. `UStateTreeComponent` (UE5.2+)가 깔끔.
- BT는 페이즈별 *"행동 풀"*. 페이즈 머신이 BT의 `Blackboard.Phase`를 갱신.

**선별 적용 권고**:
- **청각 모델 + 진영 시스템**: 본 프로젝트가 PvE 컴포넌트를 가진다면 필수 차용.
- **비대칭 시야 콘**: 탑다운/쿼터뷰일 때 가치 매우 높음. 1인칭이라면 우선순위 낮음.
- **패트롤 랜덤화**: EfD가 약한 부분이므로 본 프로젝트는 *"패트롤 노드를 가중치 랜덤"* 으로 처음부터 설계.

---

## 6. 맵 & 추출(Extraction) 시스템

### 6.1 EfD 현황 분석

- **5개 정적 맵**: Ground Zero → Farm → Warehouse → J-Lab → Storm Area
- **진행 게이트**: 자격증 시스템(레벨 3 자격증 = J-Lab 보스 클리어 시 Storm 개방). *"맵 = 보상 + 다음 맵 열쇠"*.
- **다이내믹 요소**:
  - 루트 위치 랜덤(스폰 풀에서 선택)
  - 적 스폰 랜덤
  - 날씨/폭풍(맵별 가시성·이동에 영향)
- **추출 지점**: 맵당 다수, 일부는 조건부(특정 아이템/시간/페이즈).
- **세션 길이**: 라운드별 10~25분 (시간 압박 = 위험-보상의 또 다른 축)

### 6.2 시니어 관점 평가

✅ **장점**
- 5개 맵으로도 *"항상 같은 맵을 더 깊이 알게 되는"* 진행감 제공.
- 정적 맵 + 동적 콘텐츠(루트/적/날씨) = 콘텐츠 비용 ↓, 재플레이성 ↑.
- 추출 지점 *"조건부"* 디자인이 의사결정을 강제.

❌ **단점**
- 5개 맵이 결국 다 외워지면 *"패턴화"* 진행. EfD도 일부 리뷰에서 동일 라우트 반복의 피로감 지적.

### 6.3 언리얼 구현 권장

#### 6.3.1 레벨 구조

- **World Partition** (UE 5.0+) 활용 권장.
- 각 맵 = 단일 `UWorld` + `Data Layer`로 *"낮/밤", "폭풍 ON/OFF", "보스 스폰"* 토글.
- *"맵 = 콘텐츠 토글의 컴포지션"* 으로 보는 멘탈 모델.

#### 6.3.2 동적 루트 시스템

```
ULootSpawnPoint (UInstancedStaticMeshComponent로 시각화)
 ├── LootTable : ULootTableAsset
 ├── SpawnChance : float
 └── BiasTags : TArray<FGameplayTag>   // 무기/약/식료품

ULootTableAsset
 └── TArray<FLootEntry>
       ├── ItemDef : UItemDefinition*
       ├── Weight : float
       ├── ConditionTags : FGameplayTagContainer  // 맵/날씨/난이도
       └── QuantityRange : FInt32Range
```

레이드 시작 시:
1. 모든 `ULootSpawnPoint`를 수집.
2. 시드(라운드 seed)로 결정론적 셔플.
3. `ConditionTags` 필터 → `Weight` 가중치 랜덤 선택.

**시니어 팁**: 시드 기록 = *"같은 라운드 재현 가능"* = **버그 리포트 골든 티켓**. 항상 라운드 시드를 로그·저장.

#### 6.3.3 추출 지점

```cpp
UCLASS()
class AExtractionZone : public AActor, public IGameplayTagAssetInterface
{
    UPROPERTY(EditAnywhere) UBoxComponent* Trigger;
    UPROPERTY(EditAnywhere) FGameplayTagContainer ActivationConditions;
    UPROPERTY(EditAnywhere) float HoldTimeSeconds = 10.f;

    // 활성화 조건: 시간대, 소지 아이템, 페이즈, 보스 처치 등
    bool IsAvailable(const APlayerController* PC) const;
};
```

- 추출 시작 → `HoldTime` 동안 영역 내 유지 + 무차별 사격 시 캔슬 옵션.
- 추출 진행 중 BGM/UI 상태 변경 → *"긴장의 피크"* 연출.

#### 6.3.4 날씨/시간

- `UPostProcessVolume` + `Sky Atmosphere` + `Volumetric Clouds`로 날씨 표현.
- 게임플레이 영향:
  - 폭풍 → 사운드 마스킹(AI 청각 반경 ×0.5)
  - 야간 → 시야 거리 감소(AI/플레이어 둘 다)
- 데이터 에셋으로 분리:
  ```
  UWeatherDefinition
   ├── PostProcessSettings
   ├── AIHearingMultiplier : float
   ├── PlayerSightRangeMultiplier : float
   └── AmbientLoopSound : USoundCue
  ```

#### 6.3.5 시간 제한

- `UGameInstance` 또는 `AGameState`에 `FRoundTimer` 보관.
- 잔여 시간 1/3 지점에 *"포위망"* 또는 *"강화 적 스폰"* 트리거 (Tarkov의 'raid time' 디자인).

**선별 적용 권고**:
- **단일 시드 기반 동적 루트 + 조건부 추출 지점**: 본 프로젝트가 익스트랙션 장르라면 100% 차용.
- **5개 맵을 처음부터 만들 필요 없음** — *"1개 맵 + 토글 가능한 콘텐츠 레이어"* 로 시작해서 *"실질적 5종 경험"* 을 먼저 검증.

---

## 7. 인벤토리 & 서바이벌

### 7.1 EfD 현황 분석

- **테트리스 인벤토리 아님** (Tarkov와의 큰 차이). **슬롯 + 무게** 모델.
- **백팩/조끼/주머니** 별 슬롯 수.
- **창고(Bunker/Hideout)**: 확장 가능, 거점 자체가 메타 진행 시스템.
- **무게 시스템**: §3.1의 4단계 상태.
- **수분/배고픔/에너지**: 별도 미터로 운영. 부족 시 페널티(이동·스태미너).
- **상태이상**:
  - 출혈(스택 최대 3): 1HP/s, 의료품으로 단계별 치료
  - 골절, 감염 등 — 본 분석 범위 외 (확인 불완전)

### 7.2 시니어 관점 평가

✅ **장점**
- **테트리스를 의도적으로 피한 결정**이 모바일/캐주얼 친화성을 만듦. *"PC 마니아만의 게임"* 이 되지 않도록 한 영리한 선택.
- 무게-슬롯 듀얼 제약이 *"무거운 작은 것"* vs *"가벼운 큰 것"* 의사결정을 만듦.

⚠️ **주의점**
- 슬롯 시스템이라도 *"같은 아이템 스택"* 규칙이 명확해야 함. 의료품 스택 한도 = 디자인 결정.

### 7.3 언리얼 구현 권장

#### 7.3.1 아키텍처

```
UItemDefinition (UPrimaryDataAsset)
 ├── ItemId : FName
 ├── DisplayName, Icon, Description
 ├── Weight : float
 ├── MaxStack : int32
 ├── Tags : FGameplayTagContainer
 └── UseAbility : TSubclassOf<UGameplayAbility>  (GAS 연동)

UItemInstance (UObject)
 ├── Def : UItemDefinition*
 ├── Count : int32
 ├── Durability : float (선택)
 └── ChildItems : TArray<UItemInstance*>   // 무기→부착물

UInventoryComponent (ActorComponent)
 ├── TArray<FInventorySlot> Slots
 ├── float TotalWeight() const
 └── FOnInventoryChanged OnChanged
```

#### 7.3.2 슬롯 표현

테트리스가 아니어도 *"슬롯 그룹"* 은 둘 것:
- `PrimaryWeapon`(1슬롯, 큰 무기)
- `Backpack`(N슬롯, 백팩 등급에 따라)
- `Pockets`(4슬롯, 빠른 사용)
- `Tactical Rig`(M슬롯, 조끼 등급)

각 그룹은 *"수용 가능 태그"* 가 있어, 무기는 백팩에 못 들어가게/등 디자인 강제.

#### 7.3.3 무게 → 이동 속도 연동

§3.3 (4)와 동일 시스템에 `UInventoryComponent::OnChanged`로 푸시.

#### 7.3.4 상태이상 — GAS 권장

```
UGameplayEffect: GE_Bleeding
 ├── Duration: Infinite
 ├── Period: 1.0s
 ├── Modifier: Health -1.0
 └── Stacking:
       Policy: Aggregate by Source
       Max Stacks: 3
       Overflow: DenyApplication
```

치료 아이템:
- `GA_UseSmallMedkit`: `RemoveActiveEffectsWithTags(Bleeding, 1)`
- `GA_UseLargeMedkit`: 3스택 모두 제거.

**선별 적용 권고**:
- **테트리스 인벤토리 채택 여부는 본 프로젝트의 타겟 유저층이 결정**. 캐주얼 지향 = EfD 모델, 마니아 지향 = Tarkov 모델.
- **GAS 기반 상태이상 시스템**은 본 프로젝트가 RPG 요소를 포함한다면 강력 권장. 확장성 압도적.

---

## 8. 사운드 디자인 (시스템 관점)

EfD 분석에서 가장 *"덜 회자되지만 가장 중요한"* 부분이 사운드다. AI가 청각 우선이고, 플레이어 역시 화면 밖 정보를 사운드로 받는다.

### 시니어 권장
- **모든 행동 = 사운드 이벤트**. *"걸음 = 발걸음 사운드 재생"* 이 아니라 *"걸음 = `EmitNoise(loudness=0.5, tag=footstep)`"* → 사운드 큐 + AI 자극이 같은 이벤트에서 분기.
- **3D 어테뉴에이션 커브**: 무기/환경/발걸음 모두 다른 `USoundAttenuation` 사용.
- **HRTF/공간음**: 탑다운에서도 헤드폰 유저는 좌우 위치를 사운드로 인지 → MetaSounds + Steam Audio 권장.

---

## 9. 본 프로젝트 ("온리얼") 선별 적용 매트릭스

각 시스템의 **차용 가치 × 구현 난이도**를 기준으로 우선순위를 매겼다.

| # | 시스템 | 차용 가치 | 구현 난이도 | 우선순위 | 메모 |
|---|--------|-----------|-------------|----------|------|
| 1 | 카메라(Look-Ahead + 벽 페이드) | ★★★★★ | ★★ | **P0** | 탑다운/쿼터뷰면 즉시 |
| 2 | 마우스→평면 투사 조준 | ★★★★★ | ★ | **P0** | 코어 입력의 토대 |
| 3 | Enhanced Input + 키 매핑 | ★★★★★ | ★ | **P0** | UE 표준, 미루지 말 것 |
| 4 | 하중 상태 머신 | ★★★★ | ★★ | **P1** | 의사결정 텐션 핵심 |
| 5 | 홀스터 ↔ 무장 모드 | ★★★★ | ★★ | **P1** | "전투 vs 이동" 분리 |
| 6 | 모듈식 무기/부착물 | ★★★★★ | ★★★★ | **P1** | 콘텐츠 확장의 기반 |
| 7 | 관통-티어 매칭 데미지 | ★★★★★ | ★★ | **P1** | 단순한데 큰 깊이 |
| 8 | 사거리 감쇠 + 스코프 페널티 | ★★★★ | ★ | **P1** | 메타 비대 방지 |
| 9 | AI 청각 우선 인지 | ★★★★★ | ★★★ | **P1** | "온리얼" 차별점 가능 |
| 10 | 진영 시스템 | ★★★★ | ★★ | **P2** | 콘텐츠 비용 효율 끝판왕 |
| 11 | 비대칭 시야 콘 | ★★★ | ★★★ | **P2** | 탑다운이면 P1로 올릴 것 |
| 12 | 동적 루트(시드 기반) | ★★★★★ | ★★★ | **P1** | 재플레이성 핵심 |
| 13 | 조건부 추출 지점 | ★★★★ | ★★ | **P2** | 익스트랙션이면 P0 |
| 14 | 날씨/시간 영향 | ★★★ | ★★★ | **P3** | 후반 폴리시 |
| 15 | 슬롯+무게 인벤토리 | ★★★★ | ★★ | **P1** | 테트리스 회피가 정답 |
| 16 | GAS 기반 상태이상 | ★★★★ | ★★★ | **P1** | 확장성 보장 |
| 17 | 보스 페이즈 머신 | ★★★ | ★★★ | **P3** | 핵심 루프 검증 후 |
| 18 | 사운드 = AI 자극 통일 | ★★★★★ | ★★ | **P0** | 모든 사운드 시스템의 토대 |

**P0~P3 정의**:
- **P0**: MVP에 필수
- **P1**: 코어 루프 검증 단계에 필요
- **P2**: 첫 베타 전에 추가
- **P3**: 출시 폴리시 단계

---

## 10. 권장 구현 로드맵

### Phase 1 — Foundation (2~4주)
1. UE 5.3+ 프로젝트 생성, Git/LFS 셋업
2. Enhanced Input + 기본 캐릭터 무브먼트
3. 카메라 시스템 (마우스→평면 투사, Look-Ahead, 벽 페이드)
4. 사운드 이벤트 통일 시스템(`EmitNoise` 인터페이스)

**완료 기준**: 빈 평면 맵에서 캐릭터가 마우스를 보고, 걷고/달리고/대쉬하고, 카메라가 부드럽게 따라옴.

### Phase 2 — Combat Core (3~5주)
5. 무기 데이터 에셋 구조 + 부착물 시스템 골격
6. 사격/재장전/홀스터
7. 관통-티어 매칭 데미지 (GAS 또는 단일 함수)
8. 더미 적 1종 + AI Perception(시각+청각) 베이스
9. 사거리 감쇠 + 반동/확산 곡선

**완료 기준**: 1개 무기 + 1개 더미 적으로 *"숨어서 다가가 쏘고 도망"* 이 가능.

### Phase 3 — AI Depth (3~4주)
10. BT 공유 구조 + 적 3종 (패트롤/돌격/저격)
11. 진영 시스템 + 두 적 진영 충돌 시연
12. 비대칭 시야 콘 (탑다운인 경우)
13. 보스 1종 페이즈 머신

**완료 기준**: 한 맵에 두 진영을 배치하면 서로 싸우는 모습이 나오고, 플레이어가 *"유인"* 메타게임 가능.

### Phase 4 — Loop & Loot (2~3주)
14. 인벤토리/슬롯/무게 시스템
15. 시드 기반 동적 루트
16. 조건부 추출 지점 + 라운드 타이머
17. 상태이상(GAS) — 출혈/회복/배고픔

**완료 기준**: *"맵 입장 → 루트 → 적과 교전 → 추출"* 한 사이클이 완성. 이 시점에서 **첫 외부 플레이테스트**.

### Phase 5 — Content & Polish (지속)
18. 추가 맵/적/무기/부착물
19. 날씨/시간/사운드 디테일
20. UI/HUD 폴리시

---

## 11. 시니어가 가장 강조하는 5가지

### 1. **모든 사운드 = AI 자극** 원칙을 처음부터 박아라
나중에 "AI가 발걸음 못 듣네요" 라며 별도 시스템 만들면 코드가 두 갈래로 갈라진다. `EmitNoise()` 단일 진입점.

### 2. **무기/적/아이템은 처음부터 데이터 에셋**으로
하드코딩 한 번 시작하면 콘텐츠 30개에서 무너진다. `UPrimaryDataAsset` + `UAssetManager`로 비동기 로드 가능한 구조 권장.

### 3. **시드 + 결정론**은 처음부터
랜덤이 들어가는 모든 곳(루트, AI 패트롤 시작점, 적 스폰)에 *"라운드 시드"* 가 흐르게 설계. 버그 재현 비용이 천양지차.

### 4. **5개 맵보다 1개 맵의 5종 변주**
EfD는 5개 맵 제작에 막대한 비용을 들였다. 첫 출시까지 *"1개 맵 + 4종 토글(낮/밤/폭풍/보스)"* 로 가는 게 훨씬 영리하다.

### 5. **테트리스 인벤토리에 대한 결정은 빨리**
이건 코어 입력만큼이나 정체성 결정 요소다. 슬롯 모델로 갈 거면 빨리 결정해서 *"테트리스 미련"* 없이 진행.

---

## 12. 알려진 EfD의 약점 (반면교사)

- **이동 관성**: 사용자 모드로 제거가 인기 → 본 프로젝트는 처음부터 디자이너-튜너블 변수로.
- **패트롤 패턴화**: 학습되면 *"길 외워 통과"* — 가중치 랜덤화 필수.
- **수직축 인지 불리**: 탑다운의 본질적 약점 → UI/사운드 보조 필수.
- **반복 라우트의 피로감**: 동일 맵 반복 시 *"미세 동적 이벤트"* (랜덤 침공, 환경 변화)로 신선도 유지.

---

## 13. 참고 자료

### 1차 자료 (게임 시스템)
- [Escape from Duckov — 나무위키](https://namu.wiki/w/Escape%20from%20Duckov)
- [Escape from Duckov — Wikipedia(한국어)](https://ko.wikipedia.org/wiki/%EC%9D%B4%EC%8A%A4%EC%BC%80%EC%9D%B4%ED%94%84_%ED%94%84%EB%A1%AC_%EB%8D%95%EC%BD%94%ED%94%84)
- [Escape From Duckov Wiki & Maps](https://escapefromduckov.net/)
- [Duckov Hub](https://duckovhub.com/)
- [Steam — 21 Practical Tips for Escape From Duckov](https://steamcommunity.com/sharedfiles/filedetails/?id=3593785600)
- [Steam — How does Armor Rating work?](https://steamcommunity.com/app/3167020/discussions/0/596289845781053076/)
- [Steam — Complete Guide to All Buff Effects](https://steamcommunity.com/app/3167020/discussions/0/671726025354634020/)

### 리뷰 & 분석
- [PC Gamer — Escape From Duckov full-featured singleplayer extraction](https://www.pcgamer.com/games/third-person-shooter/escape-from-duckov-might-look-like-a-parody-but-its-a-full-fledged-full-featured-singleplayer-bottling-of-extraction-shooter-juice/)
- [Game8 — Escape from Duckov Review](https://game8.co/articles/reviews/escape-from-duckov-review)
- [NeonLightsMedia — In-Depth Review](https://www.neonlightsmedia.com/blog/escape-from-duckov-in-depth-review)
- [Destructoid — Escape from Duckov review](https://www.destructoid.com/reviews/escape-from-duckov-review/)
- [PC Gamer — Extract points easier than map suggests](https://www.pcgamer.com/games/action/escape-from-duckov-extraction-points/)

### 카메라 & 컨트롤
- [Steam Workshop — Camera Rotation Control](https://steamcommunity.com/sharedfiles/filedetails/?id=3591182470)
- [Steam Workshop — DashPlus Enhanced Controls](https://steamcommunity.com/sharedfiles/filedetails/?id=3588612073)
- [AllThings.how — First-person mod features](https://allthings.how/escape-from-duckov-first-person-mod-features-limits-install/)

### AI & 적
- [BoostRoom — Stealth vs Loud in Duckov](https://boostroom.com/blog/stealth-vs-loud-when-to-sneak-and-when-to-go-full-quackers)
- [efduckov.com — Boss Guides](https://efduckov.com/bosses/)

### 인벤토리 & 서바이벌
- [BoostRoom — Looting Like a Pro](https://boostroom.com/blog/looting-like-a-pro-inventory-management-tricks-to-keep-more-value)
- [KeenGamer — Storage Expansion Guide](https://www.keengamer.com/articles/guides/escape-from-duckov-how-to-expand-storage-warehouse-backpack-guide/)

### 맵
- [DuckovGame — Maps](https://duckovgame.com/maps)
- [GameTrek Walkthrough](https://gmtreks.com/escape-from-duckov)

---

## 14. 본 문서의 한계 명시

1. 본 분석은 **직접 플레이가 아닌 2차 자료 기반**이다. 일부 수치(시야각, 라우드니스 표 등)는 *"디자이너 의도 추정"* 으로, 실제 게임의 정확한 파라미터와 다를 수 있다.
2. **개발자 인터뷰/포스트모템 자료 부재**: Team Soda 측 GDC 강연이나 공식 디자인 문서가 공개되지 않은 시점이라, 일부 *"왜"* 는 추론이다.
3. **버전**: EfD는 활발히 업데이트되는 게임이다. 본 문서는 1.x 버전대(2025년 출시 ~ 2026년 초) 기준이다. 본 프로젝트의 적용 시점에 EfD 시스템이 더 발전했을 수 있으므로 *"마지막에 한 번 더 최신 가이드 확인"* 권장.
4. **모든 권장사항은 옵션이다**. 본 문서는 *"이렇게 해야 한다"* 가 아니라 *"이렇게 하면 EfD의 좋은 부분을 차용할 수 있다"* 의 자료다.

---

*문서 끝. 추가 분석이 필요한 영역(특정 무기 클래스, 특정 적 AI 디테일, 인벤토리 UI 모델 등)이 있다면 별도 후속 문서로 작성 권장.*
