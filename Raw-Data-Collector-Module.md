# Three main sub-modules
## 1. Raw data fetch sub-module
### Functions:
    QueryDataPost(urlDomain, urlReq, bodyParams, headers={}, httpType='http'):

Parameters:
* urlDomain:
    * Type: String 
    * Definition: Raw data source URL domain. For example, www.example.com/abc/def. The urlDomain is www.example.com
* urlReq: 
    * Type: String 
    * Definition: The rest folder of request URL.For example, www.example.com/abc/def. The urlReq is /abc/def
* bodyParams: 
    * Type: String 
    * Definition: Parameters in POST HTML body.
* headers:
    * Type: List 
    * Definition: Header options in POST HTML.
* httpType:
    * Type: String
    * Definition: 'http' or 'https' methods for HTTP or HTTPS protocal
## 2. Data parsing tool
## 3. Raw data to database tool