## Classes

<dl>
<dt><a href="#NGIO">NGIO</a></dt>
<dd><p>NGIO singleton wrapper for NewgroundsIO Library.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#unlockMedalCallback">unlockMedalCallback</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#postScoreCallback">postScoreCallback</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#getScoresCallback">getScoresCallback</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#getSaveSlotDataCallback">getSaveSlotDataCallback</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#setSaveSlotDataCallback">setSaveSlotDataCallback</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#logEventCallback">logEventCallback</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#getDateTimeCallback">getDateTimeCallback</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#getConnectionStatusCallback">getConnectionStatusCallback</a> : <code>function</code></dt>
<dd></dd>
</dl>

<a name="NGIO"></a>

## NGIO
NGIO singleton wrapper for NewgroundsIO Library.

**Kind**: global class  

* [NGIO](#NGIO)
    * [.STATUS_INITIALIZED](#NGIO.STATUS_INITIALIZED) : <code>string</code>
    * [.STATUS_CHECKING_LOCAL_VERSION](#NGIO.STATUS_CHECKING_LOCAL_VERSION) : <code>string</code>
    * [.STATUS_LOCAL_VERSION_CHECKED](#NGIO.STATUS_LOCAL_VERSION_CHECKED) : <code>string</code>
    * [.STATUS_PRELOADING_ITEMS](#NGIO.STATUS_PRELOADING_ITEMS) : <code>string</code>
    * [.STATUS_ITEMS_PRELOADED](#NGIO.STATUS_ITEMS_PRELOADED) : <code>string</code>
    * [.STATUS_READY](#NGIO.STATUS_READY) : <code>string</code>
    * [.STATUS_SESSION_UNINITIALIZED](#NGIO.STATUS_SESSION_UNINITIALIZED) : <code>string</code>
    * [.STATUS_WAITING_FOR_SERVER](#NGIO.STATUS_WAITING_FOR_SERVER) : <code>string</code>
    * [.STATUS_LOGIN_REQUIRED](#NGIO.STATUS_LOGIN_REQUIRED) : <code>string</code>
    * [.STATUS_WAITING_FOR_USER](#NGIO.STATUS_WAITING_FOR_USER) : <code>string</code>
    * [.STATUS_LOGIN_CANCELLED](#NGIO.STATUS_LOGIN_CANCELLED) : <code>string</code>
    * [.STATUS_LOGIN_SUCCESSFUL](#NGIO.STATUS_LOGIN_SUCCESSFUL) : <code>string</code>
    * [.STATUS_LOGIN_FAILED](#NGIO.STATUS_LOGIN_FAILED) : <code>string</code>
    * [.STATUS_USER_LOGGED_OUT](#NGIO.STATUS_USER_LOGGED_OUT) : <code>string</code>
    * [.STATUS_SERVER_UNAVAILABLE](#NGIO.STATUS_SERVER_UNAVAILABLE) : <code>string</code>
    * [.STATUS_EXCEEDED_MAX_ATTEMPTS](#NGIO.STATUS_EXCEEDED_MAX_ATTEMPTS) : <code>string</code>
    * [.isWaitingStatus](#NGIO.isWaitingStatus) : <code>boolean</code>
    * [.PERIOD_TODAY](#NGIO.PERIOD_TODAY) : <code>string</code>
    * [.PERIOD_CURRENT_WEEK](#NGIO.PERIOD_CURRENT_WEEK) : <code>string</code>
    * [.PERIOD_CURRENT_MONTH](#NGIO.PERIOD_CURRENT_MONTH) : <code>string</code>
    * [.PERIOD_CURRENT_YEAR](#NGIO.PERIOD_CURRENT_YEAR) : <code>string</code>
    * [.PERIOD_ALL_TIME](#NGIO.PERIOD_ALL_TIME) : <code>string</code>
    * [.PERIODS](#NGIO.PERIODS) : <code>Array.&lt;string&gt;</code>
    * [.ngioCore](#NGIO.ngioCore) : <code>NewgroundsIO.Core</code>
    * [.medals](#NGIO.medals) : <code>Array.&lt;NewgroundsIO.objects.Medal&gt;</code>
    * [.scoreBoards](#NGIO.scoreBoards) : <code>Array.&lt;NewgroundsIO.objects.ScoreBoard&gt;</code>
    * [.saveSlots](#NGIO.saveSlots) : <code>Array.&lt;NewgroundsIO.objects.SaveSlot&gt;</code>
    * [.lastExecution](#NGIO.lastExecution) : <code>Date</code>
    * [.lastConnectionStatus](#NGIO.lastConnectionStatus) : <code>string</code>
    * [.sessionError](#NGIO.sessionError) : <code>NewgroundsIO.objects.Error</code>
    * [.legalHost](#NGIO.legalHost) : <code>boolean</code>
    * [.isDeprecated](#NGIO.isDeprecated) : <code>boolean</code>
    * [.newestVersion](#NGIO.newestVersion) : <code>boolean</code>
    * [.loginPageOpen](#NGIO.loginPageOpen) : <code>boolean</code>
    * [.gatewayVersion](#NGIO.gatewayVersion) : <code>string</code>
    * [.lastMedalUnlocked](#NGIO.lastMedalUnlocked) : <code>NewgroundsIO.objects.Medal</code>
    * [.lastBoardPosted](#NGIO.lastBoardPosted) : <code>NewgroundsIO.objects.ScoreBoard</code>
    * [.lastScorePosted](#NGIO.lastScorePosted) : <code>NewgroundsIO.objects.Score</code>
    * [.lastGetScoresResult](#NGIO.lastGetScoresResult) : <code>NewgroundsIO.results.ScoreBoard.getScores</code>
    * [.lastSaveSlotLoaded](#NGIO.lastSaveSlotLoaded) : <code>NewgroundsIO.objects.SaveSlot</code>
    * [.lastSaveSlotSaved](#NGIO.lastSaveSlotSaved) : <code>NewgroundsIO.objects.SaveSlot</code>
    * [.lastDateTime](#NGIO.lastDateTime) : <code>string</code>
    * [.lastLoggedEvent](#NGIO.lastLoggedEvent) : <code>string</code>
    * [.lastTimeStamp](#NGIO.lastTimeStamp) : <code>number</code>
    * [.lastPingSuccess](#NGIO.lastPingSuccess) : <code>boolean</code>
    * [.isInitialized](#NGIO.isInitialized) : <code>boolean</code>
    * [.session](#NGIO.session) : <code>NewgroundsIO.objects.Session</code>
    * [.user](#NGIO.user) : <code>NewgroundsIO.objects.User</code>
    * [.hasSession](#NGIO.hasSession) : <code>boolean</code>
    * [.hasUser](#NGIO.hasUser) : <code>boolean</code>
    * [.isReady](#NGIO.isReady) : <code>boolean</code>
    * [.version](#NGIO.version) : <code>string</code>
    * [.debugMode](#NGIO.debugMode) : <code>boolean</code>
    * [.init(appID, aesKey, [options])](#NGIO.init)
    * [.skipLogin()](#NGIO.skipLogin)
    * [.openLoginPage()](#NGIO.openLoginPage)
    * [.cancelLogin()](#NGIO.cancelLogin)
    * [.logOut()](#NGIO.logOut)
    * [.loadAuthorUrl()](#NGIO.loadAuthorUrl)
    * [.loadOfficialUrl()](#NGIO.loadOfficialUrl)
    * [.loadMoreGames()](#NGIO.loadMoreGames)
    * [.loadNewgrounds()](#NGIO.loadNewgrounds)
    * [.loadReferral(referralName)](#NGIO.loadReferral)
    * [.getMedal(medalID)](#NGIO.getMedal)
    * [.unlockMedal(medalID, [callback], [thisArg])](#NGIO.unlockMedal)
    * [.getScoreBoard(scoreBoardID)](#NGIO.getScoreBoard)
    * [.postScore(boardID, value, [tag], [callback], [thisArg])](#NGIO.postScore)
    * [.getScores(boardID, [options], [callback], [thisArg])](#NGIO.getScores)
    * [.getSaveSlot(saveSlotID)](#NGIO.getSaveSlot)
    * [.getTotalSaveSlots()](#NGIO.getTotalSaveSlots)
    * [.getSaveSlotData(slotID, [callback], [thisArg])](#NGIO.getSaveSlotData)
    * [.setSaveSlotData(slotID, data, [callback], [thisArg])](#NGIO.setSaveSlotData)
    * [.logEvent(eventName, [callback], [thisArg])](#NGIO.logEvent)
    * [.getDateTime([callback], [thisArg])](#NGIO.getDateTime)
    * [.keepSessionAlive()](#NGIO.keepSessionAlive)
    * [.getConnectionStatus([callback], [thisArg])](#NGIO.getConnectionStatus)

<a name="NGIO.STATUS_INITIALIZED"></a>

### NGIO.STATUS\_INITIALIZED : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_CHECKING_LOCAL_VERSION"></a>

### NGIO.STATUS\_CHECKING\_LOCAL\_VERSION : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_LOCAL_VERSION_CHECKED"></a>

### NGIO.STATUS\_LOCAL\_VERSION\_CHECKED : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_PRELOADING_ITEMS"></a>

### NGIO.STATUS\_PRELOADING\_ITEMS : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_ITEMS_PRELOADED"></a>

### NGIO.STATUS\_ITEMS\_PRELOADED : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_READY"></a>

### NGIO.STATUS\_READY : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_SESSION_UNINITIALIZED"></a>

### NGIO.STATUS\_SESSION\_UNINITIALIZED : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_WAITING_FOR_SERVER"></a>

### NGIO.STATUS\_WAITING\_FOR\_SERVER : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_LOGIN_REQUIRED"></a>

### NGIO.STATUS\_LOGIN\_REQUIRED : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_WAITING_FOR_USER"></a>

### NGIO.STATUS\_WAITING\_FOR\_USER : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_LOGIN_CANCELLED"></a>

### NGIO.STATUS\_LOGIN\_CANCELLED : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_LOGIN_SUCCESSFUL"></a>

### NGIO.STATUS\_LOGIN\_SUCCESSFUL : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_LOGIN_FAILED"></a>

### NGIO.STATUS\_LOGIN\_FAILED : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_USER_LOGGED_OUT"></a>

### NGIO.STATUS\_USER\_LOGGED\_OUT : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_SERVER_UNAVAILABLE"></a>

### NGIO.STATUS\_SERVER\_UNAVAILABLE : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.STATUS_EXCEEDED_MAX_ATTEMPTS"></a>

### NGIO.STATUS\_EXCEEDED\_MAX\_ATTEMPTS : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.isWaitingStatus"></a>

### NGIO.isWaitingStatus : <code>boolean</code>
Will be true if the current connection status is one requiring a 'please wait' message

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.PERIOD_TODAY"></a>

### NGIO.PERIOD\_TODAY : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.PERIOD_CURRENT_WEEK"></a>

### NGIO.PERIOD\_CURRENT\_WEEK : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.PERIOD_CURRENT_MONTH"></a>

### NGIO.PERIOD\_CURRENT\_MONTH : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.PERIOD_CURRENT_YEAR"></a>

### NGIO.PERIOD\_CURRENT\_YEAR : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.PERIOD_ALL_TIME"></a>

### NGIO.PERIOD\_ALL\_TIME : <code>string</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.PERIODS"></a>

### NGIO.PERIODS : <code>Array.&lt;string&gt;</code>
**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.ngioCore"></a>

### NGIO.ngioCore : <code>NewgroundsIO.Core</code>
A reference to the NewgroundsIO.Core instance created in Init().

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.medals"></a>

### NGIO.medals : <code>Array.&lt;NewgroundsIO.objects.Medal&gt;</code>
An array of preloaded medals

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.scoreBoards"></a>

### NGIO.scoreBoards : <code>Array.&lt;NewgroundsIO.objects.ScoreBoard&gt;</code>
An array of preloaded scoreBoards

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.saveSlots"></a>

### NGIO.saveSlots : <code>Array.&lt;NewgroundsIO.objects.SaveSlot&gt;</code>
An array of preloaded saveSlots

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.lastExecution"></a>

### NGIO.lastExecution : <code>Date</code>
The last time a component or queue was executed

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.lastConnectionStatus"></a>

### NGIO.lastConnectionStatus : <code>string</code>
Contains the last connection status. Value will be one of the STATUS_XXXXX constants.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.sessionError"></a>

### NGIO.sessionError : <code>NewgroundsIO.objects.Error</code>
Will be null unless there was an error in our session.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.legalHost"></a>

### NGIO.legalHost : <code>boolean</code>
Will be set to false if the local copy of the game is being hosted illegally.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.isDeprecated"></a>

### NGIO.isDeprecated : <code>boolean</code>
Will be set to true if this is an out-of-date copy of the game.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.newestVersion"></a>

### NGIO.newestVersion : <code>boolean</code>
This is the version number(string) of the newest available copy of the game.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.loginPageOpen"></a>

### NGIO.loginPageOpen : <code>boolean</code>
Will be true if the user opened the login page via OpenLoginPage().

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.gatewayVersion"></a>

### NGIO.gatewayVersion : <code>string</code>
The current version of the Newgrounds.io gateway.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.lastMedalUnlocked"></a>

### NGIO.lastMedalUnlocked : <code>NewgroundsIO.objects.Medal</code>
Stores the last medal that was unlocked.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.lastBoardPosted"></a>

### NGIO.lastBoardPosted : <code>NewgroundsIO.objects.ScoreBoard</code>
Stores the last scoreboard that was posted to.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.lastScorePosted"></a>

### NGIO.lastScorePosted : <code>NewgroundsIO.objects.Score</code>
Stores the last score that was posted to.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.lastGetScoresResult"></a>

### NGIO.lastGetScoresResult : <code>NewgroundsIO.results.ScoreBoard.getScores</code>
Stores the last scores that were loaded.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.lastSaveSlotLoaded"></a>

### NGIO.lastSaveSlotLoaded : <code>NewgroundsIO.objects.SaveSlot</code>
Stores the last saveSlot that had data loaded.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.lastSaveSlotSaved"></a>

### NGIO.lastSaveSlotSaved : <code>NewgroundsIO.objects.SaveSlot</code>
Stores the last saveSlot that had data saved.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.lastDateTime"></a>

### NGIO.lastDateTime : <code>string</code>
Stores the last DateTime that was loaded from the API.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.lastLoggedEvent"></a>

### NGIO.lastLoggedEvent : <code>string</code>
Stores the last event that was logged.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.lastTimeStamp"></a>

### NGIO.lastTimeStamp : <code>number</code>
Stores the last unix timestamp that was loaded API.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.lastPingSuccess"></a>

### NGIO.lastPingSuccess : <code>boolean</code>
Stores wether the last server ping succeeded.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.isInitialized"></a>

### NGIO.isInitialized : <code>boolean</code>
Will be true if we've called Init().

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.session"></a>

### NGIO.session : <code>NewgroundsIO.objects.Session</code>
Contains all information about the current user session.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.user"></a>

### NGIO.user : <code>NewgroundsIO.objects.User</code>
Contains user information if the user is logged in. Otherwise null.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.hasSession"></a>

### NGIO.hasSession : <code>boolean</code>
Returns true if we currently have a valid session ID.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.hasUser"></a>

### NGIO.hasUser : <code>boolean</code>
Returns true if we currently have a valid session ID.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.isReady"></a>

### NGIO.isReady : <code>boolean</code>
Will be true if we've finished logging in and preloading data.

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.version"></a>

### NGIO.version : <code>string</code>
The version number passed in Init()'s options

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.debugMode"></a>

### NGIO.debugMode : <code>boolean</code>
Will be tue if using debugMode via Init()

**Kind**: static property of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.init"></a>

### NGIO.init(appID, aesKey, [options])
Initializes the NGIO wrapper. You must call this BEFORE using any other methods!

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Description |
| --- | --- | --- |
| appID | <code>string</code> | The App ID from your Newgrounds Project's "API Tools" page. |
| aesKey | <code>string</code> | The AES-128 encryption key from your Newgrounds Project's "API Tools" page. |
| [options] | <code>object</code> | An object of options to set up the API wrapper. |
| [options.version] | <code>string</code> | A string in "X.X.X" format indicating the current version of this game. |
| [options.checkHostLicense] | <code>boolean</code> | Set to true to check if the site hosting your game has been blocked. |
| [options.preloadMedals] | <code>boolean</code> | Set to true to preload medals (will show if the player has any unlocked, and get their current medal score). |
| [options.preloadeScoreBoards] | <code>boolean</code> | Set to true to preload Score Board information. |
| [options.preloadeSaveSlots] | <code>boolean</code> | Set to true to preload Save Slot information. |
| [options.autoLogNewView] | <code>boolean</code> | Set to true to automatcally log a new view to your stats. |
| [options.debugMode] | <code>boolean</code> | Set to true to run in debug mode. |

<a name="NGIO.skipLogin"></a>

### NGIO.skipLogin()
Call this if you want to skip logging the user in.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.openLoginPage"></a>

### NGIO.openLoginPage()
Opens the Newgrounds login page in a new browser tab.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.cancelLogin"></a>

### NGIO.cancelLogin()
If the user opened the NG login page, you can call this to cancel the login attempt.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.logOut"></a>

### NGIO.logOut()
Logs the current use out of the game (locally and on the server) and resets the connection status.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.loadAuthorUrl"></a>

### NGIO.loadAuthorUrl()
Loads "Your Website URL", as defined on your App Settings page, in a new browser tab.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.loadOfficialUrl"></a>

### NGIO.loadOfficialUrl()
Loads our "Official Version URL", as defined on your App Settings page, in a new browser tab.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.loadMoreGames"></a>

### NGIO.loadMoreGames()
Loads the Games page on Newgrounds in a new browser tab.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.loadNewgrounds"></a>

### NGIO.loadNewgrounds()
Loads the Newgrounds frontpage in a new browser tab.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.loadReferral"></a>

### NGIO.loadReferral(referralName)
Loads the Newgrounds frontpage in a new browser tab.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Description |
| --- | --- | --- |
| referralName | <code>string</code> | The name of your custom referral. |

<a name="NGIO.getMedal"></a>

### NGIO.getMedal(medalID)
Gets a preloaded Medal object.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Description |
| --- | --- | --- |
| medalID | <code>number</code> | The ID of the medal |

<a name="NGIO.unlockMedal"></a>

### NGIO.unlockMedal(medalID, [callback], [thisArg])
Attempts to unlock a medal and returns the medal to an optional callback function when complete.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Description |
| --- | --- | --- |
| medalID | <code>number</code> | The id of the medal you are unlocking. |
| [callback] | [<code>unlockMedalCallback</code>](#unlockMedalCallback) | A function to run when the medal has unlocked. |
| [thisArg] | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="NGIO.getScoreBoard"></a>

### NGIO.getScoreBoard(scoreBoardID)
Gets a preloaded ScoreBoard object.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Description |
| --- | --- | --- |
| scoreBoardID | <code>number</code> | The ID of the score board |

<a name="NGIO.postScore"></a>

### NGIO.postScore(boardID, value, [tag], [callback], [thisArg])
Posts a score and returns the score and scoreboard to an optional callback function when complete.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Description |
| --- | --- | --- |
| boardID | <code>number</code> | The id of the scoreboard you are posting to. |
| value | <code>number</code> | The integer value of your score. |
| [tag] | <code>string</code> | An optional tag to attach to the score (use null for no tag). |
| [callback] | [<code>postScoreCallback</code>](#postScoreCallback) | A function to run when the score has posted. |
| [thisArg] | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="NGIO.getScores"></a>

### NGIO.getScores(boardID, [options], [callback], [thisArg])
Gets the best scores for a board and returns the board, score list, period, tag and social bool to an optional callback.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| boardID | <code>number</code> |  | The id of the scoreboard you loading from. |
| [options] | <code>object</code> |  | Any optional lookup options you want to use. |
| [options.period] | <code>string</code> | <code>&quot;NGIO.PERIOD_TODAY&quot;</code> | The time period to get scores from. Will match one of the PERIOD_XXXX constants. |
| [options.tag] | <code>string</code> | <code>&quot;\&quot;\&quot;&quot;</code> | An optional tag to filter results by (use null for no tag). |
| [options.social] | <code>boolean</code> | <code>false</code> | Set to true to only get scores from the user's friends. |
| [options.skip] | <code>Number</code> | <code>0</code> | The number of scores to skip. |
| [options.limit] | <code>Number</code> | <code>10</code> | The total number of scores to load. |
| [options.app_id] | <code>Number</code> |  | The App ID of another game to load scores from. |
| [callback] | [<code>getScoresCallback</code>](#getScoresCallback) |  | A function to run when the scores have been loaded. |
| [thisArg] | <code>object</code> |  | An optional object to use as 'this' in your callback function. |

<a name="NGIO.getSaveSlot"></a>

### NGIO.getSaveSlot(saveSlotID)
Gets a preloaded SaveSlot object. (Use getSaveSlotData to get actual save file)

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Description |
| --- | --- | --- |
| saveSlotID | <code>number</code> | The desired slot number |

<a name="NGIO.getTotalSaveSlots"></a>

### NGIO.getTotalSaveSlots()
Gets the number of non-empty save slots.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.getSaveSlotData"></a>

### NGIO.getSaveSlotData(slotID, [callback], [thisArg])
Loads the actual save file from a save slot, and passes the string result to a callback function.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Description |
| --- | --- | --- |
| slotID | <code>number</code> | The slot number to load from |
| [callback] | [<code>getSaveSlotDataCallback</code>](#getSaveSlotDataCallback) | A function to run when the file has been loaded |
| [thisArg] | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="NGIO.setSaveSlotData"></a>

### NGIO.setSaveSlotData(slotID, data, [callback], [thisArg])
Loads the actual save file from a save slot and returns the save slot to an optional callback function when complete.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Description |
| --- | --- | --- |
| slotID | <code>number</code> | The slot number to save to. |
| data | <code>string</code> | The (serialized) data you want to save. |
| [callback] | [<code>setSaveSlotDataCallback</code>](#setSaveSlotDataCallback) | An optional function to run when the file finished saving. |
| [thisArg] | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="NGIO.logEvent"></a>

### NGIO.logEvent(eventName, [callback], [thisArg])
Logs a custom event and returns the eventName to an optional callback function when complete.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Description |
| --- | --- | --- |
| eventName | <code>string</code> | The name of the event to log. |
| [callback] | [<code>logEventCallback</code>](#logEventCallback) | A function to run when the event has logged. |
| [thisArg] | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="NGIO.getDateTime"></a>

### NGIO.getDateTime([callback], [thisArg])
Loads the current DateTime from the server and returns it to an optional callback function.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Description |
| --- | --- | --- |
| [callback] | [<code>getDateTimeCallback</code>](#getDateTimeCallback) | A function to run when the datetime has loaded. |
| [thisArg] | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="NGIO.keepSessionAlive"></a>

### NGIO.keepSessionAlive()
Keeps your ssessions from expiring. Is called automatically.
This will only hit the server once every 30 seconds, no matter how often you call it.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  
<a name="NGIO.getConnectionStatus"></a>

### NGIO.getConnectionStatus([callback], [thisArg])
Intended to be called from your game loop, this does an entire process of things based on your Init() options:
 * Checks if the hosting site has a legal copy of this game
 * Checks for a newer version of the game
 * Makes sure you have a user session
 * Checks if the current user is logged in
 * Preloads Medals, Saveslots, etc
 * Logs a new view to your stats

Whenever a new operation begins or ends, the current state will be passed to your callback function.

**Kind**: static method of [<code>NGIO</code>](#NGIO)  

| Param | Type | Description |
| --- | --- | --- |
| [callback] | [<code>getConnectionStatusCallback</code>](#getConnectionStatusCallback) | A function to be called when there's a change of status. Will match one of the STATUS_XXXX constants. |
| [thisArg] | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="unlockMedalCallback"></a>

## unlockMedalCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| medal | <code>NewgroundsIO.objects.Medal</code> | 

<a name="postScoreCallback"></a>

## postScoreCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| scoreBoard | <code>NewgroundsIO.objects.ScoreBoard</code> | 
| score | <code>NewgroundsIO.objects.Score</code> | 

<a name="getScoresCallback"></a>

## getScoresCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| scoreBoard | <code>NewgroundsIO.objects.ScoreBoard</code> | 
| score | <code>NewgroundsIO.objects.Score</code> | 
| options | <code>object</code> | 
| options.period | <code>string</code> | 
| options.tag | <code>string</code> | 
| options.social | <code>boolean</code> | 
| options.skip | <code>Number</code> | 
| options.limit | <code>Number</code> | 

<a name="getSaveSlotDataCallback"></a>

## getSaveSlotDataCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| data | <code>string</code> | 

<a name="setSaveSlotDataCallback"></a>

## setSaveSlotDataCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| saveSlot | <code>NewgroundsIO.objects.SaveSlot</code> | 

<a name="logEventCallback"></a>

## logEventCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| eventName | <code>string</code> | 

<a name="getDateTimeCallback"></a>

## getDateTimeCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| dateime | <code>string</code> | 
| timestamp | <code>number</code> | 

<a name="getConnectionStatusCallback"></a>

## getConnectionStatusCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| connectionStatus | <code>string</code> | 

