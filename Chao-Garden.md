### Creating the file
You do not need to compile Sonic for this project.

Create a directory `YourCharacter/src/main/resources/TheHedgehog/localization/eng`

Create a `SonicChaoGardenStrings.json`

```
// inside YourCharacter/src/main/resources/TheHedgehog/localization/eng/SonicChaoGardenStrings.json
{
  "the character": {
      "DRINK": "Dialogue after someone chooses to give Chaos Soda to your character",
      "DRINKCOLOR": "Can be hexadecimal. It will then be applied to every word in "DRINK"",
      "DRINKSOUND": "Will play after giving Chaos Soda",
      "TALK": "Dialogue after picking character's card from the Discussion"
  }
}
```

### Testing the event

- Ensure that the `Enable custom events for all characters` is checked in the Hedgehog config.
- Go start a run or use Run Resumer.
- Go into Dev Console via <kbd>`</kbd>
- Use the `chaossoda` command to get a Potion Belt and replace all potions with Chaos Soda.
- Use the `chaog insert_your_character_name` command to ensure your character comes up
- Type `event BlueHedgehog:ChaoGarden`
