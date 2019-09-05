Spring Restful Service API (for version test-0.5)
--
>**listed**  
>>**listed/category**  
`Parameters` none.  
>>**listed/coordinates**  
`Parameters` type(optional), province(optional), city(optional).  
`Examples` [?type=金融&province=四川省&city=成都市](http://100.64.137.141:8082/listed/coordinates?type=金融&province=四川省&city=成都市)  
>>**listed/list**  
`Paramaters` name.  
`Examples` [?name=有限公司](http://100.64.137.141:8082/listed/list?name=有限公司)  
`Notice` limit 20.  
>>**listed/information**  
`Parameters` id.  
`Examples` [?id=1](http://100.64.137.141:8082/listed/information?id=1)  
>>**listed/heatmap**  
`Parameters` type(optional), province(optional), city(optional).  
`Examples` [?type=金融&province=四川省&city=成都市](http://100.64.137.141:8082/listed/heatmap?type=金融&province=四川省&city=成都市)  
>>**listed/geo**  
`Parameters` address.  
`Examples` [?address=同济大学](http://100.64.137.141:8082/listed/geo?address=同济大学)  
`Examples` [?address=深圳湾科技生态园](http://100.64.137.141:8082/listed/geo?address=深圳湾科技生态园)  
>>**listed/statistic**  
`Parameters` type(optional), province(optional), city(optional), agg(optional, default is avg), histogram(optional, default is false).  
`Examples` [?province=上海市&histogram=true&agg=max](http://100.64.137.141:8082/listed/statistic?province=上海市&histogram=true&agg=max)  
`Examples` [?province=上海市&type=金融&agg=min](http://100.64.137.141:8082/listed/statistic?province=上海市&type=金融&agg=min)  
`Notice` **recommend using income, tax, profit**.   
>>**listed/all**  
`Parameters` limit(optional), offset(optional).  
`Examples` [?limit=20&offset=100](http://100.64.137.141:8082/listed/all?limit=20&offset=100)  

>**shandong**  
>>**shandong/category**  
>>**shandong/coordinates**  
>>**shandong/list**  
>>**shandong/information**  
>>**shandong/heatmap**  


>**digital**  
>>**digital/category**  
>>**digital/coordinates**  
>>**digital/list**  
>>**digital/information**  
>>**digital/heatmap**  

>**digitalpark**  
>>**digitalpark/category**  
>>**digitalpark/coordinates**  
>>**digitalpark/list**  
>>**digitalpark/information**  
>>**digitalpark/heatmap**  
