# OCI 共同開発者向け性能評価

この手順は公開リポジトリを維持したまま、検証専用 OCI インスタンスで信頼できる共同開発者のコードを評価するためのもの。本番デプロイとは分離する。自動で外部 PR を実行しない。GitHub は公開リポジトリへのセルフホストランナー接続を非推奨としているため、以下の制限を満たせない場合は接続しない。

## 接続前の必須条件

- main をブランチ保護または ruleset で保護し、直接 push・force push・削除を禁止し、レビューを経た変更だけを許可する。
- Organization の Runner group `tabi-planner-benchmark` はこのリポジトリだけに限定し、Selected workflows を `Future-Atlas/tabi-planner/.github/workflows/optimization-benchmark.yml@refs/heads/main` のみにする。他の workflow に利用を許可しない。
- OCI は検証専用 VM。Runner は専用ユーザー tabi-runner として起動し、sudo、docker ソケット、管理者の SSH 鍵、DB/本番 secrets を渡さない。公開結果にも秘密情報・実利用者データを含めない。
- OCI インスタンス・プリンシパル/IMDS へのアクセスを runner から遮断し、不要な Run Command の動的グループ/権限を見直す。OS の systemd/cgroup で CPU、メモリ、プロセス数の上限を設定し、ディスク容量を監視する。workflow の timeout や同時実行制限は OS の隔離やハード上限を代替しない。
- Runner は信頼済みコード専用であり、永続 runner は過去のジョブの影響を受け得る。未知の外部コードを実行しない。疑わしい実行後は VM/runner を再構築する。無料トライアル終了前に結果を保存し、runner を停止・登録解除する。
- 管理者が git、python3、python3-venv、time を Ubuntu に導入し、GitHub が案内する最新版 Linux x64 runner をグループに登録する。トークンは公開しない。グループ制限・main 保護の確認前には登録しない。

## 使い方

1. 共同開発者は同じリポジトリの開発ブランチに push し、評価対象のコミットと依存関係をレビューする。fork や未確認の外部 PR のコードは評価しない。
2. GitHub Actions → Optimization Benchmark (OCI) → Run workflow で実行元を main にする。target_branch は評価対象のブランチ、expected_sha はその HEAD の完全な40桁 SHA（`git rev-parse HEAD`）。reviewed_code を確認して実行する。
3. 初期モード graph-only は既存の合成 fixture の時刻セルグラフを計測し、Gurobi をインストールしない。ソルバー計算時間や解の品質は計測しない。
4. gurobi-evaluation は現在の既存の bounded synthetic benchmark を実行する。商用利用不可のサイズ制限付きライセンスを使用するため、このプロジェクトでの評価用途が許諾されることを所有者が確認するまで、リポジトリ変数 BENCHMARK_GUROBI_LICENSE_REVIEWED を 1 にしない。学生ライセンスや本番の資格情報を持ち込まない。HiGHS の実装は別途必要。
5. Summary と Artifacts からコミット SHA、環境、3回の各測定と中央値、計算時間、利用可能な目的関数値/ギャップ、実行ごとの最大 RSS の目安を確認する。成果物は7日間保持、公開リポジトリ上では公開情報として扱う。比較時は同じ fixture、mode、CPU/メモリ構成、依存関係とソルバー設定を使用する。現行ソルバーは2スレッドであり、16 vCPU を全て使用することは保証しない。

GitHub 提供 runner でブランチの HEAD と SHA を照合し、検証済み SHA のみ OCI で取得する。workflow は contents: read、checkout credentials の永続化なし、同時実行1件、各測定180秒、ジョブ20分。比較は異なる SHA の実行結果で行う。fixture や評価スクリプトの変更は比較条件が変わるため別途レビューする。これはアクセス制限や任意コードの完全なサンドボックスではない。

公式参照:
- https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access
- https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow
- https://support.gurobi.com/hc/en-us/articles/29682074018833-What-does-Restricted-license-for-non-production-use-only-mean
