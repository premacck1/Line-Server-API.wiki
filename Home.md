# Status Codes used in the API
### 200 - OK
### 413 - Requested Line is out of Bounds

# Request Params used in the API
| Param                              | Valid values                                           | Required |
| ---------------------------------- | -------------------------------------------------------| -------- |
| LineIndex                          | Full Path of Input File in String                      |     Yes  |
| PortNumber                         | 4 digit Integer                                        |     No   |

# API - Getting text for the Line Index
## GET request
## VERSION v1.2
## Sample Request URL - http://localhost:4567/lines/43885556
### Sample response body - 
```json
{
   "lineNumber":43885556,
   "lineText":"optometries text from line 43885556"
}
```