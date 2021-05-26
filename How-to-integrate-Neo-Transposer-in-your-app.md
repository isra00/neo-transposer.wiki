Your app will integrate Neo-Transposer by requesting automatic transpositions for given songs. The app must keep state of the user token for which it is requesting transpositions. The transpositions are requested trough a REST API with JSON responses.

If the app does not yet have a token, it means that the user needs to log-in. Log-in occurs in an embedded browser where the NT log-in page is loaded, and then the user identification is passed back to the app. When the log-in process is finished, the NT web page will call a custom JS function that the app must intercept in order to get the user token.

## User log-in

The identification of users is done in a two-tier fashion. First, the app opens an embedded browser with the Neo-Transposer log-in page:

	http://neo-transposer.com/{language}/login?external={external}&callbackSetUserToken={callback}

* `language`: right now only `en`, `es` and `sw` are supported.
* `external`: a string identifying the app, e.g. 'MyApp'
* `callback`: a JavaScript function injected by the app into the embedded browser. The NT web page will invoke this function when the log-in process is done. The function MUST accept one parameter. The NT web page will invoke the function passing the user token as the parameter. This way, the app will get to know the user token and be able to include it in the REST API requests.


## Getting transpositions

An HTTP request must be done to this URL:

	http://neo-transposer.com/transpose/{idSong}?userToken={userToken}

The request MUST include an `Accept: application/json` header. Otherwise, the normal website and not the REST API will be responded.

To get the song IDs for each language you can check the [Neo-Transposer database](https://github.com/isra00/neo-transposer/blob/master/song_data.sql).

Sample response:

	{
		"idSong": "200",
		"originalChords": ["Em", "Am", "B7", "Am6"],
		"transpositions": [
			{
				"capo": "5",
				"score": "22",
				"chords": [Am", "Dm", "E7", "Dm6"]
			},
			{
				"capo":	"3",
				"score": "29",
				"chords": ["Bm", "Em", "F#7", "Em6"]
			}
		]
	}

The response includes two equivalent transpositions ordered ascending by score (easier chords have lower score), so your app should show the first one by default. [People-compatible transpositions](http://neo-transposer.com/en/people-compatible-transpositions) are not yet supported by the API.