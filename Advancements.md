You can grant players a Phase based on advancement criteria. Here is a simple example that grants the phase `one` when the player picks up cobblestone:

`/data/test/advancements/phases/phase_one.json`
```json
{
  "parent": "gamephases:phases/root",
  "rewards": {
    "phases": [
      "one"
    ]
  },
  "criteria": {
    "has_cobblestone": {
      "trigger": "minecraft:inventory_changed",
      "conditions": {
        "items": [
          {
            "items": [
              "minecraft:cobblestone"
            ]
          }
        ]
      }
    }
  },
  "requirements": [
    [
      "has_cobblestone"
    ]
  ]
}
```