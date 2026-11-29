# Bloodbath

A mod for [FOSSaber](https://github.com/Rolandjg/FOSSaber).

Raw meat blocks with a bone that marks where your swing starts, butcher's cleavers, blood sprays along the cut, splatter on the track, and a charred skull for a bomb.

## Install

In the game: **Mods → Browse**, pick *Bloodbath* and press **Install**. Or **Mods → Install
from GitHub** and type `Rolandjg/fossaber-bloodbath`.

## How it's made

Notes turn with their cut direction (`upright = false`, `size = false`): meat blocks with a bone on the side the swing starts from, plus blood sprays aimed along `cut.direction` and splats pooled on the track.

See the [modding guide](https://github.com/Rolandjg/FOSSaber/blob/main/docs/modding.md) for the
Lua API.
