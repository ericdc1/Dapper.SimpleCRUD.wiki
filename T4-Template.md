You can autogenerate your POCOs directly from your database using this [T4 Template](https://github.com/ericdc1/Dapper.SimpleCRUD/blob/master/SampleWebsite/Models/ModelGenerator.tt)

You specify a connection string (from web.config or app.config) and set a namespace and the template will generate a class per table with necessary attributes. Primary Key fields are marked with the [Key] attribute. The classes for the table names are converted to singular form (Users becomes User) and the [Table("Name")] attribute is applied.

Each property is virtual so you can override them in your own classes to add things like data annotations. 

Check out the sample website project for example usage. 