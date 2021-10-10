# App.config
```
<connectionStrings>
  <add	name="Bookshelf.Properties.Settings.Setting" 
		connectionString="server=localhost;user id=root;password=ingimar;persistsecurityinfo=True;database=bookshelf"
		providerName="MySql.Data.MySqlClient" />
</connectionStrings>
```

## frmBooks.cs

1. static string dbConnection = ConfigurationManager.ConnectionStrings["Bookshelf.Properties.Settings.Setting"].ConnectionString;
