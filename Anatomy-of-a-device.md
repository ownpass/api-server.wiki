A device is the representation of a client that interacts with the OwnPass API. Examples of devices are an extension within a browser, a mobile app, etc. 

Before a device can be used it should be approved by the user that owns the device. This approval is needed so there is an extra layer of security. By approving devices a user can disable devices in cases of theft or loss and it prevents an account from being used remotely by a hacker when credentials are stolen.

The flow is as follow:

1. On the device the user submits his/her account credentials on the login screen.
2. The device sets up an OAuth2 connection to get an access token.
3. The device checks if it has already a device id. If so go to 6 else go to 3.
4. The device makes a call to the OwnPass server to register the device and receives a unique id in return.
5. The devices stores the received device id locally.
6. Done :) All API calls made to the OwnPass server should provide the device id in the `X-OwnPass-Device` header.
