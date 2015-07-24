## 【概要】
このAPIはお店関連データの流し込み動作を提供します。

* リクエスト・レスポンスともに文字コードはUTF-8
* 入力はPOST
* レスポンスはJSON

## 【APIへのリクエスト先URLについて】

### ■リクエスト先URL
```
テストサーバー
→お待ち下さい

本サーバー
→お待ち下さい

```
## 【リクエスト時のPOST送信データについて】

リクエスト時にPOST送信にてパラメーターを付加する事でそれぞれのデータが流し込まれ、店情報の登録が完了します。以下に店関連情報毎のPOST送信例を記載し、それぞれのキーの説明を明記しています。

```PHP
POSTデータ例
----------
$post_data = array(
  'shop_id' => 1234, //店ID
  'url_name' => 'aaa', //店ページURL
  'shop_name' => 'AAA', //店舗名
  'shop_name_search' => 'トリプルエー エーエーエー えーえーえー えいえいえい', //店舗名検索用 半角スペース区切りで複数可能


  'shop_level' => 1, //店レベル  (0～10 数値が大きいほど店検索結果で上位表示されます。 )
  'state' => 1, //公開状態  (0:下書き 1:公開  2:公開停止)
  'gyousyu_id'=> 30,//業種ID ※業種マスタ参照
  'gyousyu_category_id'=> 20,//業種カテゴリID ※業種マスタ/業種カテゴリマスタ参照
  'area_from_id'=> 10,//エリアID ※エリアマスタ参照
  'min_price' => 10000,　//最低料金
  'update_date' => '2015/04/01 00:00:00',//更新日
  'create_date' => '2015/04/01 00:00:00',//作成日
  'publish_date' =>  '2015/04/01 00:00:00',//公開日
  'national_id' => 10,//国タイプID（日本：10　アジア系:20　欧州系：30）
  'free' => 0,//無料店フラグ(0:有料　1：無料)
  'service' => '(10),(20),(30)',//こだわりマスタ参照。括弧ありカンマ区切り


//====以降は存在する項目だけ送信してください。登録がない場合は規定値で設定されます====

  'shop_name_kana' => 'トリプルエー', //店舗名読みを表示させたい場合
  'shop_name_seo' => 'トリプルエー', //店舗名タイトル（SEO用）※設定されるとこちらがタイトルタグに使われます
  'email' => '(aaa@bbbb),(cccc@dddd),(eeee@ffff)',//写真やメルマガを投稿できるメールアドレスを3つまで設定できます。括弧ありカンマ区切り

  'tel1' => '0120-458-8789',//電話番号1
  'tel1_note' => 'フリーダイヤル',//電話番号1の備考
  'tel2' => '090-458-8789',//電話番号2
  'tel2_note' => '携帯電話',//電話番号2の備考
  'tel3' => '03-0458-8789',//電話番号3
  'tel3_note' => '予約専用',//電話番号3の備考

  'gyousyu_note' => '人妻30代専門ヘルス',//業種表示を変更させたい場合

  'p_ticket' => 1, //PC・SPクーポン(あり:1 / なし:0)
  'm_ticket' => 1,//MBクーポン(あり:1 / なし:0)
  
  'message' => '名古屋最大級！素敵な美女たちに溺れてみませんか?',//キャッチコピー
  'mobile_message' => '素敵な美女たちに溺れてみませんか?',//携帯用キャッチコピー
  'business_hours' => '11:00～21:00　(受付10:00～)',//営業時間
  'holiday' => '年中無休',//定休日

  'official_url_pc_title1' => 'オフィシャルHP', //オフィシャルHP1表示(PC)
  'official_url_pc1' => 'http://www.test.com/', //オフィシャルHP1URL(PC)
  'official_url_pc_title2' => 'オフィシャルHP',
  'official_url_pc2' => 'http://www.test.com/',
  'official_url_pc_title3' => 'オフィシャルHP',
  'official_url_pc3' => 'http://www.test.com/',
  'official_url_mobile_title1' => '【ｵﾌｨｼｬﾙHP】' //オフィシャルHP1表示(MB)
  'official_url_mobile1' => 'http://www.test.com/', //オフィシャルHP1URL(MB)
  'official_url_mobile_title2' => '【ｵﾌｨｼｬﾙHP】',
  'official_url_mobile2' => 'http://www.test.com/',
  'official_url_mobile_title3' => '【ｵﾌｨｼｬﾙHP】',
  'official_url_mobile3' => 'http://www.test.com/',
  'official_url_sp_title1' => 'オフィシャルHP', //オフィシャルHP1表示(SP)
  'official_url_sp1' => 'http://www.test.com/', //オフィシャルHP1URL(SP)
  'official_url_sp_title2' => 'オフィシャルHP',
  'official_url_sp2' => 'http://www.test.com/',
  'official_url_sp_title3' => 'オフィシャルHP',
  'official_url_sp3' => 'http://www.test.com/',
  'official_mail' => 'aaa1@bbbb',
  'official_mail2' => 'aaa2@bbbb',
  'official_mail3' => 'aaa3@bbbb',

  'report_police_station' => '愛知県公安委員会'//届出警察署
  'report_acceptance_date' => '平成26年2月18日'//届出日
  'report_acceptance_number' => '54200510078' //届出番号

  //■機能制限にかかわる項目
  'max_gals_cnt' => 100, //女の子登録上限
  'max_imasugu_cnt' => 10, //今すぐ遊べる女の子上限/30分
  'max_discount_cnt' => 1, //ハッピーアワー上限/日
  'gals' => 1, //女の子機能(あり:1 / なし:0)
  'gals_diary' => 1, //日記機能(あり:1 / なし:0)
  'gals_workinfo' => 1, //出勤情報機能(あり:1 / なし:0)
  'gals_photo' => 1, //女の子プロフ写真更新機能(あり:1 / なし:0)
  'contrib_movie' => 1, //投稿動画機能(あり:1 / なし:0)
  'realtime' => 1, //リアルタイム速報機能(あり:1 / なし:0)
  'mailmag' => 1, //メルマガ機能(あり:1 / なし:0)
  'point' => 1, //ポイント機能(あり:1 / なし:0)

  //■店舗型業種のみ
  'location' => '名古屋市中区栄2丁目4-5 チサンマンション広小路B棟810', //住所
  'access' => '地下鉄東山線伏見駅4番出口から東（栄方面）へ徒歩5分', //アクセス方法
  'map' => 1, //地図表示有無(あり:1 / なし:0)
  'map_pc' => 'http://local.google.co.jp/local?q=%E5%...',　//GoogleMapのURL
  'latitude' => '35.408963', //緯度
  'longitude' => '136.752448', //経度


  //■デリヘル業種のみ
　'area_to' => '(10),(20),(30)' //派遣先マスタIDを複数設定。括弧ありカンマ区切り　
  'area_dispatch' => '名古屋発→名古屋市内',//派遣先を文字データで表示させる場合に登録します。
  //派遣先検索情報 派遣先エリアマスタを参照
  'area_to' => array(
    0 => array(
      'area_id' => 10, 
      'price' => 0,
    ),
    1 => array(
      'area_id' => 20, 
      'price' => 2000,
    ),
    //略
  ),

　'checkitup' => '※htmlで記述します',  //
　'shop_data_text' => '『名駅エリアNo.1宣言』今名古屋でイチオシの注目店です!!目を高級感溢れる清潔で綺麗な店内はまさにデザイナーズヘルス♪',  //ショップデータのテキストです
　'logo_pc' => 'http://image1.fuzoku-db.jp/23/4623/misc/other/5093668a02bf3d4c1de06485.jpg', //PCロゴ画像URL
　'logo_mb' => 'http://image1.fuzoku-db.jp/23/4623/misc/other/4f4de3480164a6bc465f9bc6.jpg', //携帯ロゴ画像URL
　'logo_sp' => 'http://image1.fuzoku-db.jp/23/4623/misc/other/4f4de3480164a6bc465f9bc6.jpg', //スマホロゴ画像URL


　'price_xml' => '※記述方法は別途→※1' //
　'coupon_xml' => '※記述方法は別途→※2' //
　'use_coupon_pc' => 1 //PC・SPクーポン表示（PC）
　'use_coupon_mb' => 1 //携帯クーポン表示（MB）

　'mobile_menu' => '【<a href="./i/06cos.html">ｺｽﾁｭｰﾑ一覧</a>】' //携帯版用の追加メニューです。htmlファイルをFTPアップロードしてリンクさせたりします

//外部サイトの姉妹店
　'simai_url' => '※記述方法は別途→※3' 
);
```