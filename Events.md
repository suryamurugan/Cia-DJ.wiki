# Events API

## Info

Retrive list of events 

### Authentication
* [[/Authentication|Authentication]] - 

### Get all Events

   >GET [test.ciadev.ninja/api/v1|v2/events](http://test.ciadev.ninja/api/v1/events/)
### Response Format

   > 
| Key           | Type          | 
| ------------- |:-------------:| 
| e_id          | int | 
| e_state       | boolean      | 
| e_title       | string      |
| e_date        | string  YYYY-MM-DD      |
| e_start_time  | string  HH:MM:SS    |
| e_end_time    | string  HH:MM:SS    |
| e_venue       | string      |
| e_organizer   | int      |
| e_description | string      |
| e_score       | int      |
| e_registration_link | string      |
| e_photos_link | string      |
| e_medium_link | string      |