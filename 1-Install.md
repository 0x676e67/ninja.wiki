- #### Platform

  - `x86_64-unknown-linux-musl`
  - `aarch64-unknown-linux-musl`
  - `armv7-unknown-linux-musleabi`
  - `armv7-unknown-linux-musleabihf`
  - `arm-unknown-linux-musleabi`
  - `arm-unknown-linux-musleabihf`
  - `armv5te-unknown-linux-musleabi`
  - `i686-unknown-linux-gnu`
  - `i586-unknown-linux-gnu`
  - `x86_64-pc-windows-msvc`
  - `x86_64-apple-darwin`
  - `aarch64-apple-darwin`

- #### Ubuntu(Other Linux)

Making [Releases](https://github.com/gngpp/ninja/releases/latest) has a precompiled binaries, in Ubuntu, for example:

```shell
wget https://github.com/gngpp/ninja/releases/download/v0.9.28/ninja-0.9.31-x86_64-unknown-linux-musl.tar.gz
tar -xf ninja-0.9.31-x86_64-unknown-linux-musl.tar.gz
mv ./ninja /bin/ninja
./ninja run

# Online update version
ninja update

# Run the process in the foreground
ninja run

# Run the process in the background
ninja start

# Stop background process
ninja stop

# Restart background process
ninja restart

# Check background process status
ninja ps

# View background process logs
ninja log

# Generate configuration file template, serve.toml
ninja gt -o serve.toml

# Specify the configuration file template to run, bypassing the cumbersome cli commands
ninja (run/start/restart) -C serve.toml
```

- #### Docker

> Mirror source supports `gngpp/ninja:latest`/`ghcr.io/gngpp/ninja:latest`

```shell
docker run --rm -it -p 7999:7999 --name=ninja \
  -e LOG=info \
  -v ~/.ninja:/root/.ninja \
  ghcr.io/gngpp/ninja:latest run
```
