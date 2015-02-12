

> In *raw* format, message content has a maximum line length of 78 ([*RFC 2822 §2.1.1*](https://tools.ietf.org/html/rfc2822#section-2.1.1)) and needs to be stripped of `=\r\n` line breaks that crop up at around this frequency and the message content plucked out:
>
> ```r
# NB this throws away all of the message content ahead of the HTML
# (which is provided by the API in other discrete attributes)
raw.msg.html <- Base64URL_Decode_To_Char(eg.msg.resp.raw.data)
raw.msg.oneline <- gsub('\r\n','',gsub('=\r\n','',raw.msg.html))
questionably.encoded.msg.html <- strsplit(raw.msg.oneline, "Content-Transfer-Encoding: quoted-printable")[[1]][2]
```
>
> R currently lacks a URL-safe base64 library, so this all begins to get complicated quite quickly - at the end of the above, after *string manipulation* you're left with output littered in `3D`s from the `%3D` encoding of `=`... long story short I chose 'full' format instead.