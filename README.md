# dotfiles

> my system configurations (dotfiles & instructions)

## package/devtool manager

- [Homebrew](./macos/homebrew/README.md)

- mise

  - <https://mise.jdx.dev/installing-mise.html>
    - > the Homebrew formula can be substantially slower and larger, and package-manager releases may also trail a mise release.
  - <https://x.com/jdxcode/status/2091176967051591881>
    - > don't use homebrew to install mise!

  ```sh
  curl https://mise.run | sh
  ```

## mise bootstrap

`<env>`를 `private`(개인용) 또는 `work`(업무용) 으로 바꿔 dotfiles 저장소 루트에서 실행

```sh
# mise 설치 직후 현재 셸의 PATH에 추가
export PATH="$HOME/.local/bin:$PATH"

# 현재 설정 상태 확인
mise -E <env> bootstrap status

# 전체 실행 미리보기
mise -E <env> bootstrap --update --dry-run
# 최초 설치 및 증분 동기화
mise -E <env> bootstrap --update
# zsh 저장소만 업데이트하고 자동 완성 캐시 삭제
mise bootstrap --only repos --update
```

충돌하는 파일과 디렉터리를 모두 덮어쓰려면 필요한 내용을 먼저 백업한 뒤 `--force-dotfiles`를 추가해 재실행

## files

### .zprofile

- [`.zprofile`](./.zprofile)

### zshrc

- [`.zshrc`](./.zshrc)
- [`.zshrc_init`](./.zshrc_init)
- [`.zshrc_history`](./.zshrc_history)
- [`.zshrc_alias`](./.zshrc_alias)
- [`.zshrc_func`](./.zshrc_func)

> <https://github.com/pravusid/TIL/blob/main/Linux/oh-my-zsh-alias.md>

### gitconfig

- [`.gitconfig`](./.gitconfig)
- [`.gitconfig_private`](./.gitconfig_private)
- [`.gitignore_global`](./.gitignore_global)

> <https://github.com/pravusid/TIL/blob/main/Git/git-config.md>

### vimrc

- [`.vimrc`](./.vimrc)

## Troubleshooting

### zsh compinit 오류

> zsh compinit: insecure directories, run compaudit for list.
> Ignore insecure directories and continue [y] or abort compinit [n]

소유권 변경으로 오류 해결

<https://github.com/ohmyzsh/ohmyzsh/blob/master/lib/compfix.zsh>

```sh
compaudit | xargs chmod g-w
```
