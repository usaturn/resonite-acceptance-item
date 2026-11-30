# アイテム制作

`content/main.json` の root は、この作品が所有する持ち運び可能なアイテム 1 個。雛形は root に `ObjectRoot` と `Grabbable` を持つ最小例で、装備や UI の実装・動作確認は含まない。

[先例の emission editor](https://github.com/usaturn/resonite-emission-editor) のように、宣言を `content/`、ProtoFlux を `flux/` に分ける。Python などの補助ツールが必要になれば、制作用の入力や生成ファイルと分けて置く。UI、装備・操作ロジック、素材の provider と Flux は原則 item root 内に収める。装備で親が変わる root を作る場合は `runtimeRelocatable` と、変わらない `identityFields` を設計する。Primary action が必要な装備ツールでは `RawDataTool` と `RawDataToolEvents` の使い方を同梱スキルで確認する。

外部参照は最小にし、意図的な参照は宛先・メンバー・必要な理由を記録する。実機での `resoloop item audit --strict` では、対象 item root と同じ所有キーの state を明示し、想定外の参照を修正する。許可が必要な場合は対象を確認して `--allow-external` または狭い `--allow-external-role` を使い、検査を通すためだけに一括で許可しない。

ワールド内に組み込む場合も、item 自体の制作・検証・保存は独立した repo と state で続ける。ワールドに取り込んだインスタンスには取り込み先側で参照と配置を持たせ、item の制作 state を共有しない。

## 制作開始と再利用

[共通の制作手順](studio.md) に従い、登録・常設 studio worktree・オフライン検証を済ませる。実機に適用した場合は、構造と参照を監査し、把持・意図した装備/操作・UI・Flux の反応を用途に応じて確認する。Resonite のインベントリに item を保存し、別のワールドで取り出して、見た目、操作、参照切れの有無を再確認する。Git への保存をこの確認の代わりにしない。

## 携帯ライトの実機確認

`content/main.json` に、ライト本体、前向きのスポット光源、素材をまとめてある。`flux/Main.pg` は装備時に点灯し、装備を解除すると消灯する。Flux マニフェストの参照先はすべて本体の内側にある。本体の色とレンズの素材は `PBS_Metallic` を使い、その `_shader` は Resonite が用意する共有シェーダーを参照する。

専用セッションで studio の手順に従って scene を適用した後、同じ接続先で `resoloop flux deploy-manifest flux/resoloop.flux.json` を実行する。RawDataTool が本体の下に作った左右の GripPose が各 1 個であることを再観測する。各 pose の前方が照射点を向いていることは tool audit で確かめる。装備前に item root を指定して `item audit --strict` と `tool audit` を行う。共有シェーダーへの参照が報告された場合は、参照先が Resonite の `Assets` 配下の `Shaders` にある `StaticShader` であることを確かめ、確認できた `--allow-external-role '[FrooxEngine]FrooxEngine.PBS_Metallic:_shader'` だけを加えて `item audit --strict` を再実行する。ライトを装備して壁を照らし、手の向きを変えると光の位置が動くこと、装備を解除すると消灯することを左右の手で確かめる。

インベントリに保存する対象は `ResoLoop_Test_SurveyLamp` 全体。別のワールドで取り出し、見た目、装備、照射、消灯を再確認する。`lamp` カメラは初期の配置を撮影する。実際の操作と保存後の結果を記録する。
