## 使用例
メッセージは適宜変更．数値は数字と文字列のどちらで表すのかはよくわからん（Uint128は文字列？）
```bash
# Network の状態取得
$ secretcli status

# アドレス作成
$ secretcli keys add <key-name>

# アドレス確認
$ secretcli keys list
$ secretcii keys show <key-name>

# アドレスの残高等確認
$ secretcli query account <address>

# 送金
$ secretcli tx send <key-name> <dist-address> <amount> --memo <tx-memo> --chain-id=<chain-id>

# コントラクトの一覧取得
$ secretcli query compute list-code

# コントラクトの情報取得
$ secretcli query compute list-contract-by-code <code-id>

# コントラクトのデプロイ
$ secretcli tx compute store contract.wasm --from <key-name> -y --gas 10000000 --gas-prices=1.0uscrt

# インスタンス生成
$ secretcli tx compute instantiate <code-id> "{\"denom\": \"uscrt\"}" --from <key-name> --label "<label-string>" -y

# トランザクション情報の表示
$ secretcli query tx <tx-hash>

# クエリ (query の呼び出し)
$ secretcli query compute query <contract-address> "{\"config\": {}}"
$ secretcli query compute query <contract-address> "{\"poll\": {\"poll_id\": 1}}"

# クエリ (handle の呼び出し)
$ secretcli tx compute execute <contract-address> "{\"create_poll\": {\"quorum_percentage\": 0,\"description\": \"first poll\",\"start_height\": 1,\"end_height\": 120000}}" --from <key-name>
$ secretcli tx compute execute <contract-address> "{\"stake_voting_tokens\": {}}" --amount 1000uscrt --from <key-name>
$ secretcli tx compute execute <contract-address> "{\"cast_vote\": {\"poll_id\": 1, \"vote\": \"yes\", \"weight\": \"1\"}}" --from <key-name>
$ secretcli tx compute execute <contract-address> "{\"end_poll\": {\"poll_id\": 1}}" --from <key-name>
```

## [ソースコード](https://github.com/enigmampc/SecretNetwork)の歩き方
secretcli のメインは[ここ](https://github.com/enigmampc/SecretNetwork/blob/master/cmd/secretcli/main.go)．  
いろいろインポートされてるのでインポート先を見るの大事，[ここ](https://github.com/enigmampc/SecretNetwork/blob/master/x/compute/client/cli/tx.go)とか．
