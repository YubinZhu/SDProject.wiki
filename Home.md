Welcome to the SDProject wiki!
==
backend
--
Use spring restful service mapping table
>**/prod**  
`Description` Use production service url.  
`Alert` This is not a service interface.    
>>**/queryCompanyCategory**  
`Description` Return company ent_label and ent_industry category.  
`Parameters` none.  
**/queryCompanyCoordinates**  
`Description` Return company coordinates.  
`Parameters` label (optional), industry (optional).  
**/queryCompanyList**  
`Description` Return company list that queried by company name.  
`Parameters` name.  
**/queryCompanyInformation**  
`Description` Return company specified information that queried by company id.  
`Parameters` id.