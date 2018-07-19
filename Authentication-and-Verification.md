This article describes the authentication process of the DEMOCRACY App and the SMS verification mechanism used to enable voting on the device.

The motivation for this article is to make it easy to explain the used processes, to provide tests to verify its working correctly and allows others to define attack vectors for the process.

## Authentication using JWT

The Client and Server communicate with a JWT-Token. This token is used regardless if you login or not. For login and token transmission the header of the corresponding requests are used. Therefore no explicit request for login is required. The whole process is purely passive.

### Login
The login requires two values:
- the device hash (refers to a device identifier)
- and the phone hash (refers to a hashed telephone number)

Both values are transmitted via Header with the following fields:
- x-device-hash
- x-phone-hash

Note: The device hash can be considered a persistent client password.
Note: The phone hash is allowed to be null if not available.
Note: You can also leave out authentication headers completely and will recieve tokens for a No-User.

As response the Server will provide a JWT-Token and a JWT-Refresh-Token in the response header:
- x-token
- x-refresh-token

You should provide these tokens for all following requests to the Server.
Note: It is wise to verify if the tokens are expired client side or the server will return new tokens associated with no user.

#### Debug Mode & Tests
If you specify ```DEBUG=true``` in the server config the server will also read those values from the get query of the call:
- host?deviceHash=... [test with deviceHash THEDEVICEHASH and no phoneHash](http://localhost:3000/graphiql?deviceHash=THEDEVICEHASH&query=%7Bprocedures(type%3A%20HOT)%20%7B%0A%20%20type%0A%20%20period%0A%20%20currentStatus%0A%20%20abstract%0A%20%20voteDate%0A%20%20submissionDate%0A%20%20voted%0A%20%20votedGovernment%0A%20%20votedGoverment%0A%20%20completed%0A%20%20notify%0A%20%20listType%0A%7D%7D)
- host?deviceHash=...&phoneHash=... [testw with deviceHash THEDEVICEHASH and phone hash(123)](http://localhost:3000/graphiql?deviceHash=THEDEVICEHASH&phoneHash=a665a45920422f9d417e4867efdc4fb8a04a1f3fff1fa07e998e86f7f7a27ae3&query=%7Bprocedures(type%3A%20HOT)%20%7B%0A%20%20type%0A%20%20period%0A%20%20currentStatus%0A%20%20abstract%0A%20%20voteDate%0A%20%20submissionDate%0A%20%20voted%0A%20%20votedGovernment%0A%20%20votedGoverment%0A%20%20completed%0A%20%20notify%0A%20%20listType%0A%7D%7D)
In this mode the Server will also set cookies for the tokens
- debugRefreshToken
- debugToken

#### Attack Vector
If you know the DeviceID and the phone number of an user you can access the server as this user.

Possible attack on Android:
1. - Know the phone number of the victim
   - Hash the phone number
2. - Have your App on the victims phone
   - Use your App to read the DeviceID
   - Hash the DeviceID 
3. - You now have both credentials

This attack is not possible on iOS, since the DeviceID is dependent on the App-Vendor.

Possible solution would be to salt the DeviceHash.

### Keep & refresh Session
Keep the two JWT-Tokens in the request header to stay logged in:
- x-token
- x-refresh-token

Note: You are allowed to leave out the ```x-refresh-token``` if you are sure the ```x-token``` does not expire while requesting.

If the ```x-token``` is expired and the ```x-refresh-token``` is still valid the server will send you new tokes with your 
next request.

If both tokens are expired you need to use the login process again.

Note: Check for the presence of the token headers client side and save those if present for your next request.

#### Attack Vector
If the attack can obtain a valid ```x-token``` he can authenticate as the victim against the server.

If the attacker is able to obtain both ```x-token``` and ```x-refresh-token``` he will be able to stay logged in as the victim indefinitely.

Possible solution would be to limit the amount of refreshs without reauthentication - e.g on refreshing do not send another ```x-refresh-token```.

## SMS Verification