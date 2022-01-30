# Batocera Linux NullPopPo Custom

[Batocera Linux](https://batocera.org/) の個人的不満箇所を改善して理想形を追求するのが目的。  
差分とりやすいブランチ構成にしてあるので、各自で欲しいとこだけdiffってもってくのもあり。  

あくまで個人的ということで、リリースとか本家にプルリクとかしないよ。  
(7z圧縮で2GBあるので手に負えないのでありました)  

自前でビルドしたい人は
[先人の獣道](https://github.com/NullPopPoLab/batocera.linux/wiki/%E8%87%AA%E5%89%8D%E3%83%93%E3%83%AB%E3%83%89%E6%89%8B%E9%A0%86)
を辿ると少しは楽かもしれない。  
ただし、フルビルドにン十時間の世界なので覚悟よろし。  

## Branches

- master: 公式ソース追跡用 (だから単純にgit cloneだけでは公式WIPでしかないよ)
- BatoceraWIP*: 公式WIP相当 (サフィクスは日付)
  - BatoceraWIP*Patching: 公式patch適用済状態
- NullPopPoCustom: マイカスタム版 (こっちが本題だよ)
  - さらに、一区切りついたところで日付でサフィクス付けてタグ打ち
- NullPopPoCustomWIP: マイカスタム版の作業中状態

### テーマ別 

ブランチ元と差分とる趣旨  
詳細は[変更箇所](https://github.com/NullPopPoLab/batocera.linux/wiki/%E5%A4%89%E6%9B%B4%E7%AE%87%E6%89%80)で  

### NullPopPoCustom反映済  

- _AdditionalKeys: オールドPC系コアで未アサインのキーを使えるようにキーコード追加定義
- _AddRetroKeyboard: オールドPC系コアでコントローラからRetroKeyboardにアサインできるようにしとく
- _AdvancedM3U: [m3u機能強化](https://github.com/NullPopPoLab/batocera.linux/wiki/Advanced-M3U)
- _Bezelfree: 初期設定でベゼルoff
  - 画面が狭くなる邪魔な機能だし、毎度手動で設定するのめんどい
- _CreateRetroarchInputsDirectory: 不足ディレクトリ補完
  - RetroArchでコントローラ別設定が保存できない問題対策
- _EditCoreList: コア再編
  - 16ボタン操作対応で不適な既定コアは変更
- _EditGenres: ジャンル再編
  - 大カテ~小カテの関係性を明瞭に
  - 日本のゲームにも適応させる
  - 複数選択できるということで属性定義も追加
- _EditHotKeys: ホットキー再編
  - 16ボタンコントローラでの操作に特化
  - よく使うものを最選定
- _EditMenu: メニュー再編
  - よく使うものを最上部または最下部にまとめる方針で
- _For2DiskDrives: 2ディスクドライブ対応
  - オールドPC系コアで2ドライブ両方のディスク入れ替えに対応
  - ディスク選択は1系統のままで、Eject切替だけを2系統に増やす
  - ついでにディスクイメージファイル関連の機能整備
- _For16Buttons: 16ボタン対応
  - せっかくMD,SS,N64とか対応してるんだから表面右にちゃんと6ボタン載ってるゲームコントローラ使いたい
- _MaxPlayersRealistically: 最大プレイヤー数初期値をほどほどに抑える
  - プレイヤー16人並列操作とかそんなゲームないわけで余計な処理削減あるのみ
- _MetaImageDirectory: Meta用ファイルの格納場所を scraper/ にまとめる
  - ついでにMetaData編集での選択開始位置は screenshots/ に固定
- _MSXMoreMachines: BlueMSXで各国の本体を選択できるようにしとく
  - BlueMSXには機種別の定義が用意されているが、全部入れるとメニュー壊れる模様
- _RealAspectRatio: 実機に忠実な画面縦横比とする
- _RedefineWSControlling: WS実機のボタン位置関係を考慮したアサイン変更
  - これは16ボタン化するまでもないので別対応
- _SortOutBIOS: BIOS置き場整理
  - ごちゃついたBIOSファイル群を機種毎にディレクトリ分け
- _SupportM3U: M3U未対応コアに追加
- _TimezoneBeUTC: タイムゾーンはUTCにしようｚ
- _UngroupMSX: MSXの世代別サブメニュー廃止
  - ついでにturboRでm3u使えないバグ修正しとく
- _UnifyDiskControlling: コントローラでのディスク操作共通化
- _UnifyNDSControlling: NDSコアのボタンアサイン統一

### 没。

- _ConfigInitializer: 未設定時の規定値と初期設定値を区別
  - 初期設定後も未設定扱いされる問題の対策
  - 現状無用
- _UnifyNESControlling: FC系コアのディスク操作ボタンをHotKeyのCD操作に寄せる
  - _UnifyDiskControlling できたのでこっちもういらない

### その他

- \_\_Issue_*: 問題調査用
- \_\_KB_*: ちょっとした情報提示用
- \_\_Test_*: テスト用

## Problem

### オールドPCのキー操作

コントローラのアサイン通りに押されてないとか  
aキー押したらF2が同時に反応したりとか  
F2キー押したら時計が出てきたりとか  
いろいろ怪しげ。  
とりあえず、キーボード操作のホットキー類は一旦全部まっさらにする必要ありそう。  

### 追加ボタンアイコン

batocera-emulationstation/resources/help/button_c.svg とか。  
文字入れてるはずなのに枠しか出てこない理由がよくわかんない。  

あと、RetroarchのQuickMenu/Controlsでアイコンがズレてる。  
本家RetroArchでは直せた問題だけど、Batoceraではなんか違うらしい。  

### 有線LAN接続認識しない問題

本家にもある問題。  
ケーブル一旦抜いて再接続すればたぶんいける。  

### 404の罠

以前、パッケージのソース拾いにいくところで
ERROR 404: Not Found.
とか出てて、URLの先を見にいってみたら削除されててハマた。  
そもそも外部リポジトリの状態を当てにするのが間違ってるわけで  
必要なソースは自分のところに確保&要らないのは除去といった措置はわりと急務な模様。  

## ToDo 

- NDS系
  - アナログスティックでのタッチパネル操作スピード調整

- ディレクトリ構成
  - gamelist.xmlと付随ファイル群をromsから追い出したい
    - infoとか作ってその直下に機種別のxml置くのが理想的
    - 付随ファイルのディレクトリもinfoに並べてよさげ
    - このxml自体は取り込んだら要らなくなるものなので、比較的どうでもいいかもしんない
  - ゲーム中にスクショ撮ってmetaに載せようとしたらスクショ置き場まで遠い問題の対策
    - 常にスクショ置き場から開始でよさそな
  - Metaに取り込んだ画像類は所定の場所に所定の名前で置いときたい

- ペリフェラル入出力をコアから分離 (現仕様的に無理ぽ)
  - zip,7z,chd,m3uなど各コア内から切り離して共通機能化
  - というかROMイメージ渡すインタフェイスから共通化要る

- オールドPC系のキーアサイン
  - RetroKeyboardでアサイン利くけど、毎回全設定めんどいから規定値決めときたいなぁ

- SS系コア
  - 可能なら拡張メモリ載せたい
    - ちゃんと認識されるケースもあるような

- windows
  - 複数起動手段の設定,選択に対応したい
  - これもディスクセット定義要るよね
  - 起動失敗して落ちる原因調査のための機能ほしい

- easyrpg
  - 日本語ファイル名でリソースロード失敗する問題に対処したい

### 破壊的願望

- mameとかどーでもいーしビルドくっそ重いからいっそのこと外しちゃいたいなぁ
  - 初期ビルド済で安定さえしてれば害ないし下手にいぢるとまた壊れるから躊躇
- KODIの存在意義が謎なので、外していいか検討の余地
- 全体的に超複雑で手を入れにくいからいっそのこと完全にバラして基礎設計からやりなおす構想がないわけでもなさげ
