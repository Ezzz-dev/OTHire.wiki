### #1 How can I enable loot messages?

[Here](https://github.com/TwistedScorpio/OTHire/blob/2bfb4b6f361ac441889b5b6422d689bd4a04645d/data/creaturescripts/scripts/login.lua#L15) change from `false` to `true`.

### #2 How to enable/change exp stage?

Make sure it's enabled in [config.lua](https://github.com/TwistedScorpio/OTHire/blob/8fd6b7587273fc92538a71e44fd3884b9c1e259d/config.lua#L156), then edit desired rates in [exp_stages.lua](https://github.com/TwistedScorpio/OTHire/blob/8fd6b7587273fc92538a71e44fd3884b9c1e259d/data/exp_stages.lua#L4).

### #3 How to get NPCs to sell runes with 100 charges?

Check this comment -> https://github.com/TwistedScorpio/OTHire/issues/68#issuecomment-246087138

### #4 How to sell/buy items at NPC if they share part of the name?

If you need a NPC to negotiate, exemple, *arrow* and *burst arrow*. You need the **generic** one to go **after** the **specific** one in the npc list.

	shopModule:addSellableItem({'hand axe'}, 2380, 4)
	shopModule:addSellableItem({'axe'}, 2386, 7)
