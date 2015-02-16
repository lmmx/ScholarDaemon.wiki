Multiple bots can be run through listing their short codes as arguments to `rundaemon`, e.g.

```bash
rundaemon idp
```

for a `bot_registry.json` file in the [`config`](https://github.com/lmmx/scholaRdaemon/tree/master/config) folder containing:

```json
{"bots":{"idp":"IDP_papers"}}
```

which would subsequently be associated with an `IDP_papers` sub-directory under `config`, and thus use the Twitter and Gmail authentication information also stored as JSON there.

Available bot short codes can be listed by running `rundaemon -h` or `rundaemon --help`