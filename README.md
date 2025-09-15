# ahc000
AHC039をベースとしたAtCoder Heuristic Contestのテンプレートリポジトリです。

## チートシート

### 初期化

Rust言語と目的関数`max`で非対話的に初期化：
```sh
pahcer init -p ahc000 -o max -l rust
```

C++と目的関数`min`で対話的に初期化：
```sh
pahcer init -p ahc030 -o min -l cpp -i
```

ツールのダウンロード
```sh
./download-tools.sh "URL_TO_ZIP_FILE"
```

`pahcer-studio`の実行
```sh
cd pahcer-studio
yarn install && yarn start
```

### 実行

全ケース実行

```sh
pahcer run
```

単一ケース、出力をクリップボードにコピー

```sh
./run.sh 0 -c
```

単一ケース、コンソールに出力を表示

```sh
./run.sh 0 -o
```
