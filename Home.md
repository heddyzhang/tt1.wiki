SELECT
  P.* 
FROM
  PROJECT_LIST P
  , EMP_LIST PO
  , PROJ_ORG_LIST PJORG
  , PRODUCT_ORG_LIST PRDORG 
WHERE
  P.PROJ_CODE = PJORG.PROJ_CODE 
  AND P.PROJ_OWNER_ID = PO.EMP_ID
  AND PJORG.START_DATE = ( 
    SELECT
      MAX(START_DATE) 
    FROM
      PROJ_ORG_LIST 
    WHERE
      PROJ_CODE = P.PROJ_CODE
  ) 
  AND PJORG.PROD_ORG_ID = PRDORG.ORG_ID 
  AND PRDORG.ORG_START_DATE = ( 
    SELECT
      MAX(ORG_START_DATE) 
    FROM
      PRODUCT_ORG_LIST 
    WHERE
      ORG_ID = PRD_ORG.ORG_ID
  )
  AND PRDORG.ORG_NAME_SHORT IN ('A_ERPMCLD','A_ERPSOL')
  AND P.ADMI = '関口'
  
UPDATE project_list 
SET
  admi = '前野' 
WHERE
  ADMI = '関口' 
  AND PROJ_CODE in (上記)

すみません、GPSS含めコンサル統合メニューのシステム仕様を知らないため、
"position_id"が7に設定されているとどういう状態になるのか分かりません。
ただ、確かにGPSSのマネージャ権限でメンバーの保有スキルを見ると、以下のように丁野さんは居ますね。
参考：GPSS：「高橋 甲 さんのメンバー保有スキル情報」画面から抜粋スクリーンショット


そのため、別方面から調べてみたところ、コンサル統合メニュー画面の「社員の権限を確認する > 社員一覧画面」から丁野さんを検索すると、
以下のように、丁野さんのコンサル統合メニューの利用権限がアドミさんと同様の権限(CADM)になっていました。
これは、丁野さんがGPSSにログインできないことと関係があるのでしょうか。
参考：「社員の権限を確認する > 社員一覧画面」から丁野さんを検索した結果スクリーンショット

また、基本的なことですが、テスト環境で確認しただけで本番環境で確認していない、ということが無いかもご教示頂ければ幸いです。 
 select * from proj_org_list where TO_CHAR(START_DATE,YYYYMMDD) = '20190601'

https://o7planning.org/en/10295/importing-and-exporting-oracle-database
EXPDP test/pass@orcl DIRECTORY=dp_dir DUMPFILE=dmp_table.dmp 
　LOGFILE=exp.log TABLES=test.emp