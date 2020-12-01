## Instructions

1. Install go - https://golang.org/doc/install
1. Clone repo - https://github.com/countertenor/mozart
1. Checkout pqa branch - git checkout pqa
1. Custom folder location:
    ```
    resources
    └── templates
        ├── Custom
        │   ├── 00-script1.sh
        │   └── 10-script2.sh
    ```
1. make build-all - builds binaries for linux, mac and centOS, inside bin directory. 

## Troubleshooting

### Issue
```
statik/util.go:11:2: no matching versions for query "latest"
```
### Solution
```
go get github.com/rakyll/statik and add your $GOPATH/bin to $PATH

go env GOPATH - to find out $GOPATH
```