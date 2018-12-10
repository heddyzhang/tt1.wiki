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
