The data is laid out as follows:
```lua
artifacts = {
    [artifactID] = { -- itemID of the artifact
        name = string,
        icon = number,
        unspentPower = number, -- amount of artifact power that can be spent for purchasing traits
        numRanksPurchased = number, -- amount of purchased ranks
        numRanksPurchasable = number, -- amount of ranks available for purchase
        power = number, -- amount of power gained for the next rank (the bar value of the artifact xp bar)
        maxPower = number, -- amount of total power until the next rank
        powerForNextRank = number, -- amount of power needed for the next rank (=maxPower - power)
        isDisabled = boolean, -- whether the artifact is disabled
        traits = { -- a table containing the known traits
            {
                traitID = number,
                spellID = number,
                name = string,
                icon = number,
                currentRank = number,
                maxRank = number,
                bonusRanks = number, -- amount of bonus ranks from relics
                isGold = boolean, -- true for traits that have the elite border in the stock ui
                isStart = boolean, -- true for the first learnable trait
                isFinal = boolean, -- true for the last purchasable trait
                maxRanksFromTier = number,
                tier = number,
            },
        },
        relics = { -- a table containing the artifact relics slots
            {
                type = string, -- use _G["RELIC_SLOT_TYPE_"..type:upper()] to get a localized string
                isLocked = boolean, -- true if the slot is locked and relics cannot be placed in it
                name = string|nil, -- name of the currently placed relic if the slot is unlocked
                icon = number|nil, -- icon of the currently placed relic if the slot is unlocked
                itemID = number|nil, -- itemID of the currently placed relic if the slot is unlocked
                link = string|nil, -- item link of the currently placed relic if the slot is unlocked
                itemLevelIncrease = number, -- the amount of item levels provided by the relic
            },
        },
    },
}
```