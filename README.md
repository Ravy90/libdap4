# libdap4name: Build Khmer AI Story Recap PRO APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'KhmerAIStoryRecapPRO_Source.zip'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Download Source
        uses: actions/checkout@v4

      - name: Extract Project ZIP
        run: |
          sudo apt-get update
          sudo apt-get install -y unzip
          unzip -q KhmerAIStoryRecapPRO_Source.zip -d extracted
          cd extracted/KhmerAIStoryRecapPRO
          ls -la

      - name: Setup Java
        [glob: 381 path(s) under /root; grouped by directory]

/root/.oh-my-zsh/ (374 path(s))
  README.md
  plugins/1password/README.md
  plugins/alias-finder/README.md
  plugins/aliases/README.md
  plugins/ansible/README.md
  plugins/ant/README.md
  plugins/apache2-macports/README.md
  plugins/appsignal-cli/README.md
  plugins/arcanist/README.md
  plugins/archlinux/README.md
  plugins/arduino-cli/README.md
  plugins/argocd/README.md
  plugins/asdf/README.md
  plugins/autoenv/README.md
  plugins/autojump/README.md
  plugins/autopep8/README.md
  plugins/aws/README.md
  plugins/azure/README.md
  plugins/battery/README.md
  plugins/bazel/README.md
  plugins/bbedit/README.md
  plugins/bedtools/README.md
  plugins/bgnotify/README.md
  plugins/bower/README.md
  plugins/branch/README.md
  plugins/brew/README.md
  plugins/bridgetown/README.md
  plugins/buf/README.md
  plugins/bun/README.md
  plugins/bundler/README.md
  plugins/cabal/README.md
  plugins/cake/README.md
  plugins/cakephp3/README.md
  plugins/capistrano/README.md
  plugins/cask/README.md
  plugins/catimg/README.md
  plugins/cdk/README.md
  plugins/celery/README.md
  plugins/charm/README.md
  plugins/chezmoi/README.md
  plugins/chruby/README.md
  plugins/chucknorris/README.md
  plugins/cloudfoundry/README.md
  plugins/codeclimate/README.md
  plugins/codex/README.md
  plugins/coffee/README.md
  plugins/colemak/README.md
  plugins/colored-man-pages/README.md
  plugins/colorize/README.md
  plugins/command-not-found/README.md
  plugins/common-aliases/README.md
  plugins/compleat/README.md
  plugins/composer/README.md
  plugins/conda-env/README.md
  plugins/conda/README.md
  plugins/copybuffer/README.md
  plugins/copyfile/README.md
  plugins/copypath/README.md
  plugins/cp/README.md
  plugins/cpanm/README.md
  plugins/dash/README.md
  plugins/dbt/README.md
  plugins/debian/README.md
  plugins/deno/README.md
  plugins/dircycle/README.md
  plugins/direnv/README.md
  plugins/dirhistory/README.md
  plugins/dirpersist/README.md
  plugins/dnf/README.md
  plugins/dnote/README.md
  plugins/docker-compose/README.md
  plugins/docker/README.md
  plugins/doctl/README.md
  plugins/dotenv/README.md
  plugins/dotnet/README.md
  plugins/droplr/README.md
  plugins/drush/README.md
  plugins/eecms/README.md
  plugins/emacs/README.md
  plugins/ember-cli/README.md
  plugins/emoji-clock/README.md
  plugins/emoji/README.md
  plugins/emotty/README.md
  plugins/encode64/README.md
  plugins/extract/README.md
  plugins/eza/README.md
  plugins/fabric/README.md
  plugins/fancy-ctrl-z/README.md
  plugins/fasd/README.md
  plugins/fastfile/README.md
  plugins/fbterm/README.md
  plugins/firewalld/README.md
  plugins/flutter/README.md
  plugins/fluxcd/README.md
  plugins/fnm/README.md
  plugins/foot/README.md
  plugins/forklift/README.md
  plugins/fossil/README.md
  plugins/frontend-search/README.md
  plugins/fzf/README.md
  plugins/gas/README.md
  plugins/gatsby/README.md
  plugins/gcloud/README.md
  plugins/gcx/README.md
  plugins/geeknote/README.md
  plugins/gem/README.md
  plugins/genpass/README.md
  plugins/gh/README.md
  plugins/git-auto-fetch/README.md
  plugins/git-commit/README.md
  plugins/git-escape-magic/README.md
  plugins/git-extras/README.md
  plugins/git-flow-avh/README.md
  plugins/git-flow/README.md
  plugins/git-hubflow/README.md
  plugins/git-lfs/README.md
  plugins/git-prompt/README.md
  plugins/git/README.md
  plugins/gitfast/README.md
  plugins/github/README.md
  plugins/gitignore/README.md
  plugins/glab/README.md
  plugins/glassfish/README.md
  plugins/globalias/README.md
  plugins/gnu-utils/README.md
  plugins/golang/README.md
  plugins/gpg-agent/README.md
  plugins/gradle/README.md
  plugins/grails/README.md
  plugins/grc/README.md
  plugins/grunt/README.md
  plugins/gulp/README.md
  plugins/hanami/README.md
  plugins/hasura/README.md
  plugins/hcloud/README.md
  plugins/helm/README.md
  plugins/herdr/README.md
  plugins/hermes/README.md
  plugins/heroku-alias/README.md
  plugins/heroku/README.md
  plugins/history-substring-search/README.md
  plugins/history/README.md
  plugins/hitchhiker/README.md
  plugins/hitokoto/README.md
  plugins/homestead/README.md
  plugins/httpie/README.md
  plugins/invoke/README.md
  plugins/ionic/README.md
  plugins/ipfs/README.md
  plugins/isodate/README.md
  plugins/istioctl/README.md
  plugins/iterm2/README.md
  plugins/jake-node/README.md
  plugins/jenv/README.md
  plugins/jfrog/README.md
  plugins/jhbuild/README.md
  plugins/jira/README.md
  plugins/jj/README.md
  plugins/jruby/README.md
  plugins/jsontools/README.md
  plugins/juju/README.md
  plugins/jump/README.md
  plugins/k9s/README.md
  plugins/kamal/README.md
  plugins/kate/README.md
  plugins/keychain/README.md
  plugins/kind/README.md
  plugins/kitchen/README.md
  plugins/kitty/README.md
  plugins/kn/README.md
  plugins/knife/README.md
  plugins/knife_ssh/README.md
  plugins/kompose/README.md
  plugins/kops/README.md
  plugins/kube-ps1/README.md
  plugins/kubectl/README.md
  plugins/kubectx/README.md
  plugins/lando/README.md
  plugins/laravel/README.md
  plugins/laravel4/README.md
  plugins/laravel5/README.md
  plugins/last-working-dir/README.md
  plugins/lein/README.md
  plugins/lighthouse/README.md
  plugins/localstack/README.md
  plugins/logcli/README.md
  plugins/lol/README.md
  plugins/lpass/README.md
  plugins/lxd/README.md
  plugins/macos/README.md
  plugins/macports/README.md
  plugins/magic-enter/README.md
  plugins/man/README.md
  plugins/marked2/README.md
  plugins/marktext/README.md
  plugins/mercurial/README.md
  plugins/meteor/README.md
  plugins/microk8s/README.md
  plugins/minikube/README.md
  plugins/mise/README.md
  plugins/mix-fast/README.md
  plugins/mix/README.md
  plugins/molecule/README.md
  plugins/mongo-atlas/README.md
  plugins/mongocli/README.md
  plugins/mosh/README.md
  plugins/multipass/README.md
  plugins/mvn/README.md
  plugins/mysql-macports/README.md
  plugins/n98-magerun/README.md
  plugins/nanoc/README.md
  plugins/nats/README.md
  plugins/nestjs/README.md
  plugins/ng/README.md
  plugins/ngrok/README.md
  plugins/nmap/README.md
  plugins/node/README.md
  plugins/nodenv/README.md
  plugins/nomad/README.md
  plugins/npm/README.md
  plugins/nvm/README.md
  plugins/oc/README.md
  plugins/octozen/README.md
  plugins/opencode/README.md
  plugins/opentofu/README.md
  plugins/operator-sdk/README.md
  plugins/otp/README.md
  plugins/pass-cli/README.md
  plugins/pass/README.md
  plugins/paver/README.md
  plugins/pep8/README.md
  plugins/per-directory-history/README.md
  plugins/percol/README.md
  plugins/perl/README.md
  plugins/perms/README.md
  plugins/phing/README.md
  plugins/pip/README.md
  plugins/pipenv/README.md
  plugins/pj/README.md
  plugins/please/README.md
  plugins/pm2/README.md
  plugins/pod/README.md
  plugins/podman/README.md
  plugins/poetry-env/README.md
  plugins/poetry/README.md
  plugins/postgres/README.md
  plugins/pow/README.md
  plugins/powder/README.md
  plugins/powify/README.md
  plugins/pre-commit/README.md
  plugins/procs/README.md
  plugins/profiles/README.md
  plugins/pulumi/README.md
  plugins/pyenv/README.md
  plugins/pylint/README.md
  plugins/python/README.md
  plugins/qodana/README.md
  plugins/qrcode/README.md
  plugins/rails/README.md
  plugins/rake-fast/README.md
  plugins/rake/README.md
  plugins/rand-quote/README.md
  plugins/rbenv/README.md
  plugins/rbw/README.md
  plugins/rclone/README.md
  plugins/react-native/README.md
  plugins/rebar/README.md
  plugins/redis-cli/README.md
  plugins/repo/README.md
  plugins/ros/README.md
  plugins/rsync/README.md
  plugins/ruby/README.md
  plugins/ruff/README.md
  plugins/rust/README.md
  plugins/rvm/README.md
  plugins/safe-paste/README.md
  plugins/salt/README.md
  plugins/samtools/README.md
  plugins/sbt/README.md
  plugins/scala/README.md
  plugins/scd/README.md
  plugins/screen/README.md
  plugins/scw/README.md
  plugins/sdk/README.md
  plugins/sfdx/README.md
  plugins/sfffe/README.md
  plugins/shell-proxy/README.md
  plugins/shopify/README.md
  plugins/shrink-path/README.md
  plugins/sigstore/README.md
  plugins/singlechar/README.md
  plugins/skaffold/README.md
  plugins/snap/README.md
  plugins/sops/README.md
  plugins/spackenv/README.md
  plugins/spring/README.md
  plugins/sprunge/README.md
  plugins/ssh-agent/README.md
  plugins/ssh/README.md
  plugins/stack/README.md
  plugins/starship/README.md
  plugins/stripe/README.md
  plugins/sublime-merge/README.md
  plugins/sublime/README.md
  plugins/sudo/README.md
  plugins/supervisor/README.md
  plugins/suse/README.md
  plugins/svcat/README.md
  plugins/svn-fast-info/README.md
  plugins/svn/README.md
  plugins/swiftpm/README.md
  plugins/symfony/README.md
  plugins/symfony2/README.md
  plugins/symfony6/README.md
  plugins/systemadmin/README.md
  plugins/systemd/README.md
  plugins/tailscale/README.md
  plugins/task/README.md
  plugins/taskwarrior/README.md
  plugins/term_tab/README.md
  plugins/terminitor/README.md
  plugins/terraform/README.md
  plugins/textastic/README.md
  plugins/textmate/README.md
  plugins/thefuck/README.md
  plugins/themes/README.md
  plugins/thor/README.md
  plugins/tig/README.md
  plugins/timer/README.md
  plugins/timoni/README.md
  plugins/tldr/README.md
  plugins/tmux-cssh/README.md
  plugins/tmux/README.md
  plugins/tmuxinator/README.md
  plugins/toolbox/README.md
  plugins/torrent/README.md
  plugins/transfer/README.md
  plugins/tt/README.md
  plugins/tugboat/README.md
  plugins/ubuntu/README.md
  plugins/ufw/README.md
  plugins/universalarchive/README.md
  plugins/urltools/README.md
  plugins/uv-env/README.md
  plugins/uv/README.md
  plugins/vagrant-prompt/README.md
  plugins/vagrant/README.md
  plugins/vault/README.md
  plugins/vi-mode/README.md
  plugins/vim-interaction/README.md
  plugins/virtualenv/README.md
  plugins/virtualenvwrapper/README.md
  plugins/volta/README.md
  plugins/vscode/README.md
  plugins/vundle/README.md
  plugins/wakeonlan/README.md
  plugins/watson/README.md
  plugins/wd/README.md
  plugins/web-search/README.md
  plugins/wp-cli/README.md
  plugins/xcode/README.md
  plugins/yarn/README.md
  plugins/yii/README.md
  plugins/yii2/README.md
  plugins/yum/README.md
  plugins/z/README.md
  plugins/zbell/README.md
  plugins/zeus/README.md
  plugins/zoxide/README.md
  plugins/zsh-autosuggestions/README.md
  plugins/zsh-interactive-cd/README.md
  plugins/zsh-navigation-tools/README.md
  plugins/zsh-syntax-highlighting/README.md
  plugins/zsh-syntax-highlighting/highlighters/README.md

/root/.cache/ (7 path(s))
  copilot/pkg/linux-x64/1.0.125/package.json
  copilot/pkg/linux-x64/1.0.125/plugins/browser-use/README.md
  copilot/pkg/linux-x64/1.0.125/webview/node_modules/@webviewjs/webview-linux-x64-gnu/README.md
  copilot/pkg/linux-x64/1.0.125/webview/node_modules/@webviewjs/webview-linux-x64-gnu/package.json
  copilot/pkg/linux-x64/1.0.125/webview/node_modules/@webviewjs/webview/README.md
  copilot/pkg/linux-x64/1.0.125/webview/node_modules/@webviewjs/webview/docs/README.md
  copilot/pkg/linux-x64/1.0.125/webview/node_modules/@webviewjs/webview/package.json

[extensions: .md=378, .json=3]: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build APK
        working-directory: extracted/KhmerAIStoryRecapPRO
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Khmer-AI-Story-Recap-PRO-APK
          path: extracted/KhmerAIStoryRecapPRO/app/build/outputs/apk/debug/app-debug.apk
name: Build Khmer AI Story Recap PRO APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'KhmerAIStoryRecapPRO_Source.zip'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Download Source
        uses: actions/checkout@v4

      - name: Extract Project ZIP
        run: |
          sudo apt-get update
          sudo apt-get install -y unzip
          unzip -q KhmerAIStoryRecapPRO_Source.zip -d extracted
          cd extracted/KhmerAIStoryRecapPRO
          ls -la

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build APK
        working-directory: extracted/KhmerAIStoryRecapPRO
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Khmer-AI-Story-Recap-PRO-APK
          path: extracted/KhmerAIStoryRecapPRO/app/build/outputs/apk/debug/app-debug.apk
---

[![Build Status](https://app.travis-ci.com/OPENDAP/libdap4.svg?token=sZ7AH1JNbtUbge4Y4gRA&branch=master&status=passed)](https://app.travis-ci.com/github/OPENDAP/libdap4)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.1013914.svg)](https://doi.org/10.5281/zenodo.1013914)

---

The OPeNDAP C++ implementation of DAP2 and DAP4.

- API documentation: <https://opendap.github.io/libdap4/html/>
- Release history: [`NEWS`](NEWS)
- Build/install details: [`INSTALL`](INSTALL)
- CMake notes: [`README.cmake.md`](README.cmake.md)

## What this library provides

- Core DAP2/DAP4 data model and protocol classes.
- Client/server support libraries and utilities.
- Command-line clients including `getdap` and `getdap4`.

## Build quick start (autotools)

From a release tarball:

```sh
./configure
make
make check
make clean
make dist
```

From a git checkout:

```sh
autoreconf --force --install --verbose
./configure
make
make check
```

Consider using `--prefix=$prefix --enable-developer` for any build where you will be
working on the code.

## Requirements (summary)

- Modern C++ compiler (configure checks C++11/C++14 support).
- `autotools` or `cmake` to build the code.
- `libcurl` and `libxml2` (and `libuuid` on Linux).
- `flex` and `bison` for parser generation.
- `groff` for the man pages to render.
- `bear` for the `compile_commands.json` database used by vscode (and CLion)
- `CppUnit` to run `make check`.

For exact versions and platform notes, see [`INSTALL`](INSTALL).

## Project file guide

- [`NEWS`](NEWS): version-by-version release notes.
- [`ChangeLog`](ChangeLog): detailed historical changes.
- [`INSTALL`](INSTALL): build and install instructions.
- [`README.coverage.md`](README.coverage.md): How to build coverage data.
- [`README.dodsrc`](README.dodsrc): client `.dodsrc` behavior and options.
- [`README.AIS`](README.AIS): historical AIS notes.
- [`README.gh-pages.md`](README.gh-pages.md): publishing and maintenance notes for GitHub Pages docs.
- [`README.pre-commit.md`](README.pre-commit.md): pre-commit hook setup and usage.
- [`README.vscode.md`](README.vscode.md): VS Code workspace and task configuration notes.
- Zenodo GitHub integration/settings for `OPENDAP/libdap4`: <https://zenodo.org/account/settings/github/repository/OPENDAP/libdap4>

<!-- build me nao -->name: Build Khmer AI Story Recap PRO APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'KhmerAIStoryRecapPRO_Source.zip'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Download Source
        uses: actions/checkout@v4

      - name: Extract Project ZIP
        run: |
          sudo apt-get update
          sudo apt-get install -y unzip
          unzip -q KhmerAIStoryRecapPRO_Source.zip -d extracted
          cd extracted/KhmerAIStoryRecapPRO
          ls -la

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build APK
        working-directory: extracted/KhmerAIStoryRecapPRO
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Khmer-AI-Story-Recap-PRO-APK
          path: extracted/KhmerAIStoryRecapPRO/app/build/outputs/apk/debug/app-debug.apk
