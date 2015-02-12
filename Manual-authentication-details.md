> <small>This was in the README before writing the automation function `CreateTwitterAuthFile()`</small>

```r
library('twitteR')
API.key <- 'xxxxxxxxxxxxxxxxxxxxxxxxx'
API.secret <- 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
```

Current bugs in the Twitter R client mean [an access token is also required](https://github.com/geoffjentry/twitteR/issues/65#issuecomment-60691258)), "*supplying `access_token` and `access_secret` when calling `setup_twitter_oauth`*" - hence generating a token earlier.

```r
access.token <- 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
access.token.secret <- 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
setup_twitter_oauth(API.key, API.secret, access.token, access.token.secret)
```

> <small>**NB** if you enter secure details like this, use RStudio, and keep work under version control, add the `.Rhistory` file to your `.gitignore` else they'll be published for the world to see!</small>

To keep this persistent security clearance on file as for gmail, move your gmail file to `gmail_authfile.json` and make a new file `twitter_authfile.json` in R:

```r
json.string <- paste0('{"info":{"consumer_key":"',API.key,'","consumer_secret":"',API.secret,'","access_token":"',access.token,'","access_secret":"',access.token.secret,'"}}')
twitter.authfile <- file('twitter_authfile.json')
write(json.string, file = twitter.authfile)
close(twitter.authfile)

# Retrieving from the file in the format `setup_twitter_oauth()` requires:
twitter.authinfo <- fromJSON('twitter_authfile.json')$info
do.call(setup_twitter_oauth, as.list(twitter.authinfo))
```