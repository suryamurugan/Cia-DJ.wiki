# News API

## Info

Retrive list of events 

### Authentication
* [[/oauth-request-token|oauth-request-token]] - Retrieve an OAuth request token
* [[/oauth-authorize|oauth-authorize]] - Authorize a request token
* [[/oauth-access-token|oauth-access-token]] - Turn a request token into an access token

### Get all Events

   >GET [test.ciadev.ninja/api/v1|v2/news](http://test.ciadev.ninja/api/v1/news/)
### Response Format

   > 
| Key           | Type          | 
| ------------- |:-------------:| 
| n_id          | int | 
| n_title       | string      | 
| n_desc       | string      |
| n_author        | int      |
| n_datetime  | Eg. 2020-01-26T14:40:06Z    |
| n_image    | string(link)    |
| n_link       | string(link)      |