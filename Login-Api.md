## Description
Once an access token is attained, this URL can be used to upload a model to OurBricks on behalf of the authenticated user.

## Resource URL
http://beta.brstdev.com/freedrinkz/api/web/v1/users/login

## Parameters
<table>
<tr>
<td valign="top"><b>email*</b></td>
<td>Title of the model<br><br><i>Example: abc@yahoo.com</i></td>
</tr>
<tr>
<td valign="top"><b>password*</b>
<td>Description of the model<br><br><i>Example: 375423756347856</i></td>
</tr>
</table>

## Example Request/Response
### Request
```
POST http://beta.brstdev.com/freedrinkz/api/web/v1/users/login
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
  "description": "User Login Successfully",
  "data": {
    "Success_code": "201",
    "user_id": 22,
    "token": "2e53080c180371ad4a550233196d678f",
    "usertype": "1"
  },
  "message": "OK"
}
```
