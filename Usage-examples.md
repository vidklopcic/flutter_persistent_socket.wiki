# Creating the SocketApi instance
The SocketApi class has a factory constructor, that only creates a new instance if the passed `address` is new, else it return the existing instance. Usually we define a global variable that is used across the entire application.
``` Dart
SocketApi socketApi = SocketApi('$SCHEME://$HOST/ws/')
```

# Handling authentication
There is a default `abstract class AuthenticationController` that handles authentication logic using the default auth messages (defined in `proto/authentication.proto`).
``` Dart
class MyAuthController extends AuthenticationController {
  MyAuthController() : super(socketApi) {
    listen(socketApi.connection.connected.changes, _connectionChanges);
  }

  void _connectionChanges(bool connected) {
    if (connected) authenticationController.verifyToken();
  }
}

MyAuthController authenticationController = MyAuthController();
```

# Listening to a message
``` Dart
```