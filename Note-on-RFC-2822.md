```r
eg.msg.id <- msg.list[[1]][['id']]
eg.msg.resp.raw <- message(eg.msg.id, format = "raw")
eg.msg.resp.raw.data <- eg.msg.resp.raw$raw

eg.msg.resp.full <- message(eg.msg.id, format = "full")
eg.msg.resp.full.data <- eg.msg.resp.full$payload$body$data
```

> <sup>Above: examples of retrieving raw and full data formats for a message with known Gmail Message ID

In *raw* format, message content has a maximum line length of 78 ([*RFC 2822 §2.1.1*](https://tools.ietf.org/html/rfc2822#section-2.1.1)) and needs to be stripped of `=\r\n` line breaks that crop up at around this frequency and the message content plucked out:

> <small>NB the following throws away all of the message content ahead of the HTML (which is provided by the API in other discrete attributes)</small>

```r
raw.msg.html <- Base64URL_Decode_To_Char(eg.msg.resp.raw.data)
raw.msg.oneline <- gsub('\r\n','',gsub('=\r\n','',raw.msg.html))
questionably.encoded.msg.html <- strsplit(raw.msg.oneline, "Content-Transfer-Encoding: quoted-printable")[[1]][2]
```

R currently lacks a URL-safe base64 library, so this all begins to get complicated quite quickly - at the end of the above, after *string manipulation* you're left with output littered in `3D`s from the `%3D` encoding of `=`... long story short I chose 'full' format instead.

This side of the package seems unfinished - the `gmailr` URL-safe base64 decoding function seems to be internal, `messages()` and `message()` methods are undocumented, but the full, URL-safe base64-, UTF-8-encoded message HTML can be read by setting a couple of functions up outside the scope of `message()`, peppered with a handful of `\r\n` line breaks to be stripped away:

```r
library('base64enc')
Base64URL_Decode_To_Char = function(x) { rawToChar(Base64URL_Decode(x)) }
Base64URL_Decode = function(x) { base64decode(gsub("_", "/", gsub("-", "+", x))) }

eg.msg.html <- gsub('\r\n','',Base64URL_Decode_To_Char(eg.msg.resp.full.data))
```