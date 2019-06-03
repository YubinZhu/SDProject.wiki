spring restful service mapping table
--
>**/prod**  
`Description` Use production service url.  
`Alert` This is not a service interface.  
>>**/prod/queryCompanyCategory**  
`Description` Return company ent_label and ent_industry category.  
`Parameters` none.  
**/prod/queryCompanyCoordinates**  
`Description` Return company coordinates.  
`Parameters` label (optional), industry (optional).  
**/prod/queryCompanyList**  
`Description` Return company list that queried by company name.  
`Parameters` name.  
**/prod/queryCompanyInformation**  
`Description` Return company specified information that queried by company id.  
`Parameters` id.  
**/prod/queryCompanyHeatmap**  
`Description` Return density heatmap of all companies.  
`Parameters` none.  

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