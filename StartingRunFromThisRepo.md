# Starting from this repository

First, install __latest__ __x64__ version (__>= 7.6.x__) of [Node.js](https://nodejs.org) and [npm](https://npmjs.org) >= __5.0.x__.

``` shell
git clone https://github.com/poooi/poi && cd poi
npm install
npm start
```

Tips:
- do not use yarn or npm < 5 because the lock file is npm 5+ specific

- running `npm install` is not necessary with every `git pull`, however they're recommended after a major version bump. In case of any dependency or `require` error, try re-running them.

- If you use windows subsystem for linux (WSL), use `export npm_config_platform=win32 && npm install` instead of `npm install` for correct electron installation.

- If you have trouble downloading electron executables from github/amazonaws, [you may set ELECTRON_MIRROR environment variable](https://github.com/electron-userland/electron-download).