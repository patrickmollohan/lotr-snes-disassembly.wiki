## General
| Description | Address | Value | Game Genie | Pro Action Replay |
|:------------|:-------:|:-----:|:----------:|:-----------------:|
| All characters are invincible <sup>\[[1](#note-1)\]</sup> | 80C2D6 | BD | 82A2-CF6D | 80C2D6BD |
| Disable all horizontal collisions <sup>\[[2](#note-2)\]</sup> | 80E0C7 | 80 | 6D3A-4FAD | 80E0C780 |
| Disable all vertical collisions <sup>\[[2](#note-2)\]</sup> | 80E134 | 80 | 6D37-1FDD | 80E13480 |
| Disable wall collisions only <sup>\[[3](#note-3)\]</sup> | 80E643 | 11 | FF30-CDAF | 80E64311 |
| Fix Moria passwords <sup>\[[4](#note-4)\]</sup> | 81A35C<br />81A390<br />81CBF1 | 0C<br />0C<br />0C | DAC9-37D0<br />DACB-3DD0<br />DAAE-3D01 | 81A35C0C<br />81A3900C<br />81CBF10C |


## Characters
### Frodo Baggins
| Description | Address | Value | Game Genie | Pro Action Replay |
|:------------|:-------:|:-----:|:----------:|:-----------------:|
| Health is always 9999 | 7E0224<br />7E0225 | 99<br />99 | BBD4-B276<br />BBD4-B256 | 7E022499<br />7E022599 |
| Max health is always 9999 | 7E0236<br />7E0237 | 99<br />99 | BBD7-B286<br />BBD7-B2E6 | 7E023699<br />7E023799 |
| Experience is always 9999 | 7E0246<br />7E0247 | 99<br />99 | BBD0-B286<br />BBD0-B2E6 | 7E024699<br />7E024799 |
| Start with 1892 health <sup>\[[5](#note-5)\]</sup> | 81A2FA<br />81A2FB | 92<br />18 | B4CE-C460<br />F6CE-C4A0 | 81A2FA92<br />81A2FB18 |

### Pippin Took
| Description | Address | Value | Game Genie | Pro Action Replay |
|:------------|:-------:|:-----:|:----------:|:-----------------:|
| Health is always 9999 | 7E0226<br />7E0227 | 99<br />99 | BBD4-B286<br />BBD4-B2E6 | 7E022699<br />7E022799 |
| Max health is always 9999 | 7E0238<br />7E0239 | 99<br />99 | BBD7-B376<br />BBD7-B356 | 7E023899<br />7E023999 |
| Experience is always 9999 | 7E0248<br />7E0249 | 99<br />99 | BBD0-B376<br />BBD0-B356 | 7E024899<br />7E024999 |

### Legolas
| Description | Address | Value | Game Genie | Pro Action Replay |
|:------------|:-------:|:-----:|:----------:|:-----------------:|
| Health is always 9999 | 7E0228<br />7E0229 | 99<br />99 | BBD4-B376<br />BBD4-B356 | 7E022899<br />7E022999 |
| Max health is always 9999 | 7E023A<br />7E023B | 99<br />99 | BBD7-B386<br />BBD7-B3E6 | 7E023A99<br />7E023B99 |
| Experience is always 9999 | 7E024A<br />7E024B | 99<br />99 | BBD0-B386<br />BBD0-B3E6 | 7E024A99<br />7E024B99 |

### Aragorn
| Description | Address | Value | Game Genie | Pro Action Replay |
|:------------|:-------:|:-----:|:----------:|:-----------------:|
| Health is always 9999 | 7E022A<br />7E022B | 99<br />99 | BBD4-B386<br />BBD4-B3E6 | 7E022A99<br />7E022B99 |
| Max health is always 9999 | 7E023C<br />7E023D | 99<br />99 | BBD7-BE76<br />BBD7-BE56 | 7E023C99<br />7E023D99 |
| Experience is always 9999 | 7E024C<br />7E024D | 99<br />99 | BBD0-BE76<br />BBD0-BE56 | 7E024C99<br />7E024D99 |

### Gimli
| Description | Address | Value | Game Genie | Pro Action Replay |
|:------------|:-------:|:-----:|:----------:|:-----------------:|
| Health is always 9999 | 7E022C<br />7E022D | 99<br />99 | BBD4-BE76<br />BBD4-BE56 | 7E022C99<br />7E022D99 |
| Max health is always 9999 | 7E023E<br />7E023F | 99<br />99 | BBD7-BE86<br />BBD7-BEE6 | 7E023E99<br />7E023F99 |
| Experience is always 9999 | 7E024E<br />7E024F | 99<br />99 | BBD0-BE86<br />BBD0-BEE6 | 7E024E99<br />7E024F99 |

## Inventory

<div id="note-1" name="note-1">1. Changes "STA.W $0220,X" to "LDA.W $0220,X".</div>
<div id="note-2" name="note-2">2. You must disable this in order to interact with objects such as doors. Credits to ClAndrew.</div>
<div id="note-3" name="note-3">3. Only disables collisions with walls; doesn't affect objects.</div>
<div id="note-4" name="note-4">4. Fix for Moria password bug. Credits to ClAndrew.</div>
<div id="note-5" name="note-5">5. Gaining more than 9999 HP results in an overflow, causing the character to die in one hit.</div>