# Create a project

## Go to 'Solution Explorer' (window on the right)

1. Resources.resx
2. Settings.setting - configuration, i.e 'database-connection' strings
3. 'References'-Folder
4. App.config -> xml-file
5. Program.cs -> 
6. Form1.cs -> first form

## Create the database

1. right click on the project
2. Add 'New Item' -> choose 'Data' -> choose 'Service Based Database' ( that is a 'local DB Engine') -> give it a name
3. 'UdemyBooks.mdf' > Click 'Add'
4. see the 'Solution Explorer' -> UdemyBooks.mdf is visible. -> Double-Click
5. see the 'Server Explorer' (window on the left) ( with 'tables', 'views', 'stored procedures' etc)
6. -> right-click on 'Tables' -> Create your first table.


## Connection

```
 public partial class frmTitle : Form
    {
        System.Data.SqlClient.SqlConnection sqlConnection;

        public frmTitle()
        {
            InitializeComponent();
        }

        private void frmTitle_Load(object sender, EventArgs e)
        {

            // Connection object, jag vet inte om detta fungerar - Udemy använder en Accessdatabas. Section 3, Lesson 21
            var connString = @"Data Source=(LocalDB)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\UdemyBooks.mdf;Integrated Security=True";
            
            sqlConnection = new System.Data.SqlClient.SqlConnection();
            sqlConnection.ConnectionString = connString;
            sqlConnection.Open();
            txtCon.Text = sqlConnection.State.ToString();
            Thread.Sleep(10000);
            sqlConnection.Close();
            txtCon.Text = sqlConnection.State.ToString();
            /* Thread.Sleep(10000);
            sqlConnection.Dispose();
            txtCon.Text = sqlConnection.State.ToString();
            */
        }
    }
```
## Count

Variant 1 <p>
```
SqlCommand titlesCountCommand;

// test, hur visar man count ?
titlesCountCommand = new SqlCommand("Select count(*) from titles", sqlConnection);
Int32 count = (Int32)titlesCountCommand.ExecuteScalar();
txtCountTitles.Text = Convert.ToString(count);
```

Variant 2 <p>
```
titlesManager = (CurrencyManager)BindingContext[titlesTable];
txtCountTitles.Text = Convert.ToString(titlesManager.Count);
```
