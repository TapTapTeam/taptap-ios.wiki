## 1. mise 설치 및 버전 확인
```sh
# mise 설치
$ curl https://mise.run | sh
# mise 특정 버전으로 설치 (Wade Version)
$ curl https://mise.run | MISE_VERSION=v2025.5.16 sh

# mise 버전확인
$ mise -v
```

## 2. Tuist 설치
``` sh
$ mise install tuist            # Install the current version specified in .tool-versions/.mise.toml
$ mise install tuist@x.y.z      # Install a specific version number
$ mise install tuist@3          # Install a fuzzy version number
```

[Tuist Docs](https://docs.tuist.dev/en/guides/quick-start/install-tuist)