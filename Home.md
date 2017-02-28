{"access_token":"http%3a%2f%2fschemas.xmlsoap.org%2fws%2f2005%2f05%2fidentity%2fclaims%2fnameidentifier=0db44713-cc72-4119-a3a7-2029601af60a&http%3a%2f%2fschemas.xmlsoap.org%2fws%2f2005%2f05%2fidentity%2fclaims%2fname=doug2%40test.com&http%3a%2f%2fschemas.xmlsoap.org%2fws%2f2005%2f05%2fidentity%2fclaims%2femailaddress=doug2%40test.com&Audience=https%3a%2f%2fwww.greatcall.com%2fusers&ExpiresOn=1340920152&Issuer=https%3a%2f%2fwww.greatcall.com%2fusers&HMACSHA256=51Rju6VJCNqzHKgYVAcjvGSH9aWKOSMpHNd48foqat0%3d",
"expires_in":599,
"refresh_token":"SOo6S=CEYIY=:QKW6=-dTRLE=",
"scope":"https:\/\/www.greatcall.com\/users",
"token_type":"http:\/\/schemas.xmlsoap.org\/ws\/2009\/11\/swt-token-profile-1.0"}
</pre>

<h6>IMPORTANT: DeviceId and MDN are not considered to be a highly secure method of authenticating a user. Therefore, this grant type MUST NOT be used with any scope that provides WRITE access to any user information or READ access to any sensitive user information.</h6>

<h4>5.3 Facebook token</h4>

'''//TODO'''

<h4>5.4 Google token</h4>

'''//TODO'''

<h4>5.5 GreatCall Device Authentication</h4>

Sometimes a Mobile App may need to access device-specific services on behalf of the logged in user. In this case, the service needs to perform a token request with a specific grant type and a scope of https://www.greatcall.com/devices:

<pre>
POST /smartphones/OAuth2/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded; charset=utf-8
Authorization:Basic ZGV2ZWxvcGVyQGFjY291bnRzLmdyZWF0Y2FsbC5jb206ZGV2ZWxvcGVyUGFzc3dvcmQ=

grant_type=urn:greatcall:oauth2:token&
oauth_token=Bearer+{access_token with a 'https://www.greatcall.com/users' scope}&
scope=https://www.greatcall.com/devices&
greatcall_mdn=8582427793
</pre>
<i>NOTE: new lines are for readability only</i><br/>
<i>NOTE: instead of <b>oauth_token=Bearer+{access_token}</b> you can use <b>oauth_token=Basic+{base64 encoded username:password}</b> but it is strongly discouraged.</i><br/>
To identify the user and device for which the app is requesting authentication, it needs to include a valid access_token for the user that owns the device, as well as a valid MDN.

The response will include an access token which the mobile app can then use to access device-specific services:
<pre>
{"access_token":"https%3a%2f%2fwww.greatcall.com%2fdevice%2fid=6C4CCB81&https%3a%2f%2fwww.greatcall.com%2fdevice%2fmdn=8582427793&https%3a%2f%2fwww.greatcall.com%2fdevice%2fnetwork=2&Issuer=https%3a%2f%2fwww.greatcall.com%2fusers&Audience=https%3a%2f%2fwww.greatcall.com%2fdevices&ExpiresOn=1385347810&HMACSHA256=W0SoTX38ZwyQz4FsJaxw1m7iPn7QcTIKi36jHY1v5PY%3d",
"expires_in":3599,
"scope":"https:\/\/www.greatcall.com\/devices",
"token_type":"Bearer"}
</pre>

<h4>6. Querying for User Information</h4>

In conformance with the OpenID Connect implementation guide ( http://openid.net/specs/openid-connect-basic-1_0.html#UserInfo ), we implement a <b>userinfo</b> endpoint.
To obtain a list of claims for the user represented by the user access token, do a GET against the endpoint and include the token in the Authorization header:

<pre>
GET /smartphones/OAuth2/userinfo HTTP/1.1
Authorization: Bearer {access_token}
</pre>
The response will include various claims for the user:
<pre>


