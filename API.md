# API
## Cards
    * Create Card: Inputs [GroupId, Text, ImageID, Title, Type, OptionID_1, OptionID_2, OptionID_3, OptionID_4]
    * Remove Card: Inputs [CardID]
    * View Card: Inputs [CardID] Output [Text, ImageID, Title, Type, OptionID_1, OptionID_2, OptionID_3, OptionID_4]
    * Edit Card: Inputs [CardID, GroupID, Text, ImageID, Title, Type, OptionID_1, OptionID_2, OptionID_3, OptionID_4]
    * Set Card Group: Inputs [CardID, GroupId]
    * Random Card: Inputs [] Outputs [CardId]
    * Get Card Image Inputs [CardImageID] Outputs [Image]
    * Set Card Image Inputs [CardImageID, Image]
    * AI Generated Card Inputs [Type] Outputs [Text, ImageID, Title, Type, OptionID_1, OptionID_2, OptionID_3, OptionID_4]
## Option (Multiple Choice)
   * Create Option 
   * Remove Option
   * View Option
   * Edit Option
   * Set Option Image
   * Get Option Image
## Groups
    * Create Group
    * Remove Group
    * View Group Contents
    * View Group List
    * Edit Group
## Gameplay
    * Start Game (creates new game)
    * Quit Game
    * Resume Game ? (do we need this??)
    * Choose Option/Input
    * Get Game Summary