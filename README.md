Showing the Talent Menu

Custom HUD and Controller classes were implemented to handle the talent tree menu. The Controller listens for the N key input action to toggle the talent tree selector. Both classes have corresponding Blueprints, with the HUD Blueprint contained inside the Controller Blueprint.

Talent Button

A custom button class was implemented to handle the talent’s tier, image, description, assignable points, and all visual logic. It manages the button’s appearance when the talent is locked, when points are assigned, and when the talent is fully upgraded. The button also handles input logic: left-click adds a point and right-click removes a point, with checks to prevent exceeding the assignable points or going below zero, and it verifies whether the talent is unlocked before applying changes. Additionally, it holds a reference to the player to update the player’s talent points when points are added or removed from the button. A corresponding Widget Blueprint (WBP) can be copied and customized to change its values.

Handling Nodes

Custom Branch and Tier structs were implemented to manage the points required to unlock each tier, handle the lock and unlock logic of talent buttons, and assign the talents of the branch to their respective Tier struct. There are corresponding WBPs for each specialization, each containing different talents.

Navigation through the Talent Menu

A custom class, TalentTreeSelector, handles the visibility of each specialization, tracks the points spent, and displays how many points the player has available for assigning to talents. It also shows the specialization’s image and updates the color of the specialization’s name to indicate which specialization is selected. A single WBP contains the three WBP branches mentioned previously.
