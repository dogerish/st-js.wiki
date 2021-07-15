# Note on Hierarchy
This hierarchy represents class inheritance and similarity, but doesn't accurately reflect the file or export structure of the module. In order to retain clarity, code snippets at the end of a line or after a "Found in:" indicate where the thing or things are located in the export or file structure. For example, classes are found directly under the exports and are found in the `class/` folder: `exports.<class>`, `class/`.
```js
const exports = require("sauertracker");
```

## Classes
Found in: `exports.<class>`, `class/`
* [STAsync](class/async.md)
	* [STClan](class/clan.md)
	* [STGame](class/game.md)
	* [STPlayer](class/player.md)
	* [STServer](class/server.md)

## Structures
Found in: `exports.<struct>`, `struct/`
* [STClanMember](struct/clanmember.md)
* [STCountry](struct/country.md)
* [STGamePlayer](struct/gameplayer.md)
* [STLiveGame](struct/livegame.md)
* [STMatch](struct/match.md)
* [STPlayerStats](struct/playerstats.md)
* [STProperty](struct/property.md)
* [STResults](struct/results.md)
* [STServerInfo](struct/serverinfo.md)
* [STStats](struct/stats.md)
* [STTeam](struct/team.md)
* [STWinStats](struct/winstats.md)

## Utilities
Found in: `exports.utils.<util>`, `utils/`
* [General Utilities](utils/general.md) `exports.utils.general`
* [Requests](utils/requests.md) `exports.utils.requests`
### Errors
Found in: `exports.utils.errors.<error>`, `utils/errors.js`
* [SelfAwareError](utils/errors/selfawareerror.md)
	* [NoOverrideError](utils/errors/nooverrideerror.md)
	* [NonJSONReturnError](utils/errors/nonjsonreturnerror.md)
	* [HTTPError](utils/errors/httperror.md)
	* [NotFoundError](utils/errors/notfounderror.md)
		* [ClanNotFoundError](utils/errors/clannotfounderror.md)
		* [GameNotFoundError](utils/errors/gamenotfounderror.md)
		* [PlayerNotFoundError](utils/errors/playernotfounderror.md)
		* [ServerNotFoundError](utils/errors/servernotfounderror.md)
