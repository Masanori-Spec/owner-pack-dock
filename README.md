# OwnerPackDock — ownerを付けた子が消える理由を確かめる

[配布ZIPをダウンロード](./OwnerPackDock-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Godotで動的に作ったノードをPackedSceneへ個別に保存する際、ownerが書出しルートでも、中間の親ノードがその書出しで対象外なら子孫も落ちます。逆に、中間の親だけ修正すると、以前隠れていたデバッグ用ノードが一緒に現れることがあります。

OwnerPackDockは、変更できない親子関係と許可されたowner候補を入力し、**複数の独立した書出しルートの必須ノード・除外ノード**を同時に照合。最少変更費用のowner案と、行方不明ノードの最初の遮断箇所を示すツールです。

English（配布ZIP内: `README.en.md`） · 実Godot階層照合票（配布ZIP内: `examples/pack-card.pdf`） · 方法・比較（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

## 試す

ZIP展開後、Python 3.10以降（計画CLIは標準ライブラリのみ）。

    python3 ownerpackdock.py examples/multi-pack.json
    python3 ownerpackdock.py examples/conflict.json
    python3 ownerpackdock.py examples/budget.json
    python3 ownerpackdock.py examples/protected-cut.json
    python3 ownerpackdock.py examples/cheap-leaves.json --output my-plan.json

主例はStage/Set/Draftの3つを書き出す。5→0指摘、5変更、費用6：
- Stageに必要なBannerはowner=Stageだが、親Frameがownerなしのため消えている。FrameのownerをStageにする。
- そのままだとDebugとその子Tailも現れるため、Debugのownerをnullにする。Tailのownerを変更しなくても両方除外される。
- Set書出しにはWidgetとIconを含める。IconのownerをSetに付け、不要Guideをnullにする。
- Draft自体をStageから除外しても独立Draft書出しでToolは維持できる。
- conflict例ではStageとSetに同じBannerを要求しHOLD。一つのplainノードに両方のownerは付けられない（インスタンスによる解決は対象外）。
- 予算4では最低費用6のためHOLD。protected-cutでは中間Frameによる遮断を意図通り保つ。cheap-leavesでは親1変更の費用5より、子2変更の費用2を選ぶ。

## Godotの実物

`examples/godot/project.godot` をGodot 4.8で開いて実行（F5）。24保存TSCNを読み直し、ノードID、親経路、ownerとローカルposition、保存メタデータを照合して結果を表示します。`scenes/multi-pack-before-Stage.tscn` と `multi-pack-after-Stage.tscn` を開いて階層を比較。Set/Draftそれぞれの書出しも同梱されています。HOLDのafterは元のままです。

**重要：本ツールの「独立書出し」とは元の木からステージ用plain Node2Dを複製し、書出しルート外を指すownerをnullにした上で、その複製をpackすることです。** 元の入れ子ノードを直接packする手順と同じではありません。Godot 4.8では、外の祖先をownerに持つ生の子ルートを直接packすると戻り値OKでもエラーが記録される実測反例があります。同梱のnegative controlで確認済み。ステージ用複製では元の木を変更せず、ノード名・親子・ローカル位置・合成IDメタデータだけを再現します。任意のGodotノードを包括的に複製するツールではありません。

実案件では観測したownerと許可できる変更候補をJSONに入力し、診断を基に手動で自分の書出しステージを整えてください。既存プロジェクトは自動変更しません。null案は宣言した候補だけ。見た目や実ゲームのノード依存関係は別途確認が必要です。

## 入力

- nodes：親より後に子を並べる1〜64ノード。idは全体で一意、最初のノードだけparent=null（唯一の木のルート）。ownerは厳密な祖先IDまたはnull。自分自身・兄弟は不可。
- choices：1〜8件、ownerとcost（現在のownerは費用0、変更は正整数1〜1000）。元の親子関係は変更不可。positionは親に対する整数ローカル座標[x,y]（合成ステージ証跡のため、-4096..4096）。
- exports：1〜8個、rootを一意に指定し、そのルートの下のinclude（必須）とexclude（除外）を宣言。rootは常に含まれ除外不可。未指定ノードは自由、厳密な出力集合が必要なら残り全てをexcludeに列挙。
- budget（任意）は総費用上限。最小総費用→変更数→深さ優先のowner名（null最初、辞書順）で選択。最低費用が予算超過ならHOLD。

出力はbeforeの実モデルpack順、必須なのに欠けたノード・最初の遮断箇所・経路、禁止なのに出たノード、READYなら選択ownerとafter。HOLDは正常な診断JSON。既存出力パスは上書き拒否。

対象はGodot 4.8の単純なplain Node2D木、固定親子、ownerとローカルpositionのみ（実測用のIDメタデータ）。インスタンスシーン、継承シーン、Editable Children、内部ノード、実スクリプト、信号、共有リソース、独自プロパティ、グループ、rotation/scale、世界座標やロード時副作用、ノード削除、エディタ保存挙動、ゲーム動作やGPU表示、他Godot版は対象外。全例架空・オフライン。
