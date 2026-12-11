# 방패 맞받아치기(CU7Shield) 무한 반사 버그 수정

[English](README.md) · **한국어**

같은 방패를 양쪽이 들면 서로 무한 반사하며 게임이 멈추던 버그를 재진입 가드로 해결한다.

> ## ⚠️ 신버전(Wartales v1.0.49836)에서는 이 패치가 더 이상 필요하지 않습니다
>
> 이 모드는 **구버전 v1.0.48274 기준**으로 작성되었습니다.
> **신버전 v1.0.49836**(Knights of Fardensa DLC 업데이트)에서 시로게임즈가 이 버그를 **근본 수정**했습니다:
> - `skill/CU7Shield`의 `skillEffect`에 재진입 가드 **`s.castOrigin?.kind != skill.kind`** 추가
> - 반사 자체를 **신규 스킬 `CU7Shield_Skill`**(`mode 0`, `specialAnim:"AttackShield"`)로 분리해 `castSkill(...)` 로 호출
>
> → 반사가 **새 스킬(다른 kind)** 에서 발생하므로 "반사 피해가 다시 자기 방패를 발동"시키는 무한 반사 루프가 성립하지 않습니다.
> **따라서 신버전에서는 이 모드를 설치할 필요가 없습니다.**

## 설치 / 다운로드

1. 이 저장소의 **Releases** 에서 최신 `cu7shield-fix.zip` 을 내려받는다.
2. **WTMM**(Wartales Mod Manager)을 실행하고, WTMM 폴더의 `mods` 에 zip 을 넣는다(창에 드래그 앤 드롭도 가능).
3. 목록에서 이 모드를 체크하고 **변경 적용** 을 누른다.
4. 되돌리려면 WTMM에서 이 모드를 체크 해제한 뒤 **변경 적용** 을 누른다.

> 환경: **WTMM 런처** · **Wartales v1.0.48274** · 모드 패키지 `cu7shield-fix.zip` (v1.0.1, id `legbreaker.cu7shield-no-infinite-loop`)

---

> 대상 게임: **Wartales** (Shiro Games), v1.0.48274
> 수정 대상: `res.pak` 내 `data.cdb` → `skill` 시트 → `CU7Shield` (field `script`)
> 부여 아이템: `ShieldUncoThief` ("악행자의 다리미꼴 방패")
> 작성일: 2026-11-22 (30차 — 방패 버그 문서 신규 작성)
> 관련 작업일지: 작업일지.md §13-30(27차, 원인 규명·1차 수정) / §13-31(28차, v1.0.0 반사 소실 수정 → v1.0.1) / §13-32(29차, 겨자강장제 잠재 위험)

본 문서는 **"양쪽이 같은 방패를 들면 게임이 멈추던 무한 데미지 버그"** 의
원인 규명 → 1차 수정(v1.0.0, 실패) → 근본 원인 확정 → 최종 수정(v1.0.1, 재진입 가드) →
인게임 성공 검증까지를 **바이트코드/데이터 근거로** 기록한다.
추가로 **같은 "고정값 반사" 클래스에 속하는 겨자강장제(`BeltAccBarbs`)의 잠재 위험**을 함께 기록한다(§9, 미패치).

---

## 0. 요약 (TL;DR)

| 항목 | 내용 |
|---|---|
| 증상 | `ShieldUncoThief`("악행자의 다리미꼴 방패")를 양쪽이 들고 서로 스킬 피해를 주면 **양쪽이 무한히 피해를 주고받으며 게임 정지(조작 불가)** |
| 대표 재현 | 아르트(Arthes) 암시장 미러 전투 `PitE1_3` **"Les Imitateurs"**(`PitE1_Mirror`) |
| 진짜 원인 | 패시브 `CU7Shield`가 **반사한 피해가 다시 상대의 `CU7Shield`를 발동**시키는데, **재진입 가드/턴 제한이 없음**. 반사량이 **고정값(`skill.value`)** 이라 감쇠도 없음 |
| 왜 디버프로 못 끊나 | `Slackening`(`DamageBonusPercent -75`)은 **고정 피해를 줄이지 못함** |
| 1차 수정 (v1.0.0, **실패**) | `if (s.skillKind == Skill.CU7Shield) return;` → 런타임 인터프리터에서 **항상 참**이 되어 **정상 반사까지 전부 소실** |
| 최종 수정 (v1.0.1, **확정**) | 전역 `var retaliating` **재진입 가드** — 반사 실행 중에만 재진입 차단, 정상 반사는 유지 |
| 모드 | `mods_jackob\cu7shield-fix.zip` (v1.0.1, `legbreaker.cu7shield-no-infinite-loop`) |
| 결과 | **인게임 검증 완료 — "아주 잘 작동해" (무한 루프 차단 + 반사 유지)** |
| 롤백 | WTMM에서 모드 체크 해제 후 **변경 적용** (vanilla 복원) |
| 동반 기록 | 겨자강장제 `BeltAccBarbs` = **같은 "고정값 반사" 클래스** → 잠재 무한 핑퐁 위험 (§9, **미패치**) |

핵심 한 줄:
> 반사 스킬이 **무한(폭주)** 이냐 **유한(자기제한)** 이냐는 **반사량이 "상수(고정값)"냐 "비율"이냐** 하나로 갈린다.
> `CU7Shield`는 상수라서 무한 → **재진입 가드**로만 끊을 수 있다.

---

## 1. 증상

### 1-1. 현상

- 플레이 중, 미러 전투(`PitE1_Mirror`, "Les Imitateurs")에서 **양쪽 유닛이 끝없이 피해를 주고받으며 게임이 멈춘다**(조작 불가).
- 작업일지 §13-30 세이브 실측: 용병 레코드에 `MischiefMaker` + `S_Captured_5_2` + **`ShieldUncoThief`** 가 함께 존재 → 버그 조건 성립 확인.

### 1-2. 재현 조건 (확정)

- 서로 적대적인 **두 유닛이 모두 `ShieldUncoThief`를 착용**해야 한다.
- 둘 중 하나라도 상대에게 **스킬 피해**를 주면 발동한다.
  - **정정**: `isMelee`/`isEngaged` 체크가 없어 **근접 "맞붙음"이 조건이 아니다**. 원거리 피해도 포함된다.
- **한쪽만 들면 1회 반사로 끝**난다.
- 미러 전투(`PitE1_Mirror`)는 적이 아군 장비를 **복제**(엔진 하드코딩)하므로 조건이 **자동 성립**할 뿐, 원인 자체는 미러 전투가 아니다.

---

## 2. 원인 — `CU7Shield` 반사 재진입

### 2-1. 대상 스킬 / 아이템

| 항목 | 값 |
|---|---|
| 아이템 | `ShieldUncoThief` ("악행자의 다리미꼴 방패") — `props.skill: "CU7Shield"` |
| 스킬 | `CU7Shield` ("Coup de bouclier en retour" / 방패 맞받아치기) — `res/data.cdb` L182966 |
| 반사량 | `skill.value` = **고정 상수** (`scaledValue: 3`) |

### 2-2. 원본(vanilla) script — 루프의 근원

```haxe
function onDamageDone(s) {
	skillEffect(s);
}

function onDamageTaken(s) {
	if (!s.isOpportunityAttack() && s.isLastAttack()) {
		skillEffect(s);
	}
}

function skillEffect(s) {
	if (s.unit != null && !isGameMaster(s.unit) && s.target == skill.unit && s.unit != skill.unit) {
		s.unit.damages(skill, skill.value);          // ← 공격자에게 고정 피해 반사
		s.unit.addStatus(Status.Slackening);
	}
}
```

### 2-3. 왜 무한 루프가 되는가

1. A가 B를 때린다 → B의 `CU7Shield.onDamageTaken` → `skillEffect` → **A에게 반사 피해**.
2. 그 반사 피해가 **A의 `CU7Shield.onDamageTaken`을 다시 발동** → B에게 재반사.
3. 재귀 가드/턴 제한이 **없음** → 끝나지 않는다.
4. 반사량 `skill.value`가 **고정값**이라 **매 사이클 줄지 않는다**(감쇠 없음).
5. `Slackening`(`DamageBonusPercent -75`, L229058~229081)은 **고정 피해를 줄이지 못한다** → 루프를 끊지 못한다.

> 참고: `onDamageDone(s)`는 **엔진에 등록되지 않은 콜백(죽은 코드)** 이다.
> `CU7Shield`의 실동작 트리거는 **`onDamageTaken` 하나뿐**이다(`work/_cborder_out.txt`).
> 그래도 원본 그대로 두는 이유는 §5-1 참고(동작에 영향 없음·최소 침습).

---

## 3. 1차 수정 (v1.0.0) — `skillKind` 가드 → **실패**

### 3-1. 시도 내용

게임 자체 관용구(선례: L183441 `if (s.skillKind != skill.kind) {...}`, L195324 `if (a.skillKind == Skill.QuickShieldBlow) return;`)를 그대로 사용해, "반사로 생긴 피해에는 재반사 금지"를 **`skillKind` 상수 비교**로 판별하려 했다.

```haxe
function skillEffect(s) {
	if (s.skillKind == Skill.CU7Shield) return;   // ← 반사로 생긴 피해엔 재반사 금지
	if (s.unit != null && !isGameMaster(s.unit) && s.target == skill.unit && s.unit != skill.unit) {
		s.unit.damages(skill, skill.value);
		s.unit.addStatus(Status.Slackening);
	}
}
```

### 3-2. 결과 — 반사 전면 소실

- 인게임 적용 후 **무한 루프는 사라졌으나 반사데미지가 아예 0회**가 되었다(사용자 피드백: **"반사데미지 자체가 아예 없어져 버렸는데???"**).
- 원인: 런타임 스크립트 인터프리터에서 `s.skillKind == Skill.CU7Shield` 비교가 **항상 참**으로 평가됨 → 자기 스킬이 아닌 **정상 반사까지 전부 차단**.

---

## 4. 근본 원인 확정 (v1.0.0 실패 분석)

- `Skill.CU7Shield` = `$SkillKind_Impl_` 필드 72 (문자열 idx 31869). (`work/_dslreg_fn.txt`)
- `battle.skill.SkillEvent`(enum 48종) / `battle.skill.SkillTargetPreview`(type 1053) 필드 / `get_skillKind`(findex 9369) 분석 결과,
  **`s.skillKind`는 콜백 컨텍스트에서 신뢰할 만한 "자기-스킬 판별자"가 아니다**. (`work/_q1`~`_q8.py/.txt`)
- 즉 게임 관용구로 `skillKind` 상수 비교 선례는 많지만, **`CU7Shield`의 `onDamageTaken` 컨텍스트에서는 상수 비교가 성립하지 않았다**(→ v1.0.0 실패).

> 결론: **엔진 내부값(`skillKind`)에 의존하지 말 것.** 원본이 이미 쓰던 필드만으로 가드를 만들 것.

---

## 5. 최종 수정 (v1.0.1) — 재진입 가드 (`var retaliating`)

### 5-1. 수정 script

```haxe
var retaliating = false;

function onDamageDone(s) {
	skillEffect(s);
}

function onDamageTaken(s) {
	if (!s.isOpportunityAttack() && s.isLastAttack()) {
		skillEffect(s);
	}
}

function skillEffect(s) {
	if (retaliating) return;                       // ← 반사 실행 중 재진입만 차단
	if (s.unit != null && !isGameMaster(s.unit) && s.target == skill.unit && s.unit != skill.unit) {
		retaliating = true;
		s.unit.damages(skill, skill.value);        // ← 정상 반사는 그대로 수행
		s.unit.addStatus(Status.Slackening);
		retaliating = false;
	}
}
```

### 5-2. 설계 요점

- `skillKind` 같은 **엔진 내부값에 의존하지 않고**, 원본이 이미 쓰던 필드(`s.unit`/`s.target`/`s.isOpportunityAttack()`/`s.isLastAttack()`)만 사용 → 회귀 위험 제거.
- **반사 실행 중에만** 재진입을 차단 → **정상 반사(공격 1회당 1~2회 주고받음)는 유지**, 무한 루프만 종료.
- 스킬 정의를 **전역 변경** → 내 유닛/적 유닛 **양쪽 모두** 적용.
- `onDamageDone`은 죽은 코드지만 **원본 그대로 보존**(최소 침습).

### 5-3. 모드 (WTMM, v1.0.1, 새 파일명)

| 항목 | 값 |
|---|---|
| 파일 | `mods_jackob\cu7shield-fix.zip` |
| manifest `id` | `legbreaker.cu7shield-no-infinite-loop` |
| manifest `name` | 방패 맞받아치기 무한 루프 수정 |
| manifest `version` | `1.0.1` |
| patch | `patches/cu7shield.json` → skill `CU7Shield` / `path: ["script"]` |
| zip 엔트리 | `manifest.json`, `patches/cu7shield.json`, `README.txt` |

패치 연산(`JACKOB_CDB_PATCH_V1`):

```json
{
  "format": "JACKOB_CDB_PATCH_V1",
  "operations": [
    {
      "op": "set",
      "sheet": "skill",
      "id": "CU7Shield",
      "path": ["script"],
      "expected": "<vanilla script 전문>",
      "value": "<재진입 가드 적용 script 전문>"
    }
  ]
}
```

- `expected` = **순정 script 전문**(검증: `res/data.cdb` L182966과 정확히 일치) → 이미 다른 값이면 적용 거부(안전장치).

---

## 6. 인게임 검증 (v1.0.1)

- 사용자 확인: **"아주 잘 작동해"**
- 결과: **무한 루프 차단 + 반사 유지 동시 성공 → v1.0.1 확정.**
- 폐기: v1.0.0(`cu7shield-loopfix.zip`)은 **사용 금지**(v1.0.0 설치 시 체크 해제한 뒤 변경 적용하고 v1.0.1만 사용).

---

## 7. 같은 골격의 다른 반사 패시브 (참고 — 왜 안 터지는가)

| 스킬 | 부여처 | 반사량 | 성격 |
|---|---|---|---|
| `CU7Shield` (L182966) | 방패 `ShieldUncoThief` | `skill.value` (**고정 상수**) | **무한 루프** (본 문서에서 수정) |
| `DamageReturn` | 조랑말 갑옷 `ArmorPlatePonyT2/T3/T4`(type `HorseArmor`), 방패 `ShieldThorn`("Écu sanguinaire") | `ceil(a.dmg × 15%)` (**비율**) | 자기제한 |
| `AgressiveShielding` | 방패 `ShieldUncoCompanions`("Targe de la Fraternité") | `ceil(a.dmg × n%)` (**비율**) | 자기제한 |

- 셋 다 **동일 골격**: `onDamageTaken` → `a.unit.damages(...)` (재진입 가드 없음).
- 그러나 `DamageReturn`/`AgressiveShielding`은 반사량이 **들어온 피해의 15%** 라 **매 사이클 감쇠**한다.
  `ceil`(최소 1) 때문에 결국 **"1데미지 연타"로 수렴**하고, 갑옷/체력이 닳으면 **종료**된다.
- → **치명적 무한 루프가 아니었던 이유 = 반사량이 "상수(무한)"가 아니라 "비율(자기제한)"이기 때문.**

---

## 8. 왜 "고정값 vs 비율"이 전부를 가르는가

- 반사 루프는 매 사이클마다 **상대에게 피해를 다시 만든다.**
- 반사량이 **비율**이면 사이클마다 피해가 **줄어** 결국 0(또는 최소 1)에 수렴 → 루프가 **자기제한**.
- 반사량이 **고정값(≥1)** 이면 **줄지 않는다** → 방어도/체력이 0이 될 때까지 **무한**.
- `CU7Shield`는 후자이므로 디버프(`Slackening`)로도 못 줄이고, **재진입 가드**가 유일한 차단책이었다.

---

## 9. 겨자강장제(`BeltAccBarbs`) — 고정값 반사 2호 (잠재 위험, **미패치**)

> 29차 세션에서 사용자가 미러전 중 "헬레스 vs 엘레니스"를 목격하고 제기한 의문(**"겨자강장제 vs 겨자강장제 두 명이 맞붙을 경우 버그가 발생할 가능성이 있는 건가?"**)에 대한 결론.
> **사용자 결정: 아직 직접 겪지 않았으므로 패치하지 않음(기록만).**

### 9-1. 스킬 정보

| 항목 | 값 |
|---|---|
| 아이템 | `BeltAccBarbs` ("Tonifiant à la moutarde" / 겨자강장제) — 벨트(trinket) |
| 스킬 | `mode: 2`, `value1 = 5` — `res/data.cdb` L209665 |
| 부여 유닛(실측) | 엘레니스(uid=223, `Protector`, `Captain`)의 `trinket1` |

### 9-2. script

```haxe
// res/data.cdb L209665  (value1 = 5)
function onDamageTaken(a) {
	if( skill.unit.isMelee(a.unit) ) {
		a.unit.damages(skill, ceil(skill.unit.stats.armor*vars.value1/100));
	}
}
```

### 9-3. 위험도 판정 — `CU7Shield`와 **동일 클래스**

- 반사량 = **"받은 피해의 %"가 아니라 "착용자 자신의 최대 방어도의 5%"(고정값)** → **감쇠 없음** = `CU7Shield`(고정 상수)와 **동일한 "고정값 반사" 클래스**.
- **"겨자강장제 vs 겨자강장제" 성립 조건** = 두 유닛이 **둘 다 이 벨트 착용 + 서로 근접 교전** → 감쇠 없는 핑퐁. 미러전이 이 조건을 자동 성립시킴.

### 9-4. `CU7Shield`와의 차이 (정지까지 갈지는 **미확정**)

| 항목 | `CU7Shield` | `BeltAccBarbs` |
|---|---|---|
| 반사량 | `skill.value` (고정 상수) | `ceil(방어도 × 5%)` (**고정값**) |
| 조건 | 근접/원거리 **무관** | **근접(`isMelee`) 한정** |
| 기회공격 필터 | **있음**(`!isOpportunityAttack()`) | **없음** |
| `globalEvents` | `true` | 없음 |
| 결과 | **게임 완전 정지(soft-lock)** | 매 사이클 **고정값(≥1)이 실제 누적** → 방어도/체력이 0이 되면 끝날 가능성 |

- `BeltAccBarbs`는 매 사이클 **고정값이 실제로 들어가므로** 방어도/체력이 0이 되면 종료될 가능성이 있다(사용자도 "눈치채기 전에 끝나버렸다"고 보고) → **구조적 위험은 동일하나, 정지까지 가는지는 미확정.**

### 9-5. 반사 스킬 전수 대조

| 스킬 | 반사량 | 성격 |
|---|---|---|
| `CU7Shield` (L182966) | `skill.value` (고정 상수) | **무한 루프** — 본 문서에서 수정 완료 |
| **`BeltAccBarbs`** (L209665) | `ceil(방어도 × 5%)` (**고정값**) | **잠재 위험 (미수정)** |
| `DamageReturn` (L191111) | `ceil(a.dmg × 15%)` | 비율 → 자기제한 |
| `AgressiveShielding` (L191209 등) | `ceil(a.dmg × n%)` | 비율 → 자기제한 |

### 9-6. 향후 필요 시 적용할 수정안 (미적용)

- 방패 v1.0.1과 동일하게 **재진입 가드(`var retaliating`)** 를 `BeltAccBarbs` script에 이식.
- 또는 반사량을 **`a.dmg` 비율**로 변경(예: `ceil(a.dmg * n%)`)하여 자기제한화.
- **단, 사용자 확인 전 선제 진행 금지.**

---

## 10. 안전성 / 롤백

1. **최소 침습.** `skill.CU7Shield`의 `script` 필드 1곳만 교체. 다른 데이터·아이템 불변.
2. **전역 적용.** 스킬 정의 변경이므로 아군/적군 모두 동일 적용(의도된 동작).
3. **정상 반사 보존.** 재진입 가드는 "반사 실행 중"에만 작동 → 공격 1회당 정상 반사 유지.
4. **적용 안전장치.** 패치 `expected`가 vanilla script와 일치할 때만 적용(다른 값이면 거부).
5. **백업/롤백.** WTMM에서 모드를 **체크 해제한 뒤 변경 적용** 하면 vanilla로 복원.

---

## 11. 배운 것 / 함정

- 바닐라에 **양쪽이 같은 반사 패시브를 들면 성립하는 무한 반사**가 존재한다 — **미러 전투만의 문제가 아니다.**
- **"고정 피해"는 디버프(`Slackening`, `DamageBonusPercent`)로 줄일 수 없다** → 루프 차단은 **재진입 가드**로 해야 한다.
- 런타임 스크립트에서 `s.skillKind` 같은 **엔진 내부값은 상수 비교로 신뢰 불가** → 가드는 **`var` 플래그**(재진입 가드)로.
- 반사 스킬의 위험도는 **"반사량이 상수냐 비율이냐"** 로 갈린다. `ceil()`은 비율 반사에서 **최소 1**로 바닥을 만들어 "1데미지 핑퐁"을 유발할 수 있다.
- **미러전(`PitE1_Mirror`, "Les Imitateurs")은 적이 아군 장비를 복제**하므로, **어떤 고정값 반사든 자동으로 양쪽에 깔린다** → 미러전은 반사 루프 버그의 **"자동 재현 장치"** 다.

---

## 부록 A. 관련 파일 / 도구

| 파일 | 설명 |
|---|---|
| `mods_jackob\cu7shield-fix.zip` | **최종 모드** (v1.0.1, 재진입 가드, 확정) |
| `mods_jackob\cu7shield-loopfix.zip` | 1차 모드 (v1.0.0, `skillKind` 가드, **폐기 권장**) |
| `시로게임즈 리포트\뉴방패 무한 반사 버그\` | 시로게임즈 리포트 3종(한글/영어/코드) |
| `work\_str_s0.txt` | 세이브 문자열 덤프(버그 조건 실측, `MischiefMaker`+`ShieldUncoThief`) |
| `work\_cborder_out.txt` | 콜백 등록 순서 덤프(`onDamageDone` = 죽은 코드 확인) |
| `work\_dslreg_fn.txt` | 스킬 DSL 등록/`Skill` enum 매핑(`CU7Shield` = 필드 72) |
| `work\_q1.py`~`_q8.py/.txt` | `SkillEvent`/`skillKind`/`get_skillKind` 분석(v1.0.0 실패 원인) |
| `work\_items.py` / `_items_out.txt` | 아이템 persist uid → kind 매핑(헬레스/엘레니스 장비 실측) |
| `work\_heles.py` / `_heles_elenys.txt` | 헬레스(245)/엘레니스(223) 전 필드 덤프(§9 근거) |
| `res\data.cdb` | 작업본 cdb (L182966 `CU7Shield`, L209665 `BeltAccBarbs`) |

## 부록 B. 시로게임즈(Shiro Games) 버그 리포트

- 제목: **CU7Shield(방패 맞받아치기) 무한 반사 루프 — 양쪽이 같은 방패를 들면 게임 멈춤**
- 구성: 증상 / 재현 조건 / 원인(script 수준) / 수정 제안(재진입 가드) / 참고(동일 구조 반사 패시브)
- 산출물 3파일(`시로게임즈 리포트\뉴방패 무한 반사 버그\`):
  - `시로게임즈_버그보고_한글.txt` (제목 ≤100자, 본문 ≤2000자)
  - `ShiroGames_bug_report_english.txt`
  - `CU7Shield_script_reference.txt` (코드 첨부 — vanilla 전문 + 재진입 가드 수정안)
- 시로게임즈가 추천한 유사 이슈 = **본 버그와 동일** 확인.

---

*작성: 2026-11-22 (30차 — 방패 `CU7Shield` 무한 반사 버그/수정 문서 신규 작성 + 겨자강장제 `BeltAccBarbs` 잠재 위험 병기)*
