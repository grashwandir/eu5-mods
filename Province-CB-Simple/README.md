# Province CB Simple

An EU4-style "Claim Province" casus belli: claim a province from a neighbour, then go to war for it.

> **Currently switched off:** the claim is hidden from the list of casus belli you can create. To use it, open `in_game/common/casus_belli/cb_claim_province.txt` and change `always = no` to `always = yes` in the `create_visible` block.

## Features

- **Claim Province casus belli:** can target any province of a country that borders you or one of your subjects.
- **Lasts 10 years** once created.
- **Dedicated war goal:** take the claimed province. Holding it earns war score over time.
- **A price for easy claims:** conquering or subjugating costs 25% more in the peace deal.
