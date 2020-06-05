# LoginTypes
In the app.config you can specify different login types, depending what you need for your project. If you specify any other login type, then no login will be done. In that case you can create your own hook to login. Not specifying the login type, will result in 'Default' login.

| LoginType | Description |
| -- | -- |
| Default | Logs in to the API & UI via a username/password |
| ClientSecret | Logs in to the API via a client secret. This will only work for API tests |
| Hybrid | This will login to the API via a client secret connection, but use a username/password connection for the browser. |