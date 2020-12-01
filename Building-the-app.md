## Instructions

1. Install go - https://golang.org/doc/install
1. Clone repo - https://github.com/countertenor/mozart
1. Run the command `export PATH=$PATH:$(go env GOPATH)/bin)` (Please note - to make it persistent, you will have to add the command to your .bashrc)
1. Run `go get github.com/rakyll/statik`
1. Checkout custom branch - `git checkout custom`
1. Custom folder location:
    ```
    resources
    └── templates
        ├── Custom
        │   ├── 00-script1.sh
        │   └── 10-script2.sh
    ```
1. CD to cloned repo base directory.
1. `make build-all` - builds binaries for linux, mac and centOS, inside bin directory. 

## Troubleshooting

### Issue
```
statik/util.go:11:2: no matching versions for query "latest"
```
### Solution

1. Run the command `export PATH=$PATH:$(go env GOPATH)/bin)` (Please note - to make it persistent, you will have to add the command to your .bashrc)
1. Run `go get github.com/rakyll/statik`
