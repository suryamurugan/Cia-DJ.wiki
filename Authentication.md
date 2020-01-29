## Authentication 
* Register a new user API <br/>
>POST [test.ciadev.ninja/rest/register/](http://test.ciadev.ninja/rest/register/)
<pre>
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

* Login API <br/>
>POST [test.ciadev.ninja/rest/login/](http://test.ciadev.ninja/rest/login/)
<pre>
Parameters: <br/>
| KEY           | TYPE          | Values  |
| ------------- |:-------------:| -----:|
| email         | string   |  |
| password      | string   |  |
</pre>

* Activate new user API <br/>
>GET [test.ciadev.ninja/uid/token/](http://test.ciadev.ninja/activate/uid/token/)
<pre>
Parameters: <br/>
| KEY           | TYPE          | Values  |
| ------------- |:-------------:| -----:|
| uid           | string        |  |
| token         | string        |  |
</pre>


