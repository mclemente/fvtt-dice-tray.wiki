# Customizing Dice Tray

You can customize the tray by going into the Dice Row Configuration, located on the module's settings.

<img width="464" height="607" alt="image" src="https://github.com/user-attachments/assets/b0480a6f-44e1-426a-be81-8cabadaa1e70" />

Compact Mode keeps the tray's contents within a single row, while the normal mode separates the dice from the rest and also supports additional dice rows. The suggested maximum number of dice per row is 7.

The Preview is how the tray will look like once you save, and the Dice Pool is the list of all the available dice that aren't on the tray yet.

You can edit a die by clicking it, while right-click removes it from the Preview or delete it from the module's settings.

You can reposition dice among the Preview by dragging and dropping them with your mouse.

## Creating Drawers
A drawer is a die button that contains other die, and it shows up on the tray by brifly holding left-click over the corresponding button. In the image above, the d10 is a drawer containing the d100.

You can create a drawer by dragging a die over another die (instead of repositioning it left or right). There is no limit to how many dice can be added to a drawer.

## Creating a Die
Clicking the `+ Create Dice` button will open a new dialog:

<img width="463" height="699" alt="image" src="https://github.com/user-attachments/assets/99792e11-6940-4252-9022-44effaa55d7b" />

> [!NOTE]  
> Created Dice and any other changes are only applied after you Save Changes on the Dice Rows Configuration.

### Formula
The actual dice's formula, like `d4` or `2d6`. It doesn't support additional modifiers (e.g. `d4+1`, `d6-1`).

You can also add a custom roll command by setting the formula as the command. For example, the Daggerheart system has a `/dr` formula for its Duality Roll command. It supports additional dice formula (e.g. `/dr d4`).

> [!IMPORTANT]  
> Formulas are exclusive between the buttons, creating two buttons with the same formula will lead to one overwriting the other upon editing one of them.

### Row
The row the button will be displayed. On most games the dice tray will only have one dice row, but it can support as many as you want.

### Image
An image (suggested formats are .png, .svg, and .webp).

You can leave this field blank. If no image and no label is provided, the Formula will be used as if it were a label.

### Label
The label of the button if no image is provided. If no image and no label is provided, the Formula will be shown instead.

![image](https://github.com/mclemente/fvtt-dice-tray/assets/5288872/2902a2ef-ee18-4917-972a-b5c991727913)

### Tooltip
A tooltip that is shown when hovering the mouse over the button, for dice with not-so-obvious formulas (e.g. Fate Dice's `4df`). If none is set, the Formula will be shown instead.


![image](https://github.com/mclemente/fvtt-dice-tray/assets/5288872/d9bc6635-cc74-4055-9315-076ff276a6b5)

### Color
The color used for the button, especially useful on games with repeated dice shapes. Default is #ffffff (white).

![image](https://github.com/mclemente/fvtt-dice-tray/assets/5288872/e8c1e1b1-2fa5-4075-926d-c9693bf22ac5)

### Alternative Display
This is an alternative mode to display images in case they don't load normally.