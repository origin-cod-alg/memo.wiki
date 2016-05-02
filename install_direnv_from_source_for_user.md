## Install direnv from source for user(linux)
管理者権限無しでdirenvをインストールする

### Outline
概要
> https://github.com/direnv/direnv#install
>>
## Install
### From source
Dependencies: make, golang 
```shell
git clone https://github.com/direnv/direnv
cd direnv
make install
# or symlink ./direnv into the $PATH
```

### Install golang(v1.6.2 2016/04/30)
go言語をインストールする  
実際ちゃんと動くかは知らんです(未動作確認)
```shell
$ git clone --branch release-branch.go1.4 --depth 1 https://github.com/golang/go.git [仮置きディレクトリ]/go1.4
$ cd [仮置きディレクトリ]/go1.4/src
$ ./make.bash
$ export GOROOT_BOOTSTRAP=[仮置きディレクトリ]/go1.4
$ git clone --branch release-branch.go1.6 --depth 1 https://github.com/golang/go.git [ソースを置く場所]/go1.6
$ cd [ソースを置く場所]/go1.6/src
$ ./make.bash
$ cd [PATHが通ってる場所]
$ ln -si [ソースを置く場所]/go1.6/bin/go
$ ln -si [ソースを置く場所]/go1.6/bin/gofmt
```

### Install direnv
direnvをインストールする
```shell
$ git clone https://github.com/direnv/direnv.git ~/.direnv
$ cd ~/.direnv
$ export DESTDIR=[アクセル権限があってpathが通ってる場所]
$ make install
```

#### Errors
##### command not found: md2man
(たぶんこんな感じのエラーだったと思う...忘れた)  
マニュアルを作成するのにmd2manっていうgemが必要っぽい  
Dependencies: rubygems
```shell
$ gem install md2man
```