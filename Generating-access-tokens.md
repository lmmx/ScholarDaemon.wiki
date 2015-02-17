To generate tokens for accounts that aren't the app owner (i.e. the original account scholaRdaemon is associated with),

* ensure `httpuv` is installed, and [the callback URL](https://github.com/hadley/httr/issues/156#issuecomment-68863493) for the app is http://127.0.0.1:1410
* run `setup_twitter_oauth({KEY}, {SECRET})` with these (consumer) credentials as listed on the app page, and proceed via browser-based login.

The call to `setup_twitter_oauth` is agnostic as to the number of variables, using `do.call` to supply however many are in the `twitter_authfile.json`.

Once browser-authenticated, there will now be a `.httr-oauth` file containing an access token key/secret pair. These can be accessed below

```r
ReadRDS('.httr-oauth')$<hash>$credentials
```

and moved into `twitter_authfile.json`. These tokens [do not expire](https://dev.twitter.com/oauth/overview/faq).

```r
h.o.file <- readRDS('.httr-oauth')
h.o.tok.creds <- c(h.o.file[[1]]$credentials$oauth_token,h.o.file[[1]]$credentials$oauth_token_secret)
```

Then run `do.call(setup_twitter_oauth, h.o.tok.creds)` to receive an access token and store the token credentials in twitter_authfile.json such that you don't need to fetch a new one next time...

`Note to self: come back to clarify this!`