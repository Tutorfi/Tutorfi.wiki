Welcome to the Tutorixa wiki!

## Getting Started
1. Clone this repo
2. Install docker desktop
3. `cd` into `./Tutorixa/build/` and run `InstallDev.{sh/bat}` (choose sh (linux) or bat (windows) depending on system)
4. Install golang and install npm or nodejs
5. run `go mod download`

To see changes when modifying .templ files run `templ generate`


## Linting
run `golangci-lint run`
Go:
We use `golangci-lint`, to ensure that we are following a standard.
You can follow [this](https://golangci-lint.run/usage/install/#local-installation) link to install and run golangci-lint. 

Auto-linter:
```bash
go fmt {directory}
```