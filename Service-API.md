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

Aborted API (for version test-0.4 or older)
--
>**/category**  
`Description` Handle query company category.  
`Alert` This is not a service interface.
>>**/category/qingdao**  
`Description` Return qingdao company ent_label and ent_industry category.  
`Parameters` none.  
>>**/category/listed**  
`Description` Return listed company type, province and city category.  
`Parameters` none.  

>**/coordinates**  
`Description` Handle query company coordinates.  
`Alert` This is not a service interface.
>>**/coordinates/qingdao**  
`Description` Return qingdao company coordinates, can be filtered by label and industry category option.  
`Parameters` label (optional), industry (optional).  
>>**/coordinates/listed**  
`Description` Return listed company coordinates, can be filtered by company type, province and city option.  
`Parameters` type (optional), province (optional), city (optional).

>**/list**  
`Description` Handle query company list.  
`Alert` This is not a service interface.
>>**/list/qingdao**  
`Description` Return qingdao company list that queried by company name.  
`Parameters` name.  
>>**/list/listed**  
`Description` Return listed company list that queried by company name.  
`Parameters` name.  

>**/information**  
`Description` Handle query company information.  
`Alert` This is not a service interface.
>>**/information/qingdao**  
`Description` Return qingdao company specified information that queried by company id.  
`Parameters` id.  
>>**/information/listed**  
`Description` Return listed company specified information that queried by company id.  
`Parameters` id.  

>**/heatmap**  
`Description` Handle query company heatmap.  
`Alert` This is not a service interface.
>>**/heatmap/qingdao**  
`Description` Return density heatmap of all qingdao companies.  
`Parameters` none.  
>>**/heatmap/listed**  
`Description` Return density heatmap of all listed companies, can be filtered by company type, province and city option.  
`Parameters` type (optional), province (optional), city (optional). 

version test-0.2
--

>**/prod**  
`Description` Use production service url.  
`Alert` This is not a service interface, and will be aborted in future version. 
>>**/prod/queryCompanyCategory**  
`Description` Return company ent_label and ent_industry category.  
`Parameters` none.  
`Alert` It will be aborted in future version.  
**/prod/queryCompanyCoordinates**  
`Description` Return company coordinates.  
`Parameters` label (optional), industry (optional).  
`Alert` It will be aborted in future version.  
**/prod/queryCompanyList**  
`Description` Return company list that queried by company name.  
`Parameters` name.  
`Alert` It will be aborted in future version.  
**/prod/queryCompanyInformation**  
`Description` Return company specified information that queried by company id.  
`Parameters` id.  
`Alert` It will be aborted in future version.  
**/prod/queryCompanyHeatmap**  
`Description` Return density heatmap of all companies.  
`Parameters` none.  
`Alert` It will be aborted in future version.  

>**/demo**  
`Description` Use old demo service url.  
`Alert` This is not a service interface, and will be aborted in future version.  
>>**/demo/queryParkListById**  
`Description` Return park list that queried by park name.  
`Parameters` name.  
`Alert` It will be aborted in future version.  
>>**/demo/queryParkInformationById**  
`Description` Return park information that queried by park id.  
`Parameters` id.  
`Alert` It will be aborted in future version.  
>>**/demo/queryLandInformation**  
`Description` Return beihai mock land geometry.  
`Parameters` none.  
`Alert` It will be aborted in future version.  
>>**/demo/queryAggregate···**  
`Alert` It has been aborted in version test-2.0.  
>>**/demo/heatmap**  
`Description` Return beihai company density.  
`Parameters` none.  
`Alert` It will be aborted in future version.  