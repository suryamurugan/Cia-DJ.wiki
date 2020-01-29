## Authentication 

* [/rest/register](test.ciadev.ninja/res/register) - **Register a new user API** <br/>
<pre>
Method : _POST_<br/>
Parameters: <br/>
| KEY           | TYPE          | Values  |
| ------------- |:-------------:| -----:|
| username      | string   |  |
| email         | string   |  |
| password1     | string   |  |
| password2     | string   |  |
| usn           | string   |  |
| dept          | integer  |  |
| ut_id         | integer  |  |
| phone_number  | string   |  |
</pre>

* [/rest/login](test.ciadev.ninja/res/register) - **Login API** <br/>
<pre>
Method : _POST_<br/>
Parameters: <br/>
| KEY           | TYPE          | Values  |
| ------------- |:-------------:| -----:|
| email         | string   |  |
| password      | string   |  |
</pre>
* [/activate/uid/token/](test.ciadev.ninja/res/register) - **Activate new user API** <br/>
<pre>
Method : _GET_<br/>
Parameters: <br/>
| KEY           | TYPE          | Values  |
| ------------- |:-------------:| -----:|
| uid           | string        |  |
| token         | string        |  |
</pre>


