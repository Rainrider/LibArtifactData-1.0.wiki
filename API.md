- `:ForceUpdate()` - forces a complete scan of all obtained artifacts.  
- `:GetAcquiredArtifactPower(artifactID)` - return the total amount of artifact power acquired for the given artifact itemID, or for all artifacts if artifactID is omitted.  
  1. `amountPowerAcquired` (number)  
- `:GetActiveArtifactID()` - return the itemID or the currently active artifact. The active artifact is always the equipped one but not vise versa.  
  1. `artifactID` (number|nil)  
- `:GetAllArtifactsInfo()` - returns a complete copy of table from above.  
  1. `artifacts` (table)  
- `:GetArtifactInfo(artifactID)` - returns the data available for the requested artifact. If artifactID is omitted, the data for the currently equipped artifact is returned.  
  1. `artifactID` (number|nil)  
  2. `artifacts[artifactID]` (table)  
- `:GetArtifactKnowledge()` - return the artifact knowledge level and multiplier. Those are shared among all artifacts.  
  1. `knowledgeLevel` (number)  
  2. `knowledgeMultiplier` (number)  
- `:GetArtifactPower(artifactID)` - returns power data for the requested artifact. If artifactID is omitted, the values for the currently equipped artifact are returned.  
  1. `artifactID` (number)  
  2. `unspentPower` (number)  
  3. `power` (number)  
  4. `maxPower` (number)  
  5. `powerForNextRank` (number)  
  6. `numRanksPurchased` (number)  
  7. `numRanksPurchasable` (number)  
- `:GetArtifactRelics(artifactID)` - returns the relics for the requested artifact. If artifactID is omitted, the relics for the currently equipped artifact are returned.  
  1. `artifactID` (number|nil)  
  2. `data` (table)  
- `:GetArtifactTraits(artifactID)` - returns the known traits for the requested artifact. If artifactID is omitted, the traits for the currently equipped artifact are returned.  
  1. `artifactID` (number|nil)  
  2. `artifacts[artifactID].traits` (table)  
- `:GetNumObtainedArtifacts()` - returns the amount of found artifacts. Can be compared to `C_ArtifactUI.GetNumObtainedArtifacts()` to verify that data for all obtained artifacts is collected.  
  1. `numObtained` (number)  
