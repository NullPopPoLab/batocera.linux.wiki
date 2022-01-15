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

### テーマ別 

ブランチ元と差分とる趣旨  
(*) はNullPopPoCustom反映済  

- _Bezelfree(*): 初期設定でベゼルoff
  - 画面が狭くなる邪魔な機能だし、毎度手動で設定するのめんどい
- _ConfigInitializer: 未設定時の規定値と初期設定値を区別
  - 初期設定後も未設定扱いされる問題の対策
  - 現状無用
- _CreateRetroarchInputsDirectory(*): 不足ディレクトリ補完
  - RetroArchでコントローラ別設定が保存できない問題対策
- _EditCoreList(*): コア再編
  - 16ボタン操作対応で不適な既定コアは変更
- _EditGenres(*): ジャンル再編
  - 大カテ~小カテの関係性を明瞭に
  - 日本のゲームにも適応させる
  - 複数選択できるということで属性定義も追加
- _EditHotKeys(*): ホットキー再編
  - 16ボタンコントローラでの操作に特化
  - よく使うものを最選定
- _EditMenu(*): メニュー再編
  - よく使うものを最上部または最下部にまとめる方針で
- _For2DiskDrives: 2ディスクドライブ対応
  - オールドPC系コアで2ドライブ両方のディスク入れ替えに対応したい
  - ディスク選択は1系統のままで、Eject切替だけを2系統に増やす方針
- _For16Buttons(*): 16ボタン対応
  - せっかくMD,SS,N64とか対応してるんだから表面右にちゃんと6ボタン載ってるゲームコントローラ使いたい
- _MaxPlayersRealistically(*): 最大プレイヤー数初期値をほどほどに抑える
  - プレイヤー16人並列操作とかそんなゲームないわけで余計な処理削減あるのみ
- _RealAspectRatio(*): 実機に忠実な画面縦横比とする
- _RedefineWSControlling(*): WS実機のボタン位置関係を考慮したアサイン変更
  - これは16ボタン化するまでもないので別対応
- _SortOutBIOS(*): BIOS置き場整理
  - ごちゃついたBIOSファイル群を機種毎にディレクトリ分け
- _TimezoneBeUTC(*): タイムゾーンはUTCにしようｚ
- _UnifyNDSControlling(*): NDSコアのボタンアサイン統一

- \_\_Issue_*: 問題調査用
- \_\_KB_*: ちょっとした情報提示用
- \_\_Test_*: テスト用

## Changed

### Tag: NullPopPoCustom220114

- _Bezelfree
  - core: batocera.conf 初期設定のみ
- _ConfigInitializer
  - emulationstation: SystemConf ロード後に未設定の初期設定を書き込む
- _CreateRetroarchInputsDirectory
  - retroarch: autoconf セーブ前に足りないディレクトリ補完
- _EditCoreList
  - n64既定コアを libretro/mupen64plus-next に変更
- _EditGenres
  - 日本語ジャンル名対応
  - 階層関係怪しげなやつ勝手に修正 (互換性なしというか無理)
  - 英語名が定義されてないやつ勝手に補完 (互換性ないけどこれ自体不具合なので)
  - [勝手にジャンル追加](https://github.com/NullPopPoLab/batocera.linux/wiki/%E3%82%B8%E3%83%A3%E3%83%B3%E3%83%AB)
- _EditHotKeys
  - AI Service,Shaderいらんぬ
  - Aは暴発しやすいので Menu→Reset に変更
  - LRはディスクコントロール用に空けとく
  - A→Menu に変更
  - R3→Screenshot に変更
  - B→Pause Toggle C→Frameadvance Z→Grab Mouse Toggle L3→Recording Toggle 設定
- _EditMenu
  - emulationstation:
    - Main MenuのKODIはQUITの前にどかす
  - retroarch:
    - QuickMenu:
      - Cheat は State系の前
      - Control は State系の次
      - その次に Screenshot,Recordingをもってくる
      - 最下方は Override,DiscControl,Restart,Close,Info とする
    - QuickManu/Controls:
      - Remap Save/Load は最下方
- _For16Buttons
  - emulationstation:
    - C,Zボタン追加 右からA→B→C X→Y→Zな想定
    - Menuボタン追加 一部コアでL2ボタンとごっちゃになってるの嫌なので独立定義想定
  - retroarch: C,Z,Menu,Opt ボタン定義追加(Optはretroarch単体での16ボタン対応の名残で、batoceraではHOTKEYで占有想定)
    - Opt要らないんだけど、ハードコードな箇所多くて外せない
    - 方向キー含めて16ボタン決め打ちになってたところ無理矢理20に増やしてる
    - input_driver.state は32bitに拡張
      - ただしアナログ入力値は16bitのまま+符号拡張
      - このためNetPlayなんかは公式と互換性なし
  - 3DO系コア
    - opera: A→C B→B C→A SELECT→X START→P L1→L R1→R を既定アサインとする
  - MD系コア
    - blastem,picodrive,genesisplusgx,genesisplusgx-wide: A→C B→B C→A X→Z Y→Y Z→X R1→MODE を既定アサインとする
    - genesisplusgx,genesisplusgx-wide: XE-1AP用アサイン
      - retroarchで何故か封印されてたA2,B2ボタンを蘇生
      - R1→A R2→B L1→C L2→D Z→E1 C→E2 X→A1 A→A2 を既定アサインとしてるけど、使ったことないから操作感とかよくわかんない
  - N64系コア
    - mupen64plus-next,parallel_n64: C→A Z→B B→C下 Y→C左 A→C右 X→C上 L→L R→R L2→Z R2→R を既定アサインとする
      - Rボタンが多重定義されているのはアナログ+ZR操作系とディジタル+LR操作系で使い分けるため
    - 非retroarchのmupen64系も同様だが、多重定義不可なので R2→R なし
  - PCE系コア
    - pce,pce-fast: A→I B→II C→III X→VI Y→V Z→IV を既定アサインとする
    - pce,pce-fast: 2ボタン/6ボタン切り替えはMenuボタンを既定アサインとする
  - SS系コア
    - beetle-saturn,kronos,yabasanshiro: A→C B→B C→A X→Z Y→Y Z→X L1→L R1→R を既定アサインとする
  - VB系コア
    - vb: A→R右 B→R下 C→A X→R上 Y→R左 Z→B を既定アサインとする
- _MaxPlayersRealistically
  - retroarch: 既定6で(ガーディアンヒーローズ想定)
- _RealAspectRatio
  - core: batocera.conf 初期設定のみ
- _RedefineWSControlling
  - beetle-wswan: 横持ちでは 上→X1 右→X2 下→X3 左→X4 R2→Y1 R1→Y2 L1→Y3 L2→Y4 A→A B→B を既定アサインとする
  - beetle-wswan: 縦持ちでは Y→X1 X→X2 A→X3 B→X4 左→Y1 上→Y2 右→Y3 下→Y4 R2→A R1→B を既定アサインとする
- _SortOutBIOS
  - 3DO系BIOSは bios/3do/ に置く
  - DC系BIOSは bios/dreamcast/ に置く
    - 現状、実際に読んでるコアなさげ
  - FC系BIOSは bios/nes/ に置く
  - GB,GBA系BIOSは bios/gbx/ に置く
    - 類推対応で動作確認してない(なくても動作可)
  - MCD系BIOSは bios/segacd/ に置く
  - NDS系BIOSは bios/nds/ に置く
    - 類推対応で動作確認してない(なくても動作可)
  - PCE系BIOSは bios/pcengine/ に置く
  - PS1系BIOSは bios/psx/ に置く
  - PS2系BIOSは bios/ps2/ に置く
  - PS3系BIOSは bios/ps3/ に置く
    - 類推対応で動作確認してない(未所持)
  - SFC系BIOSは bios/snes/ に置く
    - 類推対応で動作確認してない(未所持)
  - SS系BIOSは bios/saturn/ に置く
- _TimezoneBeUTC
  - core: batocera.conf 初期設定のみ
- _UnifyNDSControlling
  - desmume: ボタンアサインをmelondsに合わせる

## Problem

### ハングアップ箇所

- MetaDataのDescriptionに何か記入されている状態でDescription編集に入ると100%発生
  - こんなとこいぢった覚えないので派生元更新すれば治ると信じたい(のが一区切りつけた理由)

### 追加ボタンアイコン

batocera-emulationstation/resources/help/button_c.svg とか。  
文字入れてるはずなのに枠しか出てこない理由がよくわかんない。  

あと、アサイン一覧でアイコンがズレてる。  
本家RetroArchでは直せた問題だけど、Batoceraではなんか違うらしい。  

### 404の罠

以前、パッケージのソース拾いにいくところで
ERROR 404: Not Found.
とか出てハマるケース。  
そもそも外部リポジトリの状態を当てにするのが間違ってるわけで  
必要なソースは自分のところに確保&要らないのは除去といった措置はわりと急務な模様。  

## ToDo 

- NDS系
  - アナログスティックでのタッチパネル操作スピード調整

- ホットキー再編
  - 2FDD機は R1でもう片方のEjectに対応したい

- ディレクトリ構成
  - gamelist.xmlと付随ファイル群をromsから追い出したい
    - infoとか作ってその直下に機種別のxml置くのが理想的
    - 付随ファイルのディレクトリもinfoに並べてよさげ
  - ゲーム中にスクショ撮ってmetaに載せようとしたらスクショ置き場まで遠い問題の対策
    - 常にスクショ置き場から開始でよさそな

- 設定類
  - グローバル→機種別→コア別→ゲーム別 の任意階層で特殊化に対応したい

- ペリフェラル入出力をコアから分離
  - zip,7z,chd,m3uなど各コア内から切り離して共通機能化
  - というかROMイメージ渡すインタフェイスから共通化要る
    - …と思ってたら、emulationstationの先はpython挟むようで厄介な

- PC系のディスク関連
  - FDD2基に対するディスク交換に完全対応したい

- msx*
  - 元のBlueMSXにいろいろ入ってるマシン定義から選びたい
  - ROM2スロットに対応したい
  - ROMゲームでもユーザディスク対応したい

- windows
  - 複数起動手段の設定,選択に対応したい
  - これもディスクセット定義要るよね
  - 起動失敗して落ちる原因調査のための機能ほしい

- easyrpg
  - 日本語ファイル名でリソースロード失敗する問題に対処したい

### 破壊的願望

- MSX系のホームメニューで1,2,2+,tRを分ける意味ないよね
  - tRだけなんか挙動変で、2+に置いてマシン選択すれば動くとか
  - ただしゲーム毎のマシン選択は要る
- mameとかどーでもいーしビルドくっそ重いからいっそのこと外しちゃいたいなぁ
  - 初期ビルド済で安定さえしてれば害ないし下手にいぢるとまた壊れるから躊躇
- KODIの存在意義が謎なので、外していいか検討の余地
- 全体的に超複雑で手を入れにくいからいっそのこと完全にバラして基礎設計からやりなおす構想がないわけでもなさげ
