https://www.roncoo.com/article/detail/124661
https://www.roncoo.com/course/view/e4189c9db6474745b5e578983cddd112
https://blog.csdn.net/gwd1154978352/article/details/76087436
https://blog.csdn.net/fhx007/article/details/7902040


<#if fileList ??>SIZE:${fileList?size}</#if>

<#list fileList as file>
ファイル名：${file.fileName}(receivedFileID: ${file.fileName})
---------------------------------------------------------------------------------------
<#list detailList as detail>
<#if file.receivedFileID=detail.receivedFileID>
${detail?index+1} 行目  orderNO: ${detail.orderNO} itemCode:${detail.itemCode}
</#if>
</#list>
</#list>


<#list maps as m>
	${m.receivedFileID}
</#list>


			List<OrderInfoHeadDto> fileList = new ArrayList<OrderInfoHeadDto>();
			List<OrderInfoDetailDto> detailList = null;

			Map<String, Object> map = new HashMap<>();
			// ファイルの明細情報を作成
			detailList = new ArrayList<OrderInfoDetailDto>();
			detailList.add(new OrderInfoDetailDto(1,"2","2","2"));
			detailList.add(new OrderInfoDetailDto(1,"1","1","1"));
			detailList.add(new OrderInfoDetailDto(1,"3","3","3"));
			detailList.add(new OrderInfoDetailDto(2,"5","5","5"));
			detailList.add(new OrderInfoDetailDto(2,"4","4","4"));

			fileList.add(new OrderInfoHeadDto(1,"filename1",1,1,1));
			fileList.add(new OrderInfoHeadDto(2,"filename2",1,1,1));

			map.put("fileList", fileList);
			map.put("detailList", detailList);

			HashMap<String, Object> root =  new HashMap<>();
			List<Map<String,Object>> list = new ArrayList<Map<String,Object>>();

			Map<String,Object> map1 = new HashMap<String,Object>();
			map1.put("receivedFileID", "1");

			Map<String,Object> map2 = new HashMap<String,Object>();
			map2.put("receivedFileID", "2");


			list.add(map1);
			list.add(map2);
			map.put("maps", list);
