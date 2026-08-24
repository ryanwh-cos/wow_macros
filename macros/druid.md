# Druid Macros

Macros for the Druid class in WoW Classic Era.

---

## Cat Form / Bear Form Toggle

Shifts to Cat Form normally, Bear Form when shift-held.

```
/cast [nomod] Cat Form
/cast [mod:shift] Dire Bear Form
```

---

## Cancel Form / Cast Spell

Cancels current form and casts Healing Touch.

```
/cancelaura Cat Form
/cancelaura Dire Bear Form
/cast Healing Touch
```

---

## Prowl (Cat Form Only)

Enters Prowl (stealth) when in Cat Form.

```
/cast [form:3] Prowl
```

---

## Faerie Fire

Applies Faerie Fire to your target.

```
/cast Faerie Fire
```

---

## Innervate

Casts Innervate on a friendly target or yourself.

```
/cast [help,nodead] Innervate; [target=player] Innervate
```

---

## Rebirth (Battle Rez)

Casts Rebirth on a dead friendly target.

```
/cast [help,dead] Rebirth
```

---

## Feral Charge (Bear Form)

Uses Feral Charge when in Bear Form.

```
/cast [form:1] Feral Charge
```

---

## Moonfire

Casts Moonfire on your target.

```
/cast Moonfire
```
