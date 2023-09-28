# Toolchain
## ZSH
* [Zsh](https://github.com/ohmyzsh/ohmyzsh/wiki/Installing-ZSH)
## Oh-My-Zsh
* [Oh-My-Zsh](https://ohmyz.sh/#install)
## Homebrew
* [Homebrew](https://docs.brew.sh/Installation)
## Git
### macOS
```sh
brew install git
# sudo port install git
brew install git-gui gh
```
### Linux
```sh
brew install git
brew install git-gui gh
sudo apt install xclip
```
### ssh
#### Check for existing Key
```sh
ls -al ~/.ssh
# Lists the files in your .ssh directory, if they exist
```
#### Generating a new Key
```sh
# Set security
chmod  0700 ~/.ssh

# Generate a new Key
ssh-keygen -t ed25519 -C "your_email@example.com"

# Check SSH-AGENT is running
eval "$(ssh-agent -s)"

# Add the new Key
ssh-add ~/.ssh/id_ed25519

# copy to clipboard with pbcopy or xclip
pbcopy ~/.ssh/id_ed25619.pub
xclip -selection clipboard ~/.ssh/id_ed25519.pub
```
#### Add SSH Key to GitHub
On your GitHub, under `Settings`, select SSH &GPD Keys. Follow the direction to add your key.

### git identity
```sh
git config --global user.name "FIRST_NAME LAST_NAME"
git config --global user.email "MY_NAME@example.com"
git config -l
```

## Git-LFS
``` sh
# Update global git config
brew install git-lfs
git lfs install
```

## Dart SASS
`brew install sass/sass/sass`

# Golang
```zsh
cd ~/Documents/GitHub/
git clone https://github.com/udhos/update-golang
cd update-golang
sudo ./update-golang.sh
```

* [Hugo](https://gohugo.io/)
```sh
CGO_ENABLED=1 go install -tags extended github.com/gohugoio/hugo@latest
hugo version
```
# NodeJS
```sh
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
nvm install node
nvm install-latest-npm
npm i -g postcss-cli @fullhuman/postcss-purgecss autoprefixer rtlcss
```