Welcome to the ttyd wiki!

## install
```bash
cd html
yarn
yarn run build
```

then follow readme.md

## customized feature
### static file serving

use `TTYD_STATIC_ROOT` environment variable

```bash
TTYD_STATIC_ROOT=~/devel/ttyd/static/ ttyd zsh
curl http://127.0.0.1:7681/static/README.md
```

### sample script
```bash
#!/bin/bash
TTYD_REPO_PATH=~/devel/ttyd
TTYD_STATIC_ROOT=$TTYD_REPO_PATH/static/ ttyd zsh 2> /tmp/ttyd-log &
```
