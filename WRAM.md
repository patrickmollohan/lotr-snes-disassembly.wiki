# WRAM Table
This is a table for documenting WRAM addresses and their purposes. The information in the table is subject to change as disassembly continues.

| Address | Symbol | Purpose | Read | Write | Notes |
|---------|:------:|:-------:|:----:|:-----:|-------|
| $0032<br>$0034 | TEMP | General | $80EF72 | $80EF60 | Stores temporary values such as the last frame of a dialog box or total strength/defense |
| $0092<br>$0093 | GOLD_L<br>GOLD_H | Inventory |  |  | Stores the current gold count |
| $00C2<br>$00C3 | DIALOG_LINE_L<br>DIALOG_LINE_H | Dialog Box |  |  | Stores the index of the string to be displayed in the dialog box |
| $021A | SELECTED_CHAR | Character Stats |  |  | Stores the currently selected character on the character stats screen |
| $0220<br>$0221 | SAM_HP_L<br>SAM_HP_H | Character Stats |  |  | Stores Sam's current health |
| $0222<br>$0223 | MERRY_HP_L<br>MERRY_HP_H | Character Stats |  |  | Stores Merry's current health |
| $0224<br>$0225 | FRODO_HP_L<br>FRODO_HP_H | Character Stats |  |  | Stores Frodo's current health |
| $0226<br>$0227 | PIPPIN_HP_L<br>PIPPIN_HP_H | Character Stats |  |  | Stores Pippin's current health |
| $0228<br>$0229 | LEGOLAS_HP_L<br>LEGOLAS_HP_H | Character Stats |  |  | Stores Legolas's current health |
| $022A<br>$022B | ARAGORN_HP_L<br>ARAGORN_HP_H | Character Stats |  |  | Stores Aragorn's current health |
| $022C<br>$022D | GIMLI_HP_L<br>GIMLI_HP_H | Character Stats |  |  | Stores Gimli's current health |
| $022E<br>$022F | GANDALF_HP_L<br>GANDALF_HP_H | Character Stats |  |  | Stores Gandalf's current health |
| $0230<br>$0231 | ? | ? |  |  | Maybe an indication Boromir was supposed to join the Fellowship? |
| $0232<br>$0233 | SAM_MAX_HP_L<br>SAM_MAX_HP_H | Character Stats |  |  | Stores Sam's maximum health |
| $0234<br>$0235 | MERRY_MAX_HP_L<br>MERRY_MAX_HP_H | Character Stats |  |  | Stores Merry's maximum health |
| $0236<br>$0237 | FRODO_MAX_HP_L<br>FRODO_MAX_HP_H | Character Stats |  |  | Stores Frodo's maximum health |
| $0238<br>$0239 | PIPPIN_MAX_HP_L<br>PIPPIN_MAX_HP_H | Character Stats |  |  | Stores Pippin's maximum health |
| $023A<br>$023B | LEGOLAS_MAX_HP_L<br>LEGOLAS_MAX_HP_H | Character Stats |  |  | Stores Legolas's maximum health |
| $023C<br>$023D | ARAGORN_MAX_HP_L<br>ARAGORN_MAX_HP_H | Character Stats |  |  | Stores Aragorn's maximum health |
| $023E<br>$023F | GIMLI_MAX_HP_L<br>GIMLI_MAX_HP_H | Character Stats |  |  | Stores Gimli's maximum health |
| $0240<br>$0241 | GANDALF_MAX_HP_L<br>GANDALF_MAX_HP_H | Character Stats |  |  | Stores Gandalf's maximum health |
| $0242<br>$0243 | SAM_EXP_L<br>SAM_EXP_H | Character Stats |  |  | Stores Sam's experience points |
| $0244<br>$0245 | MERRY_EXP_L<br>MERRY_EXP_H | Character Stats |  |  | Stores Merry's experience points |
| $0246<br>$0247 | FRODO_EXP_L<br>FRODO_EXP_H | Character Stats |  |  | Stores Frodo's experience points |
| $0248<br>$0249 | PIPPIN_EXP_L<br>PIPPIN_EXP_H | Character Stats |  |  | Stores Pippin's experience points |
| $024A<br>$024B | LEGOLAS_EXP_L<br>LEGOLAS_EXP_H | Character Stats |  |  | Stores Legolas's experience points |
| $024C<br>$024D | ARAGORN_EXP_L<br>ARAGORN_EXP_H | Character Stats |  |  | Stores Aragorn's experience points |
| $024E<br>$024F | GIMLI_EXP_L<br>GIMLI_EXP_H | Character Stats |  |  | Stores Gimli's experience points |
| $0250<br>$0251 | GANDALF_EXP_L<br>GANDALF_EXP_H | Character Stats |  |  | Stores Gandalf's experience points |
| $0252<br>$0253 | SAM_LVL_L<br>SAM_LVL_H | Character Stats |  |  | Stores Sam's current level |
| $0254<br>$0255 | MERRY_LVL_L<br>MERRY_LVL_H | Character Stats |  |  | Stores Merry's current level |
| $0256<br>$0257 | FRODO_LVL_L<br>FRODO_LVL_H | Character Stats |  |  | Stores Frodo's current level |
| $0258<br>$0259 | PIPPIN_LVL_L<br>PIPPIN_LVL_H | Character Stats |  |  | Stores Pippin's current level |
| $025A<br>$025B | LEGOLAS_LVL_L<br>LEGOLAS_LVL_H | Character Stats |  |  | Stores Legolas's current level |
| $025C<br>$025D | ARAGORN_LVL_L<br>ARAGORN_LVL_H | Character Stats |  |  | Stores Aragorn's current level |
| $025E<br>$025F | GIMLI_LVL_L<br>GIMLI_LVL_H | Character Stats |  |  | Stores Gimli's current level |
| $0260<br>$0261 | GANDALF_LVL_L<br>GANDALF_LVL_H | Character Stats |  |  | Stores Gandalf's current level |
| $0262<br>$0263 | SAM_WEAPON_L<br>SAM_WEAPON_H | Character Stats |  |  | Stores Sam's weapon |
| $0264<br>$0265 | MERRY_WEAPON_L<br>MERRY_WEAPON_H | Character Stats |  |  | Stores Merry's weapon |
| $0266<br>$0267 | FRODO_WEAPON_L<br>FRODO_WEAPON_H | Character Stats |  |  | Stores Frodo's weapon |
| $0268<br>$0269 | PIPPIN_WEAPON_L<br>PIPPIN_WEAPON_H | Character Stats |  |  | Stores Pippin's weapon |
| $026A<br>$026B | LEGOLAS_WEAPON_L<br>LEGOLAS_WEAPON_H | Character Stats |  |  | Stores Legolas's weapon |
| $026C<br>$026D | ARAGORN_WEAPON_L<br>ARAGORN_WEAPON_H | Character Stats |  |  | Stores Aragorn's weapon |
| $026E<br>$026F | GIMLI_WEAPON_L<br>GIMLI_WEAPON_H | Character Stats |  |  | Stores Gimli's weapon |
| $0270<br>$0271 | GANDALF_WEAPON_L<br>GANDALF_WEAPON_H | Character Stats |  |  | Stores Gandalf's weapon |
| $0272<br>$0273 | SAM_ARMOR_L<br>SAM_ARMOR_H | Character Stats |  |  | Stores Sam's armor |
| $0274<br>$0275 | MERRY_ARMOR_L<br>MERRY_ARMOR_H | Character Stats |  |  | Stores Merry's armor |
| $0276<br>$0277 | FRODO_ARMOR_L<br>FRODO_ARMOR_H | Character Stats |  |  | Stores Frodo's armor |
| $0278<br>$0279 | PIPPIN_ARMOR_L<br>PIPPIN_ARMOR_H | Character Stats |  |  | Stores Pippin's armor |
| $027A<br>$027B | LEGOLAS_ARMOR_L<br>LEGOLAS_ARMOR_H | Character Stats |  |  | Stores Legolas's armor |
| $027C<br>$027D | ARAGORN_ARMOR_L<br>ARAGORN_ARMOR_H | Character Stats |  |  | Stores Aragorn's armor |
| $027E<br>$027F | GIMLI_ARMOR_L<br>GIMLI_ARMOR_H | Character Stats |  |  | Stores Gimli's armor |
| $0280<br>$0281 | GANDALF_ARMOR_L<br>GANDALF_ARMOR_H | Character Stats |  |  | Stores Gandalf's armor |
| $02AA<br>$02AB<br>$02AC<br>$02AD<br>$02AE<br>$02AF<br>$02B0<br>$02B1<br>$02B2<br>$02B3<br>$02B4<br>$02B5 | INVENTORY_0<br>INVENTORY_1<br>INVENTORY_2<br>INVENTORY_3<br>INVENTORY_4<br>INVENTORY_5<br>INVENTORY_6<br>INVENTORY_7<br>INVENTORY_8<br>INVENTORY_9<br>INVENTORY_10<br>INVENTORY_11 | Inventory |  |  | Stores the currently obtained items |
| $02B6<br>$02B7 | CURR_ITEM_L<br>CURR_ITEM_H | Inventory |  |  | Stores the currently equipped item |
| $02C4 | JOY1_D1 | Joypad |  | $80F70E<br>$80F74A<br>$80F750 | Stores the value from JOY1L ($4218) |
| $02C5 | JOY_LOOP | Joypad |  | $80F776 | Stores a loop counter used for joypad/mouse loops |
| $02C8 | MOUSE_CON | Mouse | $80F702<br>$80F72A | $80F717 | Stores the connection status of the SNES mouse |
| $02CA | MOUSE_Y | Mouse |  | $80F71D | Stores the Y-direction status of the SNES mouse |
| $02CC | MOUSE_X | Mouse |  | $80F71A | Stores the X-direction status of the SNES mouse |
| $02CE | MOUSE_SPEED | Mouse |  | $80F78E | Stores the speed status of the SNES mouse |
| $02D0 | MOUSE_TURBO | Mouse |  | $80F720 | Stores the button turbo status of the SNES mouse |
| $02D2 | MOUSE_TRIG | Mouse |  | $80F723 | Stores the button trigger status of the SNES mouse |
| $02D4 | MOUSE_PREV | Mouse |  | $80F726 | Stores the previous switch status of the SNES mouse |
| $02D6 | JOY1_CON | Joypad |  | $80F734 | Stores the connection status of joypad 1 |
| $035A<br>$035B | CURR_SELECTED_ITEM_L<br>CURR_SELECTED_ITEM_H | Inventory |  |  | Stores the index of the currently highlighted item in the inventory screen |
| $035C<br>$035D | PREV_SELECTED_ITEM_L<br>PREV_SELECTED_ITEM_H | Inventory |  |  | Stores the index of the previously highlighted item in the inventory screen |
| $0374 | DIALOG_PROP | Dialog Box | $80EF67 || Stores the properties of the currently drawn dialog box |
| $03F3 | BOROMIR_HORN_USES | Inventory |  |  | Stores the number of times the Horn of Boromir was used |
| $03F5 | STUN_ORCS_TROLLS | Gameplay |  |  | Stores the stun state of orcs and trolls after using the Horn of Boromir |
| $0400 | SCREEN_BRIGHTNESS | Brightness |  |  | Stores the screen's brightness state |
| $0407 | CURR_FRAME | Frame Count | $80EF59<br>$80EF6F | $80854D<br>$8086A7 | Stores the frame count |
| $0465 | JOY1_STATE | Joypad | $80EF62 |  | Stores the current state of joypad 1 |
| $128F<br>$1290 | PLAYER_X_L<br>PLAYER_X_H | Position |  |  | Stores the player's current X position |
| $12B7<br>$12B8 | PLAYER_Y_L<br>PLAYER_Y_H | Position |  |  | Stores the player's current Y position |