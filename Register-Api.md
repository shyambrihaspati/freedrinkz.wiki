## Description
Once an access token is attained, this URL can be used to upload a model to OurBricks on behalf of the authenticated user.

## Resource URL
http://beta.brstdev.com/freedrinkz/api/web/v1/users/register

## Parameters
<table>
<tr>
<td valign="top"><b>email*</b></td>
<td><i>Example: abc@yahoo.com</i></td>
</tr>
<tr>
<td valign="top"><b>password*</b>
<td><i>Example: 375423756347856</i></td>
</tr>
<tr>
<td valign="top"><b>firstname*</b>
<td><i>Example: testing</i></td>
</tr>
<tr>
<td valign="top"><b>lastname*</b>
<td><i>Example: demo</i></td>
</tr>
<tr>
<td valign="top"><b>login_type*</b>
<td><i>Example: 4</i>(1,2,3,4){1 for fb,2 for twiiter,3 for gmail,4 for normal}</td>
</tr>
<tr>
<td valign="top"><b>usertype*</b>
<td><i>Example: 3</i>(1,2,3){1 for member,2 for places,3 for musicalartiest}</td>
</tr>
<tr>
<td valign="top"><b>gender*</b>
<td><i>Example: male/female</i></td>
</tr>
<tr>
<td valign="top"><b>state*</b>
<td><i>Example: punjab</i></td>
</tr>
<tr>
<td valign="top"><b>city*</b>
<td><i>Example: mohali</i></td>
</tr>
<tr>
<td valign="top"><b>zipcode*</b>
<td><i>Example: 160071</i></td>
</tr>

</table>

## Example Request/Response
### Request
```
POST http://beta.brstdev.com/freedrinkz/api/web/v1/users/register

{
 "email":"test5675751278789565@yahoo.com",
 "firstname":"sh",
 "lastname":"sy",
 "usertype":"3",
 "state":"dff",
 "city":"sd",
 "age":"34",
 "gender":"male",
 "password":"345345",
 "login_type":4,
 "zip_code":"160071"
 }
```

### Response
```
HTTP/1.1 200 OK
Date: Fri, 21 Oct 2011 16:36:26 GMT
Server: Apache/2.2.14 (Ubuntu)
Content-Length: 2758
Access-Control-Allow-Origin: http://beta.brstdev.com/
Content-Type: application/json

{
  "status_code": "200",
  "description": "User Register Successfully!",
  "data": {
    "description": "User Register Successfully!",
    "Success_code": "1001",
    "user_id": 54,
    "usertype": "3",
    "auth_token": "66d182c3a7352bf367febff74d72334f"
  }
}
```
