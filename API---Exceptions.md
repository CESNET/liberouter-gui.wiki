# Introduction

It might happen that some of your routes in the backend misbehave or user sends invalid data to it. In that case, you should throw an exception that will be caught on the higher level and reported to the frontend. But only a specific kind of exceptions is processed automatically without taking down your server.

# ApiException

Lgui provides you with the `ApiException` class which you should use for reporting errors back to frontend. We recommend to not use this class directly, but through inheritance. In your backend folder, create file `error.py`:
```py
from liberouterapi.error import ApiException

class ExampleException(ApiException):
    status_code = 500
```

Now whenever you want to throw an exception, throw ExampleException, preferably with the reason:
```py
raise ExampleException("End of the guide!")
```