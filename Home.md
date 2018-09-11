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