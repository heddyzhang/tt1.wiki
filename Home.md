https://www.roncoo.com/article/detail/124661
https://www.roncoo.com/course/view/e4189c9db6474745b5e578983cddd112
https://blog.csdn.net/gwd1154978352/article/details/76087436
https://blog.csdn.net/fhx007/article/details/7902040

C:\zhangtian\work\mydemo
●Excel出力サンプル↓
登録者管理>>電離健診個人経歴/通知

管理番号：65-002890
受診票出力ボタン押下


●データ入力者サンプル
利用者ID（i070）


●ajaxサンプル
線量管理>>線量記録簿(e010)


●カレンダーサンプル
登録者管理>>登録状況リスト(d030)


●Excelフォーマットを置く場所↓
Traces\src\main\webapp\excel



●検索条件
KOSIN_CD
KOSIN_DATE


健康診断⇒T_KENSHIN
教育⇒T_KYOIKU
入所・退所⇒T_NYUTAI
日線量⇒T_HISENRYO
外部線量⇒T_GAIBU_SENRYO
内部線量⇒T_NAIBU_SENRYO

●氏名の取得元
T_CHUTO_KANRI（TRACES_IDをキー）

DB
10G
TRACESWEB
TRACESWEBDEV

●データ表示順
KOSIN_DATE DESC
KOSIN_CD ASC
TRACES_ID ASC


●マスタ
M_CODE（名称取得）
M_ETC（M_CODEから名称取得時に参照）

①メニュー追加位置
入力データチェックは、「システム制御処理(kシリーズ)」内に含めればよろしいでしょうか？
⇒OK。プログラムIDは『K040』


②画面：データ入力者
現在、ユーザIDから氏名を取得するajaxはシステム内にありませんが、ajaxで氏名を取得する処理は必要でしょうか？
（マスタメンテナンス->利用者IDで使用している、利用者検索子画面は呼ぶようにします）
⇒１０名分のIDを入力する。各入力欄の横にボタンを配置し利用者検索子画面を呼ぶ。


③改ページ
日線量以外の出力項目について、改ページ制御は必要でしょうか？
（ex.健康診断であれば、６レコードごとに改ページ？） 
⇒教育、入所退所、日線量、外部線量、内部線量は、帳票のヘッダ付き改ページ印刷設定を行う。
健康診断は、６レコード分を表示後、項目タイトルごとコピーして下に追加する。
日線量は人が変わるごとに改ページを行う。


④ファイル数
出力されるデータチェックリストは、出力項目ごとにファイルを分割するのでしょうか？
（ex.健診.xlsx、入退.xlsx、外部線量.xlsx）
それとも、１ファイル内に出力項目ごとにシートを生成でしょうか？
⇒１ファイル内に出力項目ごとにシートを生成。


⑤ファイル名
出力されるExcelファイルの名称はどのようにしますか？
『入力データチェックリスト出力_“出力日時(YYYYMMDDhh24miss)”.xlsx』
