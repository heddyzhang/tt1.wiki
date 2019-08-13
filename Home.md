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

  MPのデータ取り込みに関する仕様について教えてください。
プロジェクト管理組織を変更したい場合ですが、MP上の変更可能項目（リストから選択）に
なっていますが、これを変えるだけで大丈夫でしょうか。
そのOPPのステータス（PJ登録前、後、契約締結後）によって、どこまで変更をお願いする
必要があるのかを確認させてください。 
 select * from proj_org_list where TO_CHAR(START_DATE,YYYYMMDD) = '20190601'

https://o7planning.org/en/10295/importing-and-exporting-oracle-database
EXPDP test/pass@orcl DIRECTORY=dp_dir DUMPFILE=dmp_table.dmp 
　LOGFILE=exp.log TABLES=test.emp