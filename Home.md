https://www.roncoo.com/article/detail/124661
https://www.roncoo.com/course/view/e4189c9db6474745b5e578983cddd112
https://blog.csdn.net/gwd1154978352/article/details/76087436
https://blog.csdn.net/fhx007/article/details/7902040

C:\zhangtian\work\mydemo
/**
 * AC170_出納帳入力View
 * @author
 *
 */
@Data
@EqualsAndHashCode(callSuper=false)
public class ViwAC170M3 extends TblJournal {

	/** 仕訳日付 */
	private String journalDate;

	/** 借方勘定科目ID */
	private String drAcTitleId;

	/** 借方補助科目ID */
	private String drAcSubTitleId;

	/** 貸方勘定科目ID */
	private String crAcTitleId;

	/** 貸方補助科目ID */
	private String crAcSubTitleId;

}

@Select({
	"SELECT",
	"  j.journal_date",
	"  , d.dr_ac_title_id" ,
	"  , d.dr_ac_sub_title_id" ,
	"  , d.cr_ac_title_id" ,
	"  , d.cr_ac_sub_title_id" ,
	"FROM",
	"  tbl_journal j ",
	"  LEFT JOIN (",
	"    SELECT",
	"      dr_ac_title_id",
	"      , dr_ac_sub_title_id",
	"      , cr_ac_title_id",
	"      , cr_ac_sub_title_id",
	"    FROM",
	"      tbl_journal_detail d",
	"  ) d",
	"    ON j.fisical_year_cd = d.fisical_year_cd",
	"    AND j.journal_month = d.journal_month",
	"    AND j.journal_slip_type = d.journal_slip_type",
	"    AND j.journal_id = d.journal_id ",
	"WHERE",
	"  j.fisical_year_cd = #{fisicalYearCdJournal}",
	"  AND j.journal_slip_sts <> 1 ",
	"  AND (d.dr_ac_title_id IN (SELECT * FROM tbl_ac_title WHERE 1 = 1 )",
	"  OR d.cr_ac_title_id IN (SELECT * FROM tbl_ac_title WHERE 1 = 1 ))",
})
public List<ViwAC170M3> selectMTJournalList(@Param("fisicalYearCdJournal") Integer fisicalYear);

＊＊＊＊＊＊＊＊＊＊＊＊＊＊service
	/**
	 * 伝票入力部の項目相関チェック
	 * @param fisicalYearCd
	 * @param commonInputSlipDto
	 * @return
	 */
	public void checkInputSlip(Integer fisicalYearCd, CommonInputSlipDto commonInputSlipDto)
			throws AC180Exception, AC181Exception, AC190Exception {

		// 入金伝票の場合
		if (commonInputSlipDto.getJournalSlipType() == 10) {
			// 売掛伝票入力部の項目相関チェック（DB相関）
			ac180Service.checkInputSlip(fisicalYearCd, commonInputSlipDto);

		// 出金伝票の場合
		}else if (commonInputSlipDto.getJournalSlipType() == 20) {
			// 買掛伝票入力部の項目相関チェック（DB相関）
			ac181Service.checkInputSlip(fisicalYearCd, commonInputSlipDto);

		// 振替伝票の場合
		}else if (commonInputSlipDto.getJournalSlipType() == 30) {
			// 振替伝票入力部の項目相関チェック（DB相関）
			ac190Service.checkInputSlip(fisicalYearCd, commonInputSlipDto);
		}

	}

	/**
	 * DB結果を表示用の伝票一覧（見出表示）Dtoへ詰め替え
	 * @param viwAC170M1
	 * @return
	 */
	private List<AC170SlipHeaderDto> convSlipHeaderList(List<ViwAC170M1> viwAC170HeaderList,
			Integer fisicalYearCdJournal, Integer journalMonthFrom, Integer acTitleId,
			Integer acSubTitleId) {

		// 残高累計
		long SumBa0 = 0L;
		// DB結果を繰り返し
		for (ViwAC170M1 viwAC170M1 : viwAC170HeaderList) {

			// 前月繰越行を作成
			createSumBaDto(fisicalYearCdJournal, journalMonthFrom, acTitleId, acSubTitleId);

			// 伝票一覧（見出表示）Dtoを作成
			AC170SlipHeaderDto sliptHeaderDto = new AC170SlipHeaderDto();

			//-------------------------------------------
			// キー項目を設定
			//-------------------------------------------
			// 会計年度コード
			sliptHeaderDto.setFisicalYearCd(viwAC170M1.getFisicalYearCd());
			// 仕訳相対月
			sliptHeaderDto.setJournalMonth(viwAC170M1.getJournalMonth());
			// 仕訳伝票種別
			sliptHeaderDto.setJournalSlipType(viwAC170M1.getJournalSlipType());
			// 仕訳ID
			sliptHeaderDto.setJournalId(viwAC170M1.getJournalId());

			//-------------------------------------------
			// 画面表示用伝票一覧（見出表示）項目を編集
			//-------------------------------------------
			// 空列（件数）
			sliptHeaderDto.setKen(viwAC170M1.getDetailCnt() > 1 ? "複" : viwAC170M1.getDetailCnt().toString());

			// 日付（仕訳日付 yyyy/MM/dd形式）【スペース】決算）
			String journaDate = FormatUtil.dateToString(viwAC170M1.getJournalDate()) + " "
					+ convJournalMonth(viwAC170M1.getJournalMonth());
			// 仕訳ID（6桁で0埋め）
			String journalId = FormatUtil.zeroPadding(viwAC170M1.getJournalId().toString(), 6);
			// 日付/NO
			sliptHeaderDto.setDateNo(journaDate + "\n" + journalId);

			// 相手科目（借方勘定科目名称【改行】借方補助科目名称）
			sliptHeaderDto.setDrTitle(viwAC170M1.getDrAcTitleName()  + "\n"
					+ StringUtil.nonNull(viwAC170M1.getDrAcSubTitleName()));

			// 摘要（仕訳摘要）
			sliptHeaderDto.setSummary(viwAC170M1.getJournalSummary());

			// 消費税（消費税区分略称【改行】消費税率名称）
			sliptDetailDto.setTaxRate(StringUtil.nonNull(viwAC180M2.getConsumptionTaxShortname()) + "\n"
					+ StringUtil.nonNull(viwAC180M2.getTaxRateName()));

			// 入金
			long nyukinAmount = 0L;
			// 出金
			long syukinAmount = 0L;
			// 金額
			long journalAmount = viwAC170M1.getJournalAmount() == null ?
					0 : viwAC170M1.getJournalAmount();
			// 消費税額
			long journalTax = viwAC170M1.getJournalTax() == null ?
					0 : viwAC170M1.getJournalTax();
			// 消費税経理処理方法
			int taxMethod = tblFisicalYear.getBusinessTaxMethod();

			// 仕訳伝票種別が10の場合
			if (sliptDetailDto.getJournalSlipType = 10) {

				// 入金
				nyukinAmount = journalAmount;

				// 税込処理中の場合
				if (taxMethod == EcoConsumptionTax.INCLUDE.getValue()) {
					// 入金（金額【改行】（消費税額））
					sliptHeaderDto.setNyukin(FormatUtil.numberToMoney(nyukinAmount)+ "\n"
							+ "(" + FormatUtil.numberToMoney(journalTax) + ")");
				// 税抜処理中の場合
				}else {
					// 入金（金額【改行】消費税額）
					sliptHeaderDto.setNyukin(FormatUtil.numberToMoney(nyukinAmount) + "\n"
							+ FormatUtil.numberToMoney(journalTax));
				}
			}

			// // 仕訳伝票種別が20の場合
			if (sliptDetailDto.getJournalSlipType = 20) {
				// 出金
				syukinAmount = journalAmount;

				// 税込処理中の場合
				if (taxMethod == EcoConsumptionTax.INCLUDE.getValue()) {
					// 出金（金額【改行】（消費税額））
					sliptHeaderDto.setSyukin(FormatUtil.numberToMoney(journalAmount)+ "\n"
							+ "(" + FormatUtil.numberToMoney(journalTax) + ")");
				// 税抜処理中の場合
				}else {
					// 出金（金額【改行】消費税額）
					sliptHeaderDto.setSyukin(FormatUtil.numberToMoney(journalAmount) + "\n"
							+ FormatUtil.numberToMoney(journalTax));
				}

			}

			// 残高(1行上の残高 + 入金 - 出金)
			SumBa0 = SumBa0 + nyukinAmount - syukinAmount;
			sliptHeaderDto.setSyukin(FormatUtil.numberToMoney(SumBa0));

			// 証憑
			sliptHeaderDto.setVoucherLink(viwAC170M1.getVoucherId() == null ? "" : "○");

			slipHeaderDtoList.add(sliptHeaderDto);
		}


		return sliptHeaderDto;

	}

	/**
	 * 伝票状態を取得
	 * @param detailCnt
	 * @param journalSlipSts
	 * @return
	 */
	private String getSlipSts(Integer detailCnt, Integer journalSlipSts) {

		// 伝票（通帳表示）Dto.伝票状態が０：一般
		if (journalSlipSts == 0) {
			return "";
		}
		// 伝票（通帳表示）Dto.伝票状態が１：未確定
		if (journalSlipSts == 1) {
			return "▲";
		}
		// 伝票（通帳表示）Dto.伝票状態が８：確定
		if (journalSlipSts == 8) {
			return "";
		}

		// 二重可能性チェック
		if (checkRepeat()) {
			return "☓";
		}
		return "";
	}

	/*
	 * 二重可能性チェック
	 */
	private boolean checkRepeat() {

		// List<MT確定仕訳>の取得
		List<ViwAC170M3> viwAC170M3List = viwAC170Mapper.selectMTJournalList(fisicalYearCd, fisicalYearCdJournal,
				journalMonthFrom, journalMonthTo);
	}

	/**
	 * 伝票一覧（通帳表示、明細表示）の1行目「＜＜前月繰越＞＞」行を作成
	 * @param fisicalYearCdJournal
	 * @param journalMonthFrom
	 * @param acTitleId
	 * @param acSubTitleId
	 * @return
	 */
	private AC170SlipHeaderDto createSumBaDto(Integer fisicalYearCdJournal, Integer journalMonthFrom, Integer acTitleId,
				Integer acSubTitleId) {

		// 伝票一覧（見出表示）Dtoを作成
		AC170SlipHeaderDto sliptHeaderDto = new AC170SlipHeaderDto();
		// 残高
		long summaryBa = 0L;

		// 会計年度集約
		TblFisicalYearAmountSum tblFisicalYearAmountSum = tblFisicalYearAmountSumMapper.selectByPrimaryKey(
				fisicalYearCdJournal, -1, -1, -1, -1, updateAcTitleDto.getAcTitleId(), -1, 1);

		// 相手科目
		sliptHeaderDto.setDrTitle("＜＜前月繰越＞＞");

		if (journalMonthFrom = 1) {
			summaryBa += item.getAmountSumBa0();
		}
		if (journalMonthFrom = 2) {
			summaryBa15 += item.getAmountSumBa1();
		}
		if (journalMonthFrom = 3) {
			summaryBa15 += item.getAmountSumBa2();
		}
	}
