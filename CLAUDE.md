# プロジェクトメモ

## 方針
- **スクリプト言語は Ruby を優先**する。強い事情（Ruby で実現困難／既存が Python 等）がない限り、
  自動化スクリプトやワンショットの処理は Python ではなく Ruby で書くこと。

## 構成
- このリポジトリは `tools.kakipo.com`（GitHub Pages）のツール置き場。各ツールは `<名前>/index.html`。
- 鋳造価格ツール: `yuai2026/`。単価は税込で扱い、合計も税込（消費税の別途加算なし）。
- シルバー地金単価は `scripts/update_prices.rb`（Ruby）が日次取得し保存。ページ起動時に読み込んで反映する。
  - 鋳造相場＝Seaforce SV925/950、一般相場＝田中貴金属 銀（いずれも税込・円/g）、
    銀スポット＝Yahoo Finance 銀価格×ECB USD/JPY（Frankfurter API）の換算（税抜・円/g、履歴へ自動バックフィル）。
    ※GitHub Actions のIPからは stooq（回数制限）・LBMA（403）は使えない（2026-10に検証済み）。Frankfurter は実績あり。
  - 田中貴金属は 2026-10-23〜10-30 に GitHub Actions のIPへ HTTP 503（アクセス制限）を返していた（10-31 復旧）。
    再発に備え1回だけ試行し、田中の失敗ではビルドを失敗扱いにしない。
  - Yahoo の `XAGUSD=X` は 2026-12 時点で HTTP 404。`SI=F`（COMEX先物）を先に試す。
  - デプロイのアーティファクト名は `github-pages-<run_attempt>`。再実行時の名前衝突（Multiple artifacts）を避けるため。
  - `yuai2026/prices.json`＝最新値、`yuai2026/prices-history.json`＝日次の時系列（チャート用）。
  - チャートは Chart.js（CDN）で3系列（鋳造・一般・スポット）を重ねて表示。
    鋳造・一般は導入日（2026-06-27）から日次蓄積、スポットは履歴へ自動バックフィル。取得できなかった日は欠測として記録しない。

## DNS・ドメイン
- `kakipo.com` のレジストラは Squarespace だが、**DNS は Cloudflare 管理**（2026-07-31 にネームサーバー移行）。
  DNS レコードの変更は Cloudflare ダッシュボードで行う。Squarespace 側の DNS 設定は無効なので触らない。
- `tools` サブドメインは CNAME → `kakipo.github.io`（**Proxy は DNS only／グレー雲**。GitHub Pages の証明書発行のため）。
- 過去の障害: NS 移行時に `tools` の CNAME が引き継がれず NXDOMAIN になった（2026-08 復旧）。
  NS やレコードを変更した際は `tools.kakipo.com` の疎通確認をすること。
