# Personal website — source

Hugo source for <https://martinmenten.github.io>, built with the
[Academic](https://github.com/gcushen/hugo-academic) theme.

## Toolchain

| | |
|---|---|
| Hugo | **0.54.0**, standard build (not `extended`) |
| Theme | `hugo-academic` @ `a554d5d` (`v4.0.0-34-ga554d5dc`) |
| Site output | `martinmenten.github.io` @ the commit pinned in `public/` |


## Setup from a fresh clone
### 1. Submodules

Checkout submodules.

```sh
git submodule update --init --recursive
```


### 2. Hugo 0.54.0

Install older version of Hugo needed for the used template.

```sh
mkdir -p bin
curl -L -o /tmp/hugo054.tar.gz \
  https://github.com/gohugoio/hugo/releases/download/v0.54.0/hugo_0.54.0_macOS-64bit.tar.gz


tar -xzf /tmp/hugo054.tar.gz -C bin hugo
chmod +x bin/hugo
./bin/hugo version
# Hugo Static Site Generator v0.54.0-B1A82C61 darwin/amd64
```


## 3. Testing

Hosts a local version of the website that can be viewed for testing.

```sh
./bin/hugo server
```


## 4. Deploying

Building writes into `public/`, which is a checkout of the
`martinmenten.github.io` repo. Nothing goes live until it is pushed from
*inside* that directory.

```sh
# 1. Put public/ on a branch — submodules check out detached, which blocks pushing
cd public && git checkout master && git pull && cd ..

# 2. Generate the site into public/
./bin/hugo

# 3. Publish it — this is what actually updates the live site
cd public
git add -A
git commit -m "Build after <month year> changes."
git push

# 4. Record the new build in this repo
cd ..
git add public
git commit -m "Updated to newest subproject commit."
git push
```

If a commit was already made while detached, move the branch onto it, then push:

```sh
cd public && git checkout -B master <commit> && git push origin master
```
