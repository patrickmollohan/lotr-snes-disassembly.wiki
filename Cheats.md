| Description | Pro Action Replay | Game Genie |
|:------------|:-----------------:|:----------:|
| All characters are invincible <sup>\[[1](#note-1)\]</sup> | 80C2D6:BD | 82A2-CF6D |
| Character 1 experience = 9999 | 7E0246:99<br />7E0247:99 | BBD0-B286<br />BBD0-B2E6 |
| Character 1 health = 9999 | 7E0224:99<br />7E0225:99 | BBD4-B276<br />BBD4-B256 |
| Character 1 max health = 9999 | 7E0236:99<br />7E0237:99 | BBD7-B286<br />BBD7-B2E6 |
| Character 2 experience = 9999 | 7E0248:99<br />7E0249:99 | BBD0-B376<br />BBD0-B356 |
| Character 2 health = 9999 | 7E0226:99<br />7E0227:99 | BBD4-B286<br />BBD4-B2E6 |
| Character 2 max health = 9999 | 7E0238:99<br />7E0239:99 | BBD7-B376<br />BBD7-B356 |
| Disable all horizontal collisions <sup>\[[2](#note-2)\]</sup> | 80E0C7:80 | 6D3A-4FAD |
| Disable all vertical collisions <sup>\[[2](#note-2)\]</sup> | 80E134:80 | 6D37-1FDD |
| Fix Moria passwords <sup>\[[3](#note-3)\]</sup> | 81A35C:0C<br />81A390:0C<br />81CBF1:0C | DAC9-37D0<br />DACB-3DD0<br />DAAE-3D01 |
| Frodo starts with 1892 health <sup>\[[4](#note-4)\]</sup> | 81A2FA:92<br />81A2FB:18 | B4CE-C460<br />F6CE-C4A0 |
| Noclip <sup>\[[5](#note-5)\]</sup> | 80E643:11 | FF30-CDAF |

<div id="note-1" name="note-1">1. Changes "STA.W $0220,X" to "LDA.W $0220,X".</div>
<div id="note-2" name="note-2">2. You must disable this in order to interact with objects such as doors. Credits to ClAndrew.</div>
<div id="note-3" name="note-3">3. Fix for Moria password bug. Credits to ClAndrew.</div>
<div id="note-4" name="note-4">4. Gaining more than 9999 HP results in an overflow, causing Frodo to die in one hit.</div>
<div id="note-5" name="note-5">5. Only disables collisions with walls; doesn't affect objects.</div>