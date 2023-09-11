System updates should be applied at least weekly while the repo is stable. Repo updates daily before each session.

## System Updates
### on MacOS
```sh
sudo softwareupdate -i -a -R
```
### on Linux
```sh
    sudo apt update
    sudo apt upgrade
```
## Golang
```sh
    cd ~/Documents/GitHub/update-golang
    sudo ./update-golang.sh
    cd ../WealthInnovationsCA-Hugo
    go get -u
```
## Homebrew
```sh
    brew update
    brew upgrade
```

## Repo Updates
```sh
    git pull
    npm ci
    hugo mod get -u
    nlm dev run
```