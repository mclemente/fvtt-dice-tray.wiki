# Customizing Dice Tray
This article is intended for general users who want to customize their world's dice tray.

You can access the menu below by going into the module's settings.

![image](https://github.com/mclemente/fvtt-dice-tray/assets/5288872/b51e1de8-40cc-460b-a164-2d82dae5ee6c)

## Editing Dice
To edit a button, just click it and the Dice Creator will load up with the button's data.

## Deleting Dice
To delete a button, just right-click it and it will be gone.

## Creating your own dice
Clicking the `+ Create Dice` button will open a new dialog:

![image](https://github.com/mclemente/fvtt-dice-tray/assets/5288872/db4f3b35-c464-4d16-949b-806abc6344f3)

> [!NOTE]  
> You need to Save Changes. Doing any sort of change (like creating/editing a die or resetting to defaults) won't apply the changes otherwise.

### Formula
The actual dice's formula, like `d4` or `2d6`. It doesn't support additional modifiers (e.g. `d4+1`, `d6-1`).

You can also add a custom roll command by setting the formula as the command. For example, the Daggerheart system has a `/dr` formula for its Duality Roll command. It supports additional dice formula (e.g. `/dr d4`).

> [!IMPORTANT]  
> Formulas are exclusive between the buttons, creating two buttons with the same formula will lead to one overwriting the other upon editing one of them.

### Row
The row the button will be shown. On most games the dice tray will only have one dice row, but it can support as many as your screen can fit (please don't actually do this).

Bear in mind this assumes 0 is the first row.

### Image
An image (suggested formats are .png, .svg, and .webp).

You can leave this field blank. If no image and no label is provided, the Formula will be used as if it were a label.

### Label
![image](https://github.com/mclemente/fvtt-dice-tray/assets/5288872/2902a2ef-ee18-4917-972a-b5c991727913)

The label of the button if no image is provided. If no image and no label is provided, the Formula will be used as if it were a label.

Use case: tables where the dice have no image, users that prefer the dice names instead, etc.

### Tooltip
![image](https://github.com/mclemente/fvtt-dice-tray/assets/5288872/d9bc6635-cc74-4055-9315-076ff276a6b5)

A tooltip that is shown when hovering the mouse over the button. If none is set, the Formula will be shown instead.

Use case: Dice Formula that aren't as clear to users. For example, Foundry's Fate Dice (`4df`) and the Star Wars FFG's system dice (`dp`, `di`, `ds`).

### Color
![image](https://github.com/mclemente/fvtt-dice-tray/assets/5288872/a8ddaa69-86d9-4344-9cdc-e85d9fbc2544)
![image](https://github.com/mclemente/fvtt-dice-tray/assets/5288872/9690904c-580b-4f69-bb1a-35f9c72df6a6)

The color used for the button. Default is #ffffff (white).

Use case: any game where dice shapes are repeated, such as the [Star Wars FFG system's dice](https://github.com/mclemente/fvtt-dice-tray/assets/5288872/e8c1e1b1-2fa5-4075-926d-c9693bf22ac5).