1.go install runtime/internal/sys: mkdir /usr/local/go/pkg/darwin_386: permission denied
```
    Reason1: Authority caused
    Solution1: grant authority to dir “/usr/local/go/pkg” with command: "$ sudo chmod 777 /usr/local/go/pkg"

    Reason2: timestamp caused
    Solution2: update date of dir GOROOT with command: "$ sudo find /usr/local/go -type f -exec touch {} \;"
```