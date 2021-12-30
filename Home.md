# Batocera Linux NullPopPo Custom

[Batocera Linux](https://batocera.org/) の個人的不満箇所を改善するのが目的。
あくまで個人的ということで、リリースとか本家にプルリクとかしないよ。

自前でビルドしたい人は
[先人の獣道](https://github.com/NullPopPoLab/batocera.linux/wiki/%E8%87%AA%E5%89%8D%E3%83%93%E3%83%AB%E3%83%89%E6%89%8B%E9%A0%86)
を辿ると少しは楽かもしれない。
ただし、フルビルドにン十時間の世界なので覚悟よろし。

## Branches

- origin: 元ソース追跡用
- OfficialWIP*: 公式WIP相当 (サフィクスは日付)
- MyCustom: マイカスタム版
- \_\_Issue_*: 問題調査用
- \_\_KB_*: ちょっとした情報提示用
- \_\_Test_*: テスト用

### テーマ別 

ブランチ元と差分とる趣旨

- _Bezelfree: 初期設定でベゼルoff
  - になってない。
- _CreateRetroarchInputsDirectory: RetroArchでコントローラ別設定が保存できない問題対策
- _For16Buttons: 16ボタン対応
  - せっかくMD,SS,N64とか対応してるのに表面右にちゃんと6ボタン載ってるゲームコントローラが使えないとは困ったもんだ
    - とりあえずXinputでデファクト退化させたMicrosoftが悪い
  - C,Z,Menuボタン追加
    - RetroArchでアサイン対応
      - ただしまだ認識されないケースがある模様
  - 設定反映のためビルド前に output/\*/build/batocera-configgen-\* 要削除
- _MaxPlayersRealistically: 最大プレイヤー数初期値をほどほどに抑える
  - 設定反映のためビルド前に output/\*/build/batocera-configgen-\* 要削除
  - RetroArch: 6設定(ガーディアンヒーローズ想定)

### 放棄

- Official32: 公式Batocera32相当 (ビルド通らなくなったので没)

## Changed

- _For16Buttons
  - emulationstation: C,Z,Menu ボタン定義追加
  - retroarch: C,Z,Menu,Opt ボタン定義追加(Optはretroarch単体での16ボタン対応の名残)
    - Opt要らないんだけど、ハードコードな箇所多くて外せない
    - 方向キー含めて16ボタン決め打ちになってたところ無理矢理20に増やしてる
      - input_driver.state は32bitに拡張
        - ただしアナログ入力値は16bitのまま+符号拡張

## Problem

### 追加ボタンアイコン

batocera-emulationstation/resources/help/button_c.svg とか。
文字入れてるはずなのに枠しか出てこない理由がよくわかんない。

### 404の罠

以前、パッケージのソース拾いにいくところで
ERROR 404: Not Found.
とか出てハマるケース。
そもそも外部リポジトリの状態を当てにするのが間違ってるわけで
必要なソースは自分のところに確保&要らないのは除去といった措置はわりと急務な模様。

## ToDo 

- 16ボタン対応
  - autoconf側が未アサインのままだとremap側だけ設定しても動作しないらしい
  - MDでは A→C B→B C→A X→Z Y→Y Z→X R1→MODE を既定アサインとする
    - 重複定義可能なコアでは SELECT→MODE も既定アサインとする
  - SSでは A→C B→B C→A X→Z Y→Y Z→X L1→L R1→R を既定アサインとする
  - N64では A→C右 B→C下 C→A X→C上 Y→C左 Z→B L1→L R1→R R2→Z を既定アサインとする
  - FC,GB,GBAでは A→A B→B を既定アサインとする
    - 重複定義可能なコアでは C→START Z→SELECT も既定アサインとする
  - SMS,GGもFC同様のアサインで
  - PCEはちと考えどころだが、大部分は2ボタン仕様なのでFC同様のアサインでよさげ
  - NGもちと考えどころだが、 A→D B→B X→C Y→D を既定アサインとする
    - 重複定義可能なコアでは C→C Z→D も既定アサインとする
    - でもできれば C→A X→D Y→C Z→B なアサインセットも欲しいなぁ
  - その他、各コアでの追加対応を要する

- メニュー類再編
  - よく使うものを最上方または最下方に集めたい

- ペリフェラル入出力をコアから分離
  - zip,7z,chd,m3uなど各コア内から切り離して共通機能化
  - というかROMイメージ渡すインタフェイスから共通化要る

- PC系のディスク関連
  - FDD2基に対するディスク交換に完全対応したい

- PC系のキーボードアサイン
  - システム毎/ゲーム毎双方で定義したい

- msx*
  - 元のBlueMSXにいろいろ入ってるマシン定義から選びたい
  - ROM2スロットに対応したい
  - ROMゲームでもユーザディスク対応したい

- windows
  - 複数の起動手段に対応したい
  - これもディスクセット定義要るよね
  - 起動失敗して落ちる原因調査のための機能ほしい

- easyrpg
  - 日本語ファイル名でリソースロード失敗する問題に対処したい

### 破壊的願望

- MSX系のホームメニューで1,2,2+,tRを分ける意味ないよね
  - ただしゲーム毎のマシン選択は要る
- mameとかどーでもいーしビルドくっそ重いからいっそのこと外しちゃいたいなぁ
  - 初期ビルド済で安定さえしてれば害ないし下手にいぢるとまた壊れるから躊躇
- KODIの存在意義が謎なので、外していいか検討の余地
