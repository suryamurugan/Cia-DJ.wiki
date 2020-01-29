# Projects API

## Info

Retrive list of Project

### Authentication
* [[/Authentication|Authentication]] - 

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