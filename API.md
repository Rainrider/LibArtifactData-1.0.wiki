##### `:ForceUpdate()`
Forces a complete scan of all obtained artifacts.

---
##### `:GetAcquiredArtifactPower(artifactID)`
Returns the total amount of artifact power acquired for the requested `artifactID`, or for all artifacts if `artifactID` is omitted.
  1. `artifactID` (*number* or *nil*) - the artifactID to look up

_Returns:_
  1. `amountPowerAcquired` (*number*)

---
##### `:GetActiveArtifactID()`
Returns the itemID or the currently active artifact. The active artifact is always the equipped one but not vice versa.

_Returns:_
  1. `artifactID` (*number*)

---
##### `:GetAllArtifactsInfo()`
Returns the data for all artifacts.

_Returns:_
  1. `data` (*table*) - as in `artifacts` (see [Data structure](./Data-structure))

---
##### `:GetArtifactInfo(artifactID)`
Returns the available artifact data.
  1. `artifactID` (*number* or *nil*) - the artifactID to look up or the equipped artifactID if omitted

_Returns:_
  1. `artifactID` (*number*) - the artifactID used for the look-up
  2. `data` (*table*) - as in `artifacts[artifactID]` (see [Data structure](./Data-structure))

---
##### `:GetArtifactKnowledge()`
Returns the artifact knowledge level and multiplier. These are shared among all artifacts except for the fishing artifact, where both are always equal to 0 and 1 respectively.

_Returns:_
  1. `knowledgeLevel` (*number*)
  2. `knowledgeMultiplier` (*number*)

---
##### `:GetArtifactPower(artifactID)`
Returns power data for the requested artifact. If artifactID is omitted, the values for the currently equipped artifact are returned.
  1. `artifactID` (*number* or *nil*) - the artifactID to look up or the equipped artifactID if omitted

_Returns:_
  1. `artifactID` (*number*) - the artifactID used for the look-up
  2. `unspentPower` (*number*) - amount of unspent power
  3. `power` (*number*) - amount of gained power for the current rank
  4. `maxPower` (*number*) - max power value of current rank
  5. `powerForNextRank` (*number*) - amount of power needed to purchase the next rank
  6. `numRanksPurchased` (*number*) - amount of already purchased ranks
  7. `numRanksPurchasable` (*number*) - amount of purchasable ranks with the current amount of unspent power

---
##### `:GetArtifactPowerFromItem(item)`
Return the artifact power the item grants when used.
  1. `item` (*string* or *number*) - either the item link or the item ID

_Returns:_
  1. If an item link was passed, the base artifact power from the item times the multiplier for the artifact level at which the item has been acquired (if retrievable from the link). If an item ID was passed, the base artifact power from the item. Returned values might deviate slightly from the actual artifact power gained upon using the item.

---
##### `:GetArtifactRelics(artifactID)`
Returns the relics for the requested artifact. If `artifactID` is omitted, the relics for the currently equipped artifact are returned.
  1. `artifactID` (*number* or *nil*) - the artifactID to look up or the equipped artifactID if omitted

_Returns:_
  1. `artifactID` (*number*) - the artifactID used for the look-up
  2. `data` (*table*) - as in `artifacts[artifactID].relics` (see [Data structure](./Data-structure))

---
##### `:GetArtifactTraitInfo(id, artifactID)`
Returns the trait info for the requested trait or spell id (**only** when the trait is known to the player).
  1. `id` (*number*) - the traitID or spellID to look for
  2. `artifactID` (*number* or *nil*) - the artifactID to look up or the equipped artifactID if omitted

_Returns:_
  1. `data` (*table*) - as in `artifacts[artifactID].traits[1]` (see [Data structure](./Data-structure))

---
##### `:GetArtifactTraits(artifactID)`
Returns the known traits for the requested artifact.
  1. `artifactID` (*number* or *nil*) - the artifactID to look up or the equipped artifactID if omitted

_Returns:_
  1. `artifactID` (*number*) - the artifactID used for the look-up
  1. `data` (*table*) - as in `artifacts[artifactID].traits` (see [Data structure](./Data-structure))

---
##### `:GetNumObtainedArtifacts()`
Returns the amount of found artifacts. Can be compared to `C_ArtifactUI.GetNumObtainedArtifacts()` to verify that data for all obtained artifacts has been collected.

_Returns:_
  1. `numObtained` (*number*)

---
##### `:IterateTraits(artifactID)`
Returns an iterator suitable for _generic for_ loops
  1. `artifactID` (*number* or *nil*) - the artifactID to look up or the equipped artifactID if omitted

_Returns (the list of variables for the generic for loop):_
  1. the position of the trait data in the artifact traits table (*number*)
  2. the trait id (*number*)
  3. the id of the trait spell (*number*)
  4. the trait name (*string*)
  5. the trait icon (*number*)
  6. the amount of currently learned ranks (*number*)
  7. the maximum amount of ranks (*number*)
  8. the amount of bonus ranks (*number*)
  9. whether it is a golden trait (*boolean*)
  10. whether it is the first trait in the default artifact ui (*boolean*)
  11. whether it is the last trait in the default artifact ui (*boolean*)