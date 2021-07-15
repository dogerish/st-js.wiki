# Note on Hierarchy
This hierarchy represents class inheritance and similarity, but doesn't accurately reflect the file or export structure of the module. In order to retain clarity, code snippets at the end of a line or after a "Found in:" indicate where the thing or things are located in the export or file structure. For example, classes are found directly under the exports and are found in the `class/` folder: `exports.<class>`, `class/`.
```js
const exports = require("sauertracker");
```

## Classes
Found in: `exports.<class>`, `class/`
* [STAsync](STAsync)
	* [STClan](STClan)
	* [STGame](STGame)
	* [STPlayer](STPlayer)
	* [STServer](STServer)

## Structures
Found in: `exports.<struct>`, `struct/`
* [STClanMember](STClanMember)
* [STCountry](STCountry)
* [STGamePlayer](STGamePlayer)
* [STLiveGame](STLiveGame)
* [STMatch](STMatch)
* [STPlayerStats](STPlayerStats)
* [STProperty](STProperty)
* [STResults](STResults)
* [STServerInfo](STServerInfo)
* [STStats](STStats)
* [STTeam](STTeam)
* [STWinStats](STWinStats)

## Utilities
Found in: `exports.utils.<util>`, `utils/`
* [General Utilities](General) `exports.utils.general`
* [Requests](Requests) `exports.utils.requests`
### Errors
Found in: `exports.utils.errors.<error>`, `utils/errors.js`
* [SelfAwareError](SelfAwareError)
	* [NoOverrideError](NoOverrideError)
	* [NonJSONReturnError](NonJSONReturnError)
	* [HTTPError](HTTPError)
	* [NotFoundError](NotFoundError)
		* [ClanNotFoundError](ClanNotFoundError)
		* [GameNotFoundError](GameNotFoundError)
		* [PlayerNotFoundError](PlayerNotFoundError)
		* [ServerNotFoundError](ServerNotFoundError)
