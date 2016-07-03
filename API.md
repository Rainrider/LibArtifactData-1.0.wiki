| `:ForceUpdate` |
| --- | --- |
| Forces a complete scan of all obtained artifacts. |


| `:GetAcquiredArtifactPower(artifactID)` |
| --- | --- |
|Returns the total amount of artifact power acquired for the requested `artifactID`, or for all artifacts if `artifactID` is omitted. |
| 1. `amountPowerAcquired` (*number*) |

| `:GetActiveArtifactID()` |
| --- | --- |
| Returns the itemID or the currently active artifact. The active artifact is always the equipped one but not vice versa. |
| 1. `artifactID` (*number* or *nil*) |

| `:GetAllArtifactsInfo()` | |
| --- | --- |
|Returns the data for all artifacts. |
| 1. `data` (*table*) | as in `artifacts` (see [Data structure](./Data-structure)) |

| `:GetArtifactInfo(artifactID)` | |
| --- | --- |
| Returns the data available for the requested artifact. If `artifactID` is omitted, the data for the currently equipped artifact is returned. |
| 1. `artifactID` (*number* or *nil*) | the passed `artifactID` or the itemID of the equipped artifact |
| 2. `data` (*table*) | as in `artifacts[artifactID]` (see [Data structure](./Data-structure)) |

| `:GetArtifactKnowledge()` | |
| --- | --- |
| Returns the artifact knowledge level and multiplier. Those are shared among all artifacts. |
| 1. `knowledgeLevel` (*number*) | &nbsp; |
| 2. `knowledgeMultiplier` (*number*) | use `(knowledgeMultiplier) - 1 * 100` for a percent value |

| `:GetArtifactPower(artifactID)` | |
| --- | --- |
| Returns power data for the requested artifact. If artifactID is omitted, the values for the currently equipped artifact are returned. |
|  1. `artifactID` (*number* or *nil*) | the passed `artifactID` or the itemID of the equipped artifact |
|  2. `unspentPower` (*number*) | amount of unspent power |
|  3. `power` (*number*) | amount of gained power for the current rank |
|  4. `maxPower` (*number*) | max power value of current rank |
|  5. `powerForNextRank` (*number*) | amount of power needed to purchase the next rank |
|  6. `numRanksPurchased` (*number*) | amount of already purchased ranks |
|  7. `numRanksPurchasable` (*number*) | amount of purchasable ranks with the current amount of unspent power |

| `:GetArtifactRelics(artifactID)` | |
| --- | --- |
| Returns the relics for the requested artifact. If `artifactID` is omitted, the relics for the currently equipped artifact are returned. |
| 1. `artifactID` (*number* or *nil*) | the passed `artifactID` or the itemID of the equipped artifact |
| 2. `data` (*table*) | as in `artifacts[artifactID].relics` (see [Data structure](./Data-structure)) |

| `:GetArtifactTraits(artifactID)` | |
| --- | --- |
| Returns the known traits for the requested artifact. If `artifactID` is omitted, the traits for the currently equipped artifact are returned. |
| 1. `artifactID` (*number* or *nil*) | the passed `artifactID` or the itemID of the equipped artifact |
| 2. `data` (*table*) | as in `artifacts[artifactID].traits` (see [Data structure](./Data-structure)) |

| `:GetNumObtainedArtifacts()` |
| --- | --- |
| Returns the amount of found artifacts. Can be compared to `C_ArtifactUI.GetNumObtainedArtifacts()` to verify that data for all obtained artifacts has been collected. |
| 1. `numObtained` (*number*) | &nbsp; |
