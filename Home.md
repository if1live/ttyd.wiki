Welcome to the ttyd wiki!

## customized feature
### static file serving

use `TTYD_STATIC_ROOT` environment variable

```
TTYD_STATIC_ROOT=~/bin/ttyd/static/ ./ttyd bash
curl http://127.0.0.1:7681/static/README.md
```

