EmulationStationにはwebサーバ機能がありまして、  
SYSTEM SETTINGS/DEVELOPER/ENABLE PUBLIC WEB ACCESS  
をonにしてEmulationStationを再起動すると  
Batocera端末IPのポート1234からアクセスできます。  

(認証もないし脆弱性対策絶無なので絶っっっっっっ対インターネットに公開しちゃﾀﾞﾒﾀﾞﾖ)  

公式品ではゲームの起動と終了ぐらいしかできないですが、  
APIとしてはそれなりに機能揃ってまして、  
MetaDataの編集ぐらいはできるようになってます。  

それでこの度、そのMetaData編集を含めていろいろ実装してみました。  

## ゲームリスト
![home](https://user-images.githubusercontent.com/34468098/209464363-71813fe1-4ba0-4ec3-9cae-336c26830495.jpg)

Rating, Favorite, Hidden については、リストから直接変更できます。  
その他、  
- Detail ボタンでゲーム毎の詳細ページ
- Export ボタンで一覧のTSV書き出し
- Import ボタンで一覧(に対応するMetaData)のTSV取り込み

