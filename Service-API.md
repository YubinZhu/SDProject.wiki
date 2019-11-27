Spring Restful Service API (for version test-0.6)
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
`Parameters` none.  
>>**shandong/coordinates**  
`Parameters` city(optional), county(optional).   
`Examples` [?city=青岛市&county=市北区](http://100.64.137.141:8082/shandong/coordinates?city=青岛市&county=市北区)  
>>**shandong/list**  
`Paramaters` name.   
`Examples` [?name=有限公司](http://100.64.137.141:8082/shandong/list?name=有限公司)  
`Notice` limit 20.     
>>**shandong/information**  
`Paramaters` id.  
`Examples` [?id=1](http://100.64.137.141:8082/shandong/information?id=1)       
>>**shandong/heatmap**  
`Parameters` city(optional), county(optional).  
`Examples` [?city=青岛市&county=市北区](http://100.64.137.141:8082/shandong/heatmap?city=青岛市&county=市北区)  
>>**shandong/statistics**  
`Paramaters` None.           

>**digital**    
>>**digital/category**  
`Parameters` none.   
>>**digital/coordinates**  
`Parameters` city(optional), county(optional).   
`Examples` [?city=青岛市&county=市北区](http://100.64.137.141:8082/digital/coordinates?city=青岛市&county=市北区)     
>>**digital/list**  
`Paramaters` name.   
`Examples` [?name=有限公司](http://100.64.137.141:8082/digital/list?name=有限公司)  
`Notice` limit 20.     
>>**digital/information**  
`Paramaters` id.  
`Examples` [?id=1](http://100.64.137.141:8082/digital/information?id=1)    
>>**digital/heatmap**    
`Parameters` city(optional), county(optional).  
`Examples` [?city=青岛市&county=市北区](http://100.64.137.141:8082/digital/heatmap?city=青岛市&county=市北区)    

>**digitalpark**    
>>**digitalpark/category**  
`Parameters` none.     
>>**digitalpark/coordinates**  
`Parameters` city(optional).   
`Examples` [?city=青岛市](http://100.64.137.141:8082/digitalpark/coordinates?city=青岛市)    
>>**digitalpark/list**  
`Paramaters` name.   
`Examples` [?name=产业园](http://100.64.137.141:8082/digitalpark/list?name=产业园)  
`Notice` limit 20.     
>>**digitalpark/information**  
`Paramaters` id.  
`Examples` [?id=1](http://100.64.137.141:8082/digitalpark/information?id=1)     
>>**digitalpark/heatmap**  
`Parameters` city(optional).   
`Examples` [?city=青岛市](http://100.64.137.141:8082/digitalpark/heatmap?city=青岛市)  

>**hebei**  
>>**hebei/category**  
`Parameters` none.  
>>**hebei/list**   
`Paramaters` name.   
`Examples` [?name=皮革](http://100.64.137.141:8082/hebei/list?name=皮革)    
`Notice` limit 20.  
>>**hebei/information**  
`Paramaters` name, id.  
`Examples` [?name=无极县皮革产业集群](http://100.64.137.141:8082/hebei/information?name=无极县皮革产业集群)  
`Examples` [?id=1](http://100.64.137.141:8082/hebei/information?id=1)  
>>**hebei/statistic-old**  
`Paramaters` type.  
`Examples` [?type=制造业](http://100.64.137.141:8082/hebei/statistic?type=制造业)   
>>**hebei/statistics**  
`Paramaters` None.  
>>**hebei/heatmap**  
`Paramaters` None.
    

>**fivehundred**    
>>**fivehundred/coordinates**  
`Parameters` none.    
>>**fivehundred/list**   
`Paramaters` name.     
`Examples` [?name=有限公司](http://100.64.137.141:8082/fivehundred/list?name=有限公司)      
`Notice` limit 20.    
>>**fivehundred/information**   
`Paramaters` id.   
`Examples` [?id=1](http://100.64.137.141:8082/fivehundred/information?id=1)  
>>**fivehundred/statistics**  
`Parameters` none.            
>>**fivehundred/heatmap**  
`Parameters` none.     

>**geometry**    
>>**geometry/geo**  
`Paramaters` address.     
`Examples` [?address=同济大学](http://100.64.137.141:8082/geometry/geo?address=同济大学)  
>>**geometry/default**    
`Paramaters` none.   
>>**geometry/district**    
`Paramaters` province(optional), city(optional), district(optional), level(optional).   
`Examples` [?province=河北省&level=province](http://100.64.137.141:8082/geometry/district?province=河北省&level=city)  
`Examples` [?province=河北省&city=唐山市&level=city](http://100.64.137.141:8082/geometry/district?province=河北省&city=唐山市&level=city)     
`Examples` [?province=河北省&city=唐山市&district=迁西县&level=district](http://100.64.137.141:8082/geometry/district?province=河北省&city=唐山市&district=迁西县&level=district)  
>>**geometry/relation**  
`Paramaters` keyword.      
`Examples` [?keyword=河北省](http://100.64.137.141:8082/geometry/relation?keyword=河北省)  
>>**geometry/save**      
`Paramaters` geom,name.          
`Examples` [?geom=[ [ [118.633082,39.04444],[118.632578,39.044448],[118.632118,39.044638],[118.631944,39.044773],[118.631892,39.044907],[118.633082,39.04444]],[[118.631961,39.045216],[118.632144,39.045611],[118.632335,39.045833],[118.6329,39.046177],[118.634161,39.046817],[118.631961,39.045216] ] ]&name=test](http://100.64.137.141:8082/geometry/save?geom=[[[118.633082,39.04444],[118.632578,39.044448],[118.632118,39.044638],[118.631944,39.044773],[118.631892,39.044907],[118.633082,39.04444]],[[118.631961,39.045216],[118.632144,39.045611],[118.632335,39.045833],[118.6329,39.046177],[118.634161,39.046817],[118.631961,39.045216]]]&name=test)  
 >>**geometry/load**    
`Paramaters` name.        
`Examples` [?name=test](http://100.64.137.141:8082/geometry/load?name=test)  
    

      
    
