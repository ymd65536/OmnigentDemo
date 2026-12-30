## 記事のポイント

- Omnigentは、Claude Code、Codex、Cursorなどのコーディングエージェントを1つの層で扱う、オープンソースの「メタハーネス」です
- 危険な操作の前の承認、ツール呼び出し回数の上限、利用額の上限をYAMLのポリシーで書けます
- 書いたポリシーが本当にエージェントを止めるかを、GitHub Codespacesで確かめます
- 【実際に動かして分かった一番のポイントを一言】

## はじめに

「この素晴らしい技術(テクノロジー)に検証を」ということをテーマに技術的にすごいし、筆者が注目してはいるもののなかなか紹介する機会がないものを取り扱う記事となっています。

今回はOmnigentです。コーディングエージェントに仕事を任せる場面が増えるほど、「どこまでやらせてよいか」「いくらまで使ってよいか」を人間が決めて、それを守らせる仕組みが要ります。12/5の記事ではサンドボックスに閉じ込める話をしましたが、今回はエージェントの外側からルールをかける話です。

参考： [【このテク】ワシは面倒なタスクをサンドボックス（AX）に閉じ込める](https://qiita.com/ymd65536/items/9bc824ab191407a4ac89)

では、いこう！！

## Omnigentとは

Omnigentは、既存のコーディングエージェントを束ねて操作するための「メタハーネス」です。READMEでは、Claude Code、Codex、Cursor、OpenCode、Gooseなどに対応していると書かれています。Databricksがオープンソースとして公開したと報じられています。

特徴は以下のとおりです。

- ライセンスはApache License 2.0で、ステータスはalpha
- Python 3.12以上が必要
- ポリシーをサーバー全体、エージェント単位、セッション単位の3段階でかけられる
- Linuxではbubblewrap（bwrap）、macOSではseatbeltでエージェントを隔離する
- ターミナルのほか、Web UI（http://localhost:6767）からも操作できる

## 検証環境を用意する

GitHub Codespacesで試します。

```bash
uname -a
# Linux codespaces-dcf1bd 6.8.0-1073-azure #82~22.04.1-Ubuntu SMP Tue Oct 27 22:13:07 UTC 2026 x86_64 GNU/Linux
```

Linuxではbubblewrap（bwrap）でエージェントを隔離するので、先に入れておきます。

```bash
sudo apt-get update && sudo apt-get install -y bubblewrap
```

## uvをセットアップ

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

インストール後は現在のシェルで次のコマンドを実行します。

```bash
export PATH="$HOME/.local/bin:$PATH"
uv --version
```

## omnigentのセットアップ

omnigentをセットアップします。Python 3.12、uvは0.14.0です。

```bash
uv tool install --python 3.12 omnigent
```

次にomnigentを設定します。

```bash
omnigent setup
```

外部ツールを設定します。ここではCopilotを例にしています。

```bash
# Copilot                 ✓ GitHub token
#     ❯  Install it now (uv tool install --force 'omnigent[copilot]')
#     ❯  Use GitHub Copilot instead
```

【Codespacesでbwrapが動いたか。動かなかった場合はどうしたか】

【使ったOmnigentのバージョン（omnigent --version などで確認）】

## ポリシーを書いたエージェントを用意する

READMEの例にあるキー（name、prompt、executor、policies）で、3つのポリシーをかけたエージェントを1つ作ります。金額と回数は、確かめやすいように小さくしています。

```yaml
# guarded-agent.yaml
name: guarded-agent
prompt: |
  あなたはこのリポジトリで作業するコーディングエージェントです。
executor:
  harness: claude-sdk   # 【codexでもよい】
policies:
  approve_shell:
    type: function
    handler: omnigent.policies.builtins.safety.ask_on_os_tools
  cap_calls:
    type: function
    handler: omnigent.policies.builtins.safety.max_tool_calls_per_session
    factory_params:
      limit: 5
  budget:
    type: function
    handler: omnigent.policies.builtins.cost.cost_budget
    factory_params:
      max_cost_usd: 0.50
      ask_thresholds_usd: [0.30]
```

【docs/POLICIES.mdと見比べて直したところがあれば】

対話で動かすときはWeb UI（http://localhost:6767）から、1回だけ流すときは以下のように動かします。

```bash
omnigent run guarded-agent.yaml -p "【お題】"
```

## 試す1: 危険な操作の前に止まるか

ask_on_os_tools は、シェルの実行やファイルの書き込みの前に承認を求めるポリシーです。エージェントに「【ファイルを消すなど、承認が要るはずのお題】」を頼んでみます。

【実行結果。承認を求められたか、拒否したらどうなったか、スクリーンショット】

## 試す2: ツール呼び出し回数の上限で止まるか

max_tool_calls_per_session の limit を5にしています。READMEの例は50回です。

【何回目で止まったか、止まったときのメッセージ】

## 試す3: 利用額の上限で止まるか

READMEの例では、max_cost_usd を超えると止まり、ask_thresholds_usd に達すると確認を求めます。ここでは0.30ドルで確認、0.50ドルで上限にしています。

Databricksのブログによるとコストのポリシーはセッション内のモデル利用料の累計を追い、上限に達すると高いモデルの呼び出しを止めるものの、安いモデルに切り替えればセッションは続けられるとあります。止まり方が「停止」なのか「制限」なのかも見どころです。

【0.30ドルで確認が出たか、0.50ドルでどう止まったか。金額の数え方で気づいたこと】


## 3つの結果をまとめると

| ポリシー | 期待した動き | 実際 |
| --- | --- | --- |
| ask_on_os_tools | シェルと書き込みの前に承認を求める | 【】 |
| max_tool_calls_per_session | 5回で止まる | 【】 |
| cost_budget | 0.30ドルで確認、0.50ドルで停止 | 【】 |

## もろもろ見て思ったこと

- エージェントごとに設定を書き分けずに、外側の1か所でルールをかけられるのは、チームでエージェントを使うときに効きそうです。【Kentoさんの見立て】
- 12/5のサンドボックスは「何に触れられるか」を絞る話、今回のポリシーは「何をしてよいか」「いくらまでか」を決める話で、両方そろって初めて任せられる、という整理ができそうです。【合っているか、違う考えか】
- alpha版なので、【気になった挙動や、本番で使う前に確かめたいこと】

## まとめ


## 参考資料

- Omnigent GitHubリポジトリ（README）: https://github.com/omnigent-ai/omnigent
- Databricksのブログ「Introducing Omnigent」: https://www.databricks.com/en/blog/introducing-omnigent-meta-harness-combine-control-and-share-your-agents
- Databricksのブログ（Omnigentのcontextual policiesの紹介）: https://databricks.com/blog/contextual-policies-omnigent-using-session-state-better-govern-ai-agents
- 12/5の記事「【このテク】ワシは面倒なタスクをサンドボックス（AX）に閉じ込める」: https://qiita.com/ymd65536/items/9bc824ab191407a4ac89
