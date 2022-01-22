Sometimes you want a Phase that can only be unlocked when a prior Phase is unlocked. This is super easy using the advancement system, which allows you to parent another advancement:

```json
{
  "parent": "test:phases/phase_one",
  "rewards": {
    "phases": [
      "two"
    ]
  },
  "criteria": {
    "killed_blaze": {
      "trigger": "minecraft:inventory_changed",
      "conditions": {
        "items": [
          {
            "items": [
              "minecraft:blaze_rod"
            ]
          }
        ]
      }
    }
  },
  "requirements": [
    [
      "killed_blaze"
    ]
  ]
}
```