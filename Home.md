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