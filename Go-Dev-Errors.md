1.go install runtime/internal/sys: mkdir /usr/local/go/pkg/darwin_386: permission denied
```
    Reason: timestamp caused
    Solution: update date of dir GOROOT with command: "$ sudo find /usr/local/go -type f -exec touch {} \;"
```