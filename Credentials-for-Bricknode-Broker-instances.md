To access your instances of Bricknode Broker with this utility you can use the User Secrets in Visual Studio.

[This](https://www.infoworld.com/article/3576292/how-to-work-with-user-secrets-in-asp-net-core.html) article explains how user secrets work.

The content of the json file should look like this:

    {
        "UserSecrets": {
            "BfsCredentials": [
            {
                "BfsInstanceKey": "ANY STRING TO USE AS IDENTIFIER IN CALLS",
                "Username": "USERNAME",
                "Password": "PASSWORD",
                "Identifier": "IDENTIFIER CODE RECEIVED FROM BRICKNODE",
                "ApiEndpoint": "https://INSTANCENAME.bricknode.com/api/bfsapi.asmx"
            }
            ]
        }
    }

If you have access to more than one instance simply add as many as you would like here. Use a unique BfsInstanceKey to separate the instances since the BfsInstanceKey is provided to each call you make.