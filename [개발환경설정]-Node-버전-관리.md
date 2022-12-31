## 설치

```sh
# 1. nvm 설치
$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | zsh

# 2. Node 설치 (v16 중 가장 최신 버전)
$ nvm install 16
```

## 사용법

1. 설치된 node 버전 중 원하는 node 버전을 사용하고 싶을 때

   ```sh
   # check version
   $ node -v || node --version
   
   # list installed versions of node (via nvm)
   $ nvm ls
   
   # 특정 버전 사용
   $ nvm use {version}
   ```

2. 프로젝트 진입시 `.nvmrc` 파일에 표기된 node 버전을 자동으로 설정하고 싶을 때

   * 사용중인 터미널이 zsh일 경우

     ```sh
     # 1. .zshrc 파일을 연다.
     
     vi $HOME/.zshrc
     
     
     # 2. 다음 명령어를 .zshrc 파일에 붙여 넣는다.
     
     autoload -U add-zsh-hook
     load-nvmrc() {
       local node_version="$(nvm version)"
       local nvmrc_path="$(nvm_find_nvmrc)"
     
       if [ -n "$nvmrc_path" ]; then
         local nvmrc_node_version=$(nvm version "$(cat "${nvmrc_path}")")
     
         if [ "$nvmrc_node_version" = "N/A" ]; then
           nvm install
         elif [ "$nvmrc_node_version" != "$node_version" ]; then
           nvm use
         fi
       elif [ "$node_version" != "$(nvm version default)" ]; then
         echo "Reverting to nvm default version"
         nvm use default
       fi
     }
     add-zsh-hook chpwd load-nvmrc
     load-nvmrc
     
     
     # 3. 터미널을 완전히 종료하고 다시 터미널을 켜서 프로젝트 디렉토리로 이동하면 .nvmrc 파일에 표기된 Node.js 버전으로 자동으로 변환되는 것을 볼 수 있다.
     ```

   * 다른 터미널 사용시

     [문서 링크](https://github.com/nvm-sh/nvm#deeper-shell-integration)


## 트러블슈팅

* `command not found: nvm` 오류

  다음 중, 한 가지 방법을 선택해서 해결할 수 있다.

  1. 현재 사용중인 터미널을 재시작 후 `nvm` 명령어 입력

  2. 현재 터미널에서 다음과 같은 명령어 실행

     ```bash
     export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
     [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
     ```

  3. 사용중인 터미널에 따라 다음과 같은 명령어 실행

     bash: `source ~/.bashrc`

     zsh: `source ~/.zshrc`

     ksh: `. ~/.profile`

## References

* [nvm 공식 문서](https://github.com/nvm-sh/nvm)