## The Plus Letter And Trailing Space Removal

Everyone knows how frustrating is to end up with trailing spaces if you want to show a factions prefix but a player doesn't have any faction `[VIP] ⠀kangarko: Hi!`.

That's why we made all variables support the "+" operators in front, or at the end of them. Even PlaceholderAPI variables are supported. 

By adding the + at the end or the start of a variable, such as "{player_group+}", we only add an extra space after it if there's an actual variable set. If there is no variable, you will not end up with a trailing space.
