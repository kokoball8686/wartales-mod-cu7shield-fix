# CU7Shield Infinite-Reflection Fix

**English** · [한국어](README.ko.md)

Fixes the infinite reflection bug where two units wearing the same CU7Shield keep damaging each other and freeze the game.

> ## ⚠️ Not needed on the new version (Wartales v1.0.49836)
>
> This mod was written for the **old version v1.0.48274**.
> In **v1.0.49836** (Knights of Fardensa DLC update), Shiro Games **fixed this bug at the root**:
> - Added the re-entrancy guard **`s.castOrigin?.kind != skill.kind`** to `skill/CU7Shield.skillEffect`
> - Split the reflection itself into a **new skill `CU7Shield_Skill`** (`mode 0`, `specialAnim:"AttackShield"`) invoked via `castSkill(...)`
>
> → Because the reflection now comes from a **new skill (a different kind)**, the infinite reflection loop ("reflected damage re-triggers your own shield") no longer occurs.
> **You do not need to install this mod on the new version.**

## Installation / Download

1. Download the latest `cu7shield-fix.zip` from this repository's **Releases**.
2. Launch **WTMM** (Wartales Mod Manager) and put the zip into WTMM's `mods` folder (you can also drag and drop it onto the window).
3. Check this mod in the list and click **Apply Changes**.
4. To revert, untick the mod in WTMM and press **Apply Changes**.

> Environment: **WTMM launcher** · **Wartales v1.0.48274** · mod package `cu7shield-fix.zip` (v1.0.1, id `legbreaker.cu7shield-no-infinite-loop`)

---

> Target game: **Wartales** (Shiro Games), v1.0.48274
> Modification target: `data.cdb` inside `res.pak` → `skill` sheet → `CU7Shield` (field `script`)
> Granting item: `ShieldUncoThief` ("the villain's flat-iron-shaped shield")
> Created: 2026-11-22 (session 30 — new shield bug document)
> Related work log: 작업일지.md §13-30 (session 27, root-cause analysis · first fix) / §13-31 (session 28, fixing v1.0.0's loss of reflection → v1.0.1) / §13-32 (session 29, potential risk of the mustard tonic)

This document records, **based on bytecode/data evidence**, the whole path of the
**"infinite damage bug where the game freezes when both sides wield the same shield"**:
root-cause analysis → first fix (v1.0.0, failed) → root-cause confirmation → final fix (v1.0.1, re-entrancy guard) → in-game success verification.
In addition, it also records the **potential risk of the mustard tonic (`BeltAccBarbs`)**, which belongs to the **same "fixed-value reflection" class** (§9, unpatched).

---

## 0. Summary (TL;DR)

| Item | Content |
|---|---|
| Symptom | When both sides wield `ShieldUncoThief` ("the villain's flat-iron-shaped shield") and deal skill damage to each other, **both sides endlessly exchange damage and the game freezes (no control)** |
| Representative repro | Arthes black-market mirror battle `PitE1_3` **"Les Imitateurs"** (`PitE1_Mirror`) |
| Real cause | The passive `CU7Shield`'s **reflected damage re-triggers the opponent's `CU7Shield`**, and there is **no re-entrancy guard / turn limit**. The reflection amount is a **fixed value (`skill.value`)**, so there is no decay either |
| Why a debuff can't break it | `Slackening` (`DamageBonusPercent -75`) **cannot reduce fixed damage** |
| First fix (v1.0.0, **failed**) | `if (s.skillKind == Skill.CU7Shield) return;` → in the runtime interpreter this is **always true**, so **even normal reflection is entirely lost** |
| Final fix (v1.0.1, **confirmed**) | A global `var retaliating` **re-entrancy guard** — blocks re-entrancy only while reflection is executing, normal reflection is preserved |
| Mod | `mods_jackob\cu7shield-fix.zip` (v1.0.1, `legbreaker.cu7shield-no-infinite-loop`) |
| Result | **In-game verification complete — "works very well" (infinite loop blocked + reflection preserved)** |
| Rollback | Untick the mod in WTMM and press **Apply Changes** (restores vanilla) |
| Accompanying note | Mustard tonic `BeltAccBarbs` = **same "fixed-value reflection" class** → potential infinite ping-pong risk (§9, **unpatched**) |

Key line:
> Whether a reflection skill is **infinite (runaway)** or **finite (self-limiting)** comes down to a single thing: whether **the reflection amount is a "constant (fixed value)" or a "ratio"**.
> `CU7Shield` is a constant, hence infinite → it can only be broken with a **re-entrancy guard**.

---

## 1. Symptoms

### 1-1. Phenomenon

- During play, in the mirror battle (`PitE1_Mirror`, "Les Imitateurs"), **both units endlessly exchange damage and the game freezes** (no control).
- Work log §13-30 save measurement: the mercenary record simultaneously contains `MischiefMaker` + `S_Captured_5_2` + **`ShieldUncoThief`** → the bug condition is confirmed to be met.

### 1-2. Reproduction conditions (confirmed)

- **Two mutually hostile units must both wear `ShieldUncoThief`**.
- It triggers when either of them deals **skill damage** to the opponent.
  - **Correction**: there is no `isMelee`/`isEngaged` check, so **melee "locking up" is not a condition**. Ranged damage is included too.
- **If only one side wields it, it ends with a single reflection**.
- The mirror battle (`PitE1_Mirror`) **duplicates** the ally's equipment for the enemy (engine hardcoding), so the condition **is automatically met** — but the cause itself is not the mirror battle.

---

## 2. Cause — `CU7Shield` reflection re-entrancy

### 2-1. Target skill / item

| Item | Value |
|---|---|
| Item | `ShieldUncoThief` ("the villain's flat-iron-shaped shield") — `props.skill: "CU7Shield"` |
| Skill | `CU7Shield` ("Coup de bouclier en retour" / shield counter-strike) — `res/data.cdb` L182966 |
| Reflection amount | `skill.value` = **fixed constant** (`scaledValue: 3`) |

### 2-2. Original (vanilla) script — the root of the loop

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

### 2-3. Why it becomes an infinite loop

1. A hits B → B's `CU7Shield.onDamageTaken` → `skillEffect` → **reflected damage to A**.
2. That reflected damage **triggers A's `CU7Shield.onDamageTaken` again** → re-reflection to B.
3. There is **no** recursion guard / turn limit → it never ends.
4. The reflection amount `skill.value` is a **fixed value**, so **it does not shrink each cycle** (no decay).
5. `Slackening` (`DamageBonusPercent -75`, L229058~229081) **cannot reduce fixed damage** → it cannot break the loop.

> Note: `onDamageDone(s)` is a **callback not registered with the engine (dead code)**.
> The only trigger that actually operates for `CU7Shield` is **`onDamageTaken`** (`work/_cborder_out.txt`).
> The reason it is still left as-is is given in §5-1 (no effect on behavior · minimally invasive).

---

## 3. First fix (v1.0.0) — `skillKind` guard → **failed**

### 3-1. What was attempted

Using the game's own idiom as-is (precedents: L183441 `if (s.skillKind != skill.kind) {...}`, L195324 `if (a.skillKind == Skill.QuickShieldBlow) return;`), I tried to determine "no re-reflection on damage caused by reflection" via a **`skillKind` constant comparison**.

```haxe
function skillEffect(s) {
	if (s.skillKind == Skill.CU7Shield) return;   // ← 반사로 생긴 피해엔 재반사 금지
	if (s.unit != null && !isGameMaster(s.unit) && s.target == skill.unit && s.unit != skill.unit) {
		s.unit.damages(skill, skill.value);
		s.unit.addStatus(Status.Slackening);
	}
}
```

### 3-2. Result — reflection entirely lost

- After applying it in-game, **the infinite loop disappeared, but reflection damage became zero times entirely** (user feedback: **"the reflection damage itself is completely gone???"**).
- Cause: in the runtime script interpreter, the comparison `s.skillKind == Skill.CU7Shield` evaluates to **always true** → it **blocks even the normal (non-self-skill) reflection entirely**.

---

## 4. Root cause confirmed (v1.0.0 failure analysis)

- `Skill.CU7Shield` = `$SkillKind_Impl_` field 72 (string idx 31869). (`work/_dslreg_fn.txt`)
- Analysis of `battle.skill.SkillEvent` (enum, 48 kinds) / `battle.skill.SkillTargetPreview` (type 1053) fields / `get_skillKind` (findex 9369) shows that
  **`s.skillKind` is not a reliable "self-skill discriminator" in the callback context**. (`work/_q1`~`_q8.py/.txt`)
- In other words, although there are many precedents for `skillKind` constant comparisons as a game idiom, **in the `onDamageTaken` context of `CU7Shield` the constant comparison did not hold** (→ v1.0.0 failure).

> Conclusion: **Do not rely on the engine's internal value (`skillKind`).** Build the guard using only the fields the original already used.

---

## 5. Final fix (v1.0.1) — re-entrancy guard (`var retaliating`)

### 5-1. Modified script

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

### 5-2. Design points

- It **does not rely on engine-internal values like `skillKind`** and uses only the fields the original already used (`s.unit`/`s.target`/`s.isOpportunityAttack()`/`s.isLastAttack()`) → eliminating regression risk.
- It blocks re-entrancy **only while reflection is executing** → **normal reflection (one or two exchanges per attack) is preserved**, and only the infinite loop terminates.
- The skill definition is **changed globally** → applied to **both** my units and enemy units.
- `onDamageDone` is dead code but is **preserved exactly as the original** (minimally invasive).

### 5-3. Mod (WTMM, v1.0.1, new file name)

| Item | Value |
|---|---|
| File | `mods_jackob\cu7shield-fix.zip` |
| manifest `id` | `legbreaker.cu7shield-no-infinite-loop` |
| manifest `name` | Shield Counter-Strike Infinite Loop Fix |
| manifest `version` | `1.0.1` |
| patch | `patches/cu7shield.json` → skill `CU7Shield` / `path: ["script"]` |
| zip entries | `manifest.json`, `patches/cu7shield.json`, `README.txt` |

Patch operation (`JACKOB_CDB_PATCH_V1`):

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

- `expected` = **the full pristine script** (verified: matches `res/data.cdb` L182966 exactly) → if it is already a different value, application is refused (safety mechanism).

---

## 6. In-game verification (v1.0.1)

- User confirmation: **"works very well"**
- Result: **infinite-loop blocking + reflection preservation both succeeded → v1.0.1 confirmed.**
- Deprecated: v1.0.0 (`cu7shield-loopfix.zip`) is **not to be used** (if v1.0.0 is installed, untick it and press Apply Changes, and use only v1.0.1).

---

## 7. Other reflection passives with the same skeleton (note — why they don't blow up)

| Skill | Granted by | Reflection amount | Nature |
|---|---|---|---|
| `CU7Shield` (L182966) | Shield `ShieldUncoThief` | `skill.value` (**fixed constant**) | **infinite loop** (fixed in this document) |
| `DamageReturn` | Pony armor `ArmorPlatePonyT2/T3/T4` (type `HorseArmor`), shield `ShieldThorn` ("Écu sanguinaire") | `ceil(a.dmg × 15%)` (**ratio**) | self-limiting |
| `AgressiveShielding` | Shield `ShieldUncoCompanions` ("Targe de la Fraternité") | `ceil(a.dmg × n%)` (**ratio**) | self-limiting |

- All three share the **same skeleton**: `onDamageTaken` → `a.unit.damages(...)` (no re-entrancy guard).
- However, `DamageReturn`/`AgressiveShielding` have a reflection amount of **15% of the incoming damage**, so it **decays each cycle**.
  Because of `ceil` (minimum 1), it ultimately **converges to "repeated 1-damage hits"**, and once armor/HP runs out it **ends**.
- → **The reason it was not a fatal infinite loop = the reflection amount is not a "constant (infinite)" but a "ratio (self-limiting)".**

---

## 8. Why "fixed value vs ratio" decides everything

- A reflection loop **creates damage back to the opponent** every cycle.
- If the reflection amount is a **ratio**, the damage **shrinks** each cycle and eventually converges to 0 (or the minimum 1) → the loop is **self-limiting**.
- If the reflection amount is a **fixed value (≥1)**, it **does not shrink** → it goes **infinite** until armor/HP reaches 0.
- Since `CU7Shield` is the latter, even a debuff (`Slackening`) cannot reduce it, and the **re-entrancy guard** was the only way to stop it.

---

## 9. Mustard tonic (`BeltAccBarbs`) — fixed-value reflection No. 2 (potential risk, **unpatched**)

> The conclusion on the question raised when the user witnessed "Heles vs Elenys" during a mirror battle in session 29 (**"Is there a possibility a bug occurs when two mustard tonics face off against each other?"**).
> **User's decision: because it has not been experienced directly yet, do not patch it (record only).**

### 9-1. Skill information

| Item | Value |
|---|---|
| Item | `BeltAccBarbs` ("Tonifiant à la moutarde" / mustard tonic) — belt (trinket) |
| Skill | `mode: 2`, `value1 = 5` — `res/data.cdb` L209665 |
| Granting unit (measured) | `trinket1` of Elenys (uid=223, `Protector`, `Captain`) |

### 9-2. script

```haxe
// res/data.cdb L209665  (value1 = 5)
function onDamageTaken(a) {
	if( skill.unit.isMelee(a.unit) ) {
		a.unit.damages(skill, ceil(skill.unit.stats.armor*vars.value1/100));
	}
}
```

### 9-3. Risk assessment — **same class** as `CU7Shield`

- Reflection amount = **not "a % of the damage received" but "5% of the wearer's own maximum armor" (a fixed value)** → **no decay** = the **same "fixed-value reflection" class** as `CU7Shield` (fixed constant).
- **Condition for "mustard tonic vs mustard tonic" to occur** = the two units **both wear this belt + engage each other in melee** → ping-pong with no decay. A mirror battle automatically establishes this condition.

### 9-4. Differences from `CU7Shield` (whether it reaches a freeze is **undetermined**)

| Item | `CU7Shield` | `BeltAccBarbs` |
|---|---|---|
| Reflection amount | `skill.value` (fixed constant) | `ceil(armor × 5%)` (**fixed value**) |
| Condition | melee/ranged **irrelevant** | **melee (`isMelee`) only** |
| Opportunity attack filter | **present** (`!isOpportunityAttack()`) | **absent** |
| `globalEvents` | `true` | none |
| Result | **complete game freeze (soft-lock)** | each cycle the **fixed value (≥1) actually accumulates** → likely to end once armor/HP reaches 0 |

- Because `BeltAccBarbs` **actually deals the fixed value** each cycle, it is likely to end once armor/HP reaches 0 (the user also reported "it ended before I noticed") → **the structural risk is the same, but whether it reaches a freeze is undetermined.**

### 9-5. Exhaustive comparison of reflection skills

| Skill | Reflection amount | Nature |
|---|---|---|
| `CU7Shield` (L182966) | `skill.value` (fixed constant) | **infinite loop** — fixed in this document |
| **`BeltAccBarbs`** (L209665) | `ceil(armor × 5%)` (**fixed value**) | **potential risk (unfixed)** |
| `DamageReturn` (L191111) | `ceil(a.dmg × 15%)` | ratio → self-limiting |
| `AgressiveShielding` (L191209 etc.) | `ceil(a.dmg × n%)` | ratio → self-limiting |

### 9-6. Fix proposal to apply in the future if needed (not applied)

- Port the **re-entrancy guard (`var retaliating`)** into the `BeltAccBarbs` script, the same as for the shield v1.0.1.
- Or change the reflection amount to a **`a.dmg` ratio** (e.g. `ceil(a.dmg * n%)`) to make it self-limiting.
- **However, do not proceed proactively before user confirmation.**

---

## 10. Safety / rollback

1. **Minimally invasive.** Only one place, the `script` field of `skill.CU7Shield`, is replaced. Other data and items are unchanged.
2. **Global application.** Because the skill definition is changed, it applies equally to allies and enemies (intended behavior).
3. **Normal reflection preserved.** The re-entrancy guard operates only "while reflection is executing" → normal reflection is preserved per attack.
4. **Application safety mechanism.** It is applied only when the patch `expected` matches the vanilla script (if it is a different value, it is refused).
5. **Backup/rollback.** Unticking the mod in WTMM and pressing **Apply Changes** restores vanilla.

---

## 11. Lessons learned / pitfalls

- In vanilla there exists an **infinite reflection that occurs when both sides wield the same reflection passive** — **it is not a mirror-battle-only problem.**
- **"Fixed damage" cannot be reduced by a debuff (`Slackening`, `DamageBonusPercent`)** → loop blocking must be done with a **re-entrancy guard**.
- In runtime scripts, **engine-internal values such as `s.skillKind` cannot be trusted in constant comparisons** → make the guard a **`var` flag** (re-entrancy guard).
- The riskiness of a reflection skill depends on **"whether the reflection amount is a constant or a ratio"**. `ceil()` can create a floor of **minimum 1** in ratio reflection, causing "1-damage ping-pong".
- Because **the mirror battle (`PitE1_Mirror`, "Les Imitateurs") duplicates the ally's equipment for the enemy**, **any fixed-value reflection is automatically placed on both sides** → the mirror battle is an **"automatic reproduction device"** for reflection-loop bugs.

---

## Appendix A. Related files / tools

| File | Description |
|---|---|
| `mods_jackob\cu7shield-fix.zip` | **Final mod** (v1.0.1, re-entrancy guard, confirmed) |
| `mods_jackob\cu7shield-loopfix.zip` | First mod (v1.0.0, `skillKind` guard, **recommended to discard**) |
| `시로게임즈 리포트\뉴방패 무한 반사 버그\` | Three Shiro Games reports (Korean/English/code) |
| `work\_str_s0.txt` | Save string dump (bug-condition measurement, `MischiefMaker`+`ShieldUncoThief`) |
| `work\_cborder_out.txt` | Callback registration order dump (`onDamageDone` = confirmed dead code) |
| `work\_dslreg_fn.txt` | Skill DSL registration / `Skill` enum mapping (`CU7Shield` = field 72) |
| `work\_q1.py`~`_q8.py/.txt` | `SkillEvent`/`skillKind`/`get_skillKind` analysis (cause of the v1.0.0 failure) |
| `work\_items.py` / `_items_out.txt` | Item persist uid → kind mapping (Heles/Elenys equipment measurement) |
| `work\_heles.py` / `_heles_elenys.txt` | Full field dump of Heles (245)/Elenys (223) (basis for §9) |
| `res\data.cdb` | Working cdb (L182966 `CU7Shield`, L209665 `BeltAccBarbs`) |

## Appendix B. Shiro Games bug report

- Title: **CU7Shield (shield counter-strike) infinite reflection loop — the game freezes when both sides wield the same shield**
- Structure: symptom / reproduction conditions / cause (script level) / fix proposal (re-entrancy guard) / references (reflection passives with the same structure)
- Three output files (`시로게임즈 리포트\뉴방패 무한 반사 버그\`):
  - `시로게임즈_버그보고_한글.txt` (title ≤100 characters, body ≤2000 characters)
  - `ShiroGames_bug_report_english.txt`
  - `CU7Shield_script_reference.txt` (code attached — full vanilla script + re-entrancy-guard fix proposal)
- The similar issue Shiro Games recommended = confirmed to be **the same as this bug**.

---

*Authoring: 2026-11-22 (session 30 — new document for the shield `CU7Shield` infinite-reflection bug/fix + accompanying note on the potential risk of the mustard tonic `BeltAccBarbs`)*
