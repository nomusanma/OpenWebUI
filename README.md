# OpenWebUI
OpenWebUIの準備・実行の仕方まとめ


参考URL
https://qiita.com/Yuzpomz/items/35965a44c958aafbde53

## 概要
Open WebUI ってなに？
Web ブラウザで LLM にアクセスして ChatGPT とか Claude みたいにおしゃれに使えるようになる Python のツールです。特にollama から使える登録済みモデルならすぐに使えるようになります。

ollama ってなに？
ローカルでオフラインでLLMを動かすのが得意なツールです。Transformers や LangChain と違ってスタンドアローンアプリなのでPythonは不要です。

## ollama for Windows のダウンロードとインストール
https://ollama.com/download

ダウンロード後、cmd上で以下のように実行する。
実行したモデルは、自動的にOpenWebUIに反映される
ollama pull qwen2.5
ollama run qwen2.5


## Open WebUI のための venv 環境準備
依存関係を調べるの大変なので新規venv環境を作ることをお勧め。

py --list-paths
python -m venv .venv
python -m venv .venv --clear
py -3.11 -m venv .venv
venv 環境に入って、Pythonのバージョンを確認

cd .venv
scripts/activate
python -V
deactivate
2.2 open-webui のインストール
cd .venv
scripts/activate
python -m pip install --upgrade pip
pip install open-webui
deactivate
完了後、起動コマンドを実行

cd .venv
scripts/activate
open-webui serve

デフォルトではブラウザで下記にアクセスできます。
http://localhost:8080
