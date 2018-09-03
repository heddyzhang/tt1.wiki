http://www.javased.com/index.php?source_dir=ipdburt/iddb-core/src/main/java/iddb/core/util/TemplateManager.java
https://www.programcreek.com/java-api-examples/?code=rpgmakervx/slardar/slardar-master/src/main/java/org/easyarch/slardar/parser/TemplateParser.java#
https://www.concretepage.com/freemarker/freemarker-configuration-with-classtemplateloader-example

	public void execute() throws Exception {

        Map<String, Object> map = new HashMap<>();
        map.put("pmName", "NaMo");
        map.put("country", "India");

        System.out.println(getTemplate("001", map));
	}

	public  String getTemplate(String name,Map<String,Object> args) throws TemplateException, IOException {
		StringWriter out;

			Configuration cfg = new Configuration(Configuration.VERSION_2_3_23);
			ClassTemplateLoader loader = new ClassTemplateLoader(
					this.getClass(), "/ftl");
			cfg.setTemplateLoader(loader);
			cfg.setDefaultEncoding("UTF-8");
			//cfg.setTemplateExceptionHandler(TemplateExceptionHandler.RETHROW_HANDLER);

			  out = new StringWriter();
			  Template template;
			  template=cfg.getTemplate(name + ".ftl");
			  template.process(args,out);

		  return out.toString();
		}


			List<OrderInfoHeadDto> fileList = new ArrayList<OrderInfoHeadDto>();
			List<OrderInfoDetailDto> detailList = null;
			OrderInfoHeadDto file = null;

			Map<String, Object> map = new HashMap<>();
			map.put("pmName", "NaMo");
			map.put("country", "India");

			// ファイルの明細情報を作成
			detailList = new ArrayList<OrderInfoDetailDto>();
			detailList.add(new OrderInfoDetailDto(1,"1","1","1"));
			detailList.add(new OrderInfoDetailDto(1,"2","2","2"));
			detailList.add(new OrderInfoDetailDto(1,"3","3","3"));;

			// ファイル情報を作成
			file  = new OrderInfoHeadDto(1,"filename1",1,1,1);
			file.setDetailList(detailList);
			// ファイルリストに追加
			fileList.add(file);


			detailList = new ArrayList<OrderInfoDetailDto>();
			detailList.add(new OrderInfoDetailDto(1,"4","4","4"));
			detailList.add(new OrderInfoDetailDto(1,"5","5","5"));
			file  = new OrderInfoHeadDto(1,"filename1",1,1,1);
			file.setDetailList(detailList);
			fileList.add(file);

			map.put("fileList", fileList);

			System.out.println(getTemplate("template", map));


ああああああああああ<#if fileList ??>SIZE:${fileList?size}</#if>
<#list fileList as file>
ファイル名：${file.fileName}(receivedFileID: ${file.fileName})
処理件数：${file.dataCount} 成功件数：${file.procCount}
---------------------------------------------------------------------------------------
<#list file.detailList as detail>
 ${detail?index+1} 行目  orderNO: ${detail.orderNO} itemCode:${detail.itemCode}
</#list>

</#list>