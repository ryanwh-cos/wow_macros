# General Macros

General-purpose macros that are useful for any class.

---

## Target Nearest Enemy and Attack

Targets the nearest enemy and starts auto-attack.

```
/targetenemy [noexists]
/startattack
```

---

## Interact with Target

Interacts with your current target (talk to NPC, loot, etc.).

```
/interact target
```

---

## Assist Focus Target

Assists your focus target (attack their target).

```
/assist focus
```

---

## Set Focus

Sets your current target as your focus.

```
/focus
```

---

## Clear Target

Clears your current target.

```
/cleartarget
```

---

## Loot All Nearby Corpses

Loots all corpses in range.

```
/loot
```

---

## Who Am I Targeting?

Prints your target's name in chat.

```
/run if UnitExists("target") then print(UnitName("target")) end
```

---

## Sit / Stand Toggle

Sits if standing, stands if sitting.

```
/sit
```

---

## Say Target Name

Says your target's name in /say chat.

```
/run SendChatMessage("Attacking "..UnitName("target").."!", "SAY")
```

---

## Accept / Decline Group Invite

Accepts or declines the pending group invite.

```
/run AcceptGroup()
```

```
/run DeclineGroup()
```
