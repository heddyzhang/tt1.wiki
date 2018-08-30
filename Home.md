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

        <maven.compiler.source>1.8</maven.compiler.source>
		<maven.compiler.target>1.8</maven.compiler.target>
		<dependency>
		    <groupId>com.oracle</groupId>
		    <artifactId>ojdbc</artifactId>
		    <version>14</version>
		    <scope>system</scope>
		    <systemPath>${basedir}/src/main/resources/lib/ojdbc14-10.2.0.2.jar</systemPath>
		</dependency>

					<!--ローカルJarをクラスパスに追加 -->
						<manifestEntries>
							<Class-Path>lib/ojdbc14</Class-Path>
						</manifestEntries>