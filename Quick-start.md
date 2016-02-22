# How to get `twic`

`twic` is distributed both as source code and in binary form.

To install it from source code please read instructions here: [https://github.com/EugeneN/twic/wiki/Build-(slow-start)](https://github.com/EugeneN/twic/wiki/Build-(slow-start))

Binary distribution is a single executable binary file and can be downloaded from here: 

- [https://github.com/EugeneN/twic/blob/master/distrib/x86_64-osx/twic](https://github.com/EugeneN/twic/blob/master/distrib/x86_64-osx/twic) for Mac x64. 

- [https://github.com/EugeneN/twic/blob/master/distrib/x86_64-linux/twic](https://github.com/EugeneN/twic/blob/master/distrib/x86_64-linux/twic) for Linux x64. 


**To use `twic` one has to download and run this binary**. It will open it's user interface in a default browser. Other options, like running with Fluidapp or Electron, may be available in the future.


> `twic` does not use a client-server architecture. Every instance is omnipotent with all others. However, to synchronise state between these instances, it uses some cloud synchronisation mechanism. Currently it's an immutable append-only nosql database, later maybe IPFS. It's worth nothing that it uses HTTP/HTML-based UI with a client-server push based model.

Being distributed and operated as a single binary, `twic` however **needs another file - `twic.cfg`**, in *a current directory*. This is a user config where Twitter API credentials and cloud sync db setting have to be provided. It will refuse to run unless this file will be available and will contain correct data.


# How to configure and run twic

1. Go to https://apps.twitter.com/ and create a new app, consumer key and access token. Access level may be read only, or read and write if you would like to make retweets etc. Put obtained `oauthConsumerKey`, `oauthConsumerSecret`, `accessToken`, `accessTokenSecret` into the `twic.cfg`. See example below.

2. Go to https://www.firebase.com/signup/ and create a free account, then create an app or use the one provided by default. **Add `/.json`** to the application url to indicate you want to use JSON format. Put the resulting url into the `twic.cfg` like shown below.

  Example `twic.cfg` file:

  ```
  oauthConsumerKey    = "C2d...Ymf"
  oauthConsumerSecret = "uYy...HZa"

  accessToken         = "897..-...0lF"
  accessTokenSecret   = "xe8...wuY"

  cloudDbUrl          = "https://s...4.firebaseio.com/.json"

  ```


3. Run `twic`:

  ```
  $ twic serve
  ```

  This will open `twic`'s UI in a default browser. From this moment just use the UI (*hint: try to right-click on everything*).


