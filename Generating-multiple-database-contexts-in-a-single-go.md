This is an Enterprise feature which is new in the not-yet-released v3.

This will read in the filter and setting requirements from a database table, and will have the ability to generate many db contexts, poco, etc all in a single go.
The database is read just once, and many (can be 100's) database contexts are generated, with just the specific tables, columns and stored procs you want in each db context, each within its own namespace.

Firstly, you need to create the multi context settings tables. Run the following SQL script on SQL Server: [MultiContextSettings.sql](https://gist.github.com/sjh37/b31a1ad13918c23206aa1ba22fc9f744)

You then need to insert 