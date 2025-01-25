# API
## Cards
    * Create Card: Inputs [GroupId, Creator, Text, CardImageID, Title, Type, OptionID_1, OptionID_2, OptionID_3, OptionID_4]
    * Remove Card: Inputs [CardID]
    * View Card: Inputs [CardID] Output [Text, Creator, CardImageID, Title, Type, OptionID_1, OptionID_2, OptionID_3, OptionID_4]
    * Edit Card: Inputs [CardID, GroupID, Creator, Text, CardImageID, Title, Type, OptionID_1, OptionID_2, OptionID_3, OptionID_4]
    * Set Card Group: Inputs [CardID, GroupId]
    * Random Card: Inputs [] Outputs [CardId]
    * Create Card Image: Inputs [Image]
    * Get Card Image: Inputs [CardImageID] Outputs [Image]
    * Set Card Image: Inputs [CardImageID, Image]
    * AI Generated Card: Inputs [Type] Outputs [Text, ImageID, Title, Type, OptionID_1, OptionID_2, OptionID_3, OptionID_4]
## Option (Multiple Choice)
   * Create Option: Inputs [Text, OptionImageID, Type]
   * Remove Option: Inputs [OptionID]
   * View Option: Inputs [OptionID] Outputs [Text, OptionImageID, Type]
   * Edit Option: Inputs [OptionID, Text, OptionImageID, Type]
   * Set Option Image: Inputs [OptionImageID, Image]
   * Create Option Image: Inputs [Image]
   * Get Option Image: Inputs [OptionImageID]
## Groups
    * Create Group: Inputs [Creator, Title, Description, LIST Card IDs]
    * Remove Group: Inputs [GroupID]
    * View Group Info: Inputs [GroupID] Outputs[Creator, Title, Description]
    * View Group Cards: Inputs [GroupID] Outputs[List CardID]
    * View Group List: Inputs [] Outputs[List GroupID]
    * Edit Group Info: Inputs [GroupID, Creator, Title, Description]
    * Group Add Card: Inputs [GroupID, CardID]
    * Group Remove Card: Inputs [GroupID, CardID]
## Gameplay
    * Start Game (creates new game)
    * Quit Game
    * Resume Game ? (do we need this??)
    * Choose Option/Input
    * Get Game Summary