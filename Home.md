Local environment documentation.

## Setup

Run these commands just once to prepare your environment.

**Install go**

Go is backward compatible, so as long you have the latest go version you'll be able to run every go application.

```
brew install go
```

**Add GOPATH to your path**

For bash:

```
echo 'export PATH='`go env GOPATH`'/bin:$PATH' >> ~/.bash_profile && source ~/.bash_profile
```

For Zsh:

```
echo 'export PATH='`go env GOPATH`'/bin:$PATH' >> ~/.zshrc && source ~/.zshrc
```