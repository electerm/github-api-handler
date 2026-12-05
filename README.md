# github-api-handler
electerm github api server, when release, auto update electerm.html5beta.com

[Electerm documentation](https://docs.electerm.org)

# dev
```bash
git clone git@github.com:electerm/github-api-handler.git
cd github-api-handler
cp config.sample.py config.py

# init for ubuntu1604, orjust install pip3, Flask, pydash
./init

# run dev server
./dev-run

# run as production
./run-electerm-github-api-server.sh
```
