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

>**/demo**  
`Description` Use old demo service url.  
`Alert` This is not a service interface, and will be replaced in future version.  
