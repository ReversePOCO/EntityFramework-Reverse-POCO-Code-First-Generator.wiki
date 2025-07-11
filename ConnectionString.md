## Using an Environment variable

Sometimes you don't have a local database and only use a cloud database and want to keep the connection string out of your code. In this case, I would recommend using an environment variable.

To edit an environment variable in Windows, click the Start button, type env, hit Enter, and click "Environment Variables" on the bottom right of the dialog.

For example, here is one I set as `aa` in the User variables:

![image](https://user-images.githubusercontent.com/4190514/155964308-92a8a1e1-4c78-4ca9-92a6-9c983a3a6ff1.png)

_Notice that you don't add quotes around the connection string in the environment variable._

And to pick that up in the `<database>.tt` file, use:
```cs
Settings.ConnectionString = Environment.GetEnvironmentVariable("aa", EnvironmentVariableTarget.User);
```

