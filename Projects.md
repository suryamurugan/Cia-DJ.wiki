# Projects API

## Info

Retrive list of events 

### Authentication
* [[/oauth-request-token|oauth-request-token]] - Retrieve an OAuth request token
* [[/oauth-authorize|oauth-authorize]] - Authorize a request token
* [[/oauth-access-token|oauth-access-token]] - Turn a request token into an access token

### Get all Projects

   >GET [test.ciadev.ninja/api/v1|v2/getProjects](http://test.ciadev.ninja/api/v1/getProjects/)
### Response Format

   > 
| Key           | Type          | 
| ------------- |:-------------:| 
| p_id          | int | 
| p_state       | boolean      | 
| p_title       | string      |
| p_image        | string        |
| p_datetime  | Eg. 2020-01-17T20:23:10Z    |
| p_desc    | string    |
| p_medium_link       | string      |
| p_github_link   | string    |
| p_apply_link | string      |
| u_id       | int      |