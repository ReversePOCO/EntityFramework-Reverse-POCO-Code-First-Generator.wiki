**What's new in v2.25.0:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.25.0)
* **[DataAnnotation] support is finally here!**
* #99 Dbcontext inherits from interface defined in DbContextInterfaceName. Thanks to Shane Milton.
* #106 Added option to rename stored procedure return models. Thanks to Pawel Hofman.
* #115 Added DbContext methods to interface. Thanks to David Yardy.
* #118 Add Static Partial Method to Context. Thanks to Ryan Posener.
* #122 Bug fix: "NULL"able default value. Thanks to rhammonds.
* Include extra functions in the fake db context.
* #127 Rename settings flag UseCamelCase to UsePascalCase. Thanks to Rob Jentzema.
* #128 StaticPartial needs to be wrapped in a conditional or breaks template. Thanks to Rob Jentzema.
* #129 Include precision and scale if either are set. Thanks to NaomiN.
* Add comments for help when using JsonIgnore. Thanks to Wizaerd.
* Exclude sysdiagram* tables. Thanks to Craig Lyall.
* Check schema when excluding stored procedures using the regex.
* Limit HasPrecision to decimal types.
* #139 Added new switch and overridable CodeGeneratedAttribute. Thanks to Rob Jentzema.
* Stored procedure output parameter values were not set in stored procedures with multiple result sets. Thanks to samartzidis.
* #101 TransactionalBehavior.DoNotEnsureTransaction in Database.ExecuteSqlCommand(). Thanks to iworldpark.
* #145 Added async for connection opening. Thanks to andygjp.
* #149 Optionally exclude reverse navigation properties. New property on ForeignKey "IncludeReverseNavigationProperty" which controls whether the generated POCO class includes a reverse navigation
property for the foreign key.  This property can be set in the ForeignKeyFilter delegate, giving the user control over which reverse navigation properties are generated. Thanks to Rob.

**What's new in v2.24.0:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.24.0)
* Add .ConfigureAwait(false) to awaited tasks. Thanks to Erich Brunner.
* #69 Configure which entity configurations are added to a model. Thanks to Andygjp.
* #92 Fixed stored procedure parameter size if using nvarchar(max). Thanks to WisdomGuidedByExperience.
* #93 varchar(MAX) / nvarchar(MAX) is generated wrong type in POCO.cs file. Thanks to TadeuszSobol
* #91 Return model not generated for User-Defined Table Type. Thanks to Igormono.
* Moved stored procedures callbacks out of settings tt file.

**What's new in v2.23.0:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.23.0)
* #77 Remove unicode prefix from unicode column default values. Thanks to Tim Sirmovics.
* #78 Cast default values for column mapped to an enum. Thanks to DDtMM.
* #83 Make stored procedure exclusion filters work in a similar way to table exclusion filters. Thanks to ErikEJ.
* #87 Add RemoveAll() function to Fake class. Thanks to rajjan.
* #88 Fix bug where there are two foreign keys with the same name in different schemas. Thanks to Harish.

**What's new in v2.22.1:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.22.1)
* #75 Cross-Database Synonym Support. Thanks to Eric Small. Great effort and much appreciated!
* Use the more efficient ToTable call so the schema does not have to be parsed out.

**What's new in v2.22.0:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.22.0)
* #67 Computed columns cannot be queried in ODATA when the setter is private if using a $select filter. Make private setters for computed columns optional. Thanks to rsmaloney and andygjp
* #68 Add support for Synonym tables. See new option IncludeSynonyms. Thanks to TimSirmovics.
* Use invariant culture for enum string comparison.

**What's new in v2.21.1:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.21.1)
* #61 Bug fix for regions. Thanks to mhwlng.

**What's new in v2.21.0:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.21.0)
* Add support for .IsConcurrencyToken()
* #59 ObjectParameter null string values. Thanks to TimSirmovics
* Added an example of adding a [Required] data annotation attribute to all non-null fields
* #58 Comment out custom pluralisation samples. Thanks to TimSirmovics
* Add new callback function TableFilter to allow filtering of tables using a function.
* #61 Use #region around generated elements.
* Pluralise/singularise just the last word.
* Added support for snake-case.

**What's new in v2.20.2:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.20.2)
* #55 Retest exclusion filter after table rename, not the inclusion filter. Thanks to TimSirmovics.
* #53  Handle tables with ALLCAPS for proper singular/plural forms
* #57 Fix for missing System.Linq namespace when generating separate files.
* Use a private setter for computed columns.

**What's new in v2.20.1:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.20.1)
* Turkish i->İ character problem fix. Thanks to lothlarias.
* Fix FakeDbContext not implemnted with AdditionalContextInterfaceItems. Thanks to 楊明勳 Ming.
* Included documentation about removing primary keys from poco if using a base class with PK property. Thanks to Erik.
* Allow debugging of T4 templates. Thanks to Bitfiddler.
* Handle filter inclusion and exclusion better.
* Handle tables with ALLCAPS. Thanks to BitFiddler.
* Updated License to make it clear that this tool is not to be wrapped inside another tool.


**What's new in v2.20.0:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.20.0)
* Add callback function to name the foreign key to be used. See ForeignKeyName in your `database.tt` file.


**What's new in v2.19.4:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.19.4)
* Issue #46 Add Async support for stored procedures. Thanks to Paul Irwin.
* Invert use of WillCascadeOnDelete. Thanks to Sobolowie.

**What's new in v2.19.3:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.19.3)
* Issue #16. If desired, column comments are scripted as XML documentation. Thanks to ErikEJ.
* Issue #42. Move ConnectionString to top of settings. Thanks to ErikEJ.
* Issue #39. Support foreign keys with "ON DELETE CASCADE". Makes use of .WillCascadeOnDelete().
* Issue #38. Cleanup whitespace in generated output. Thanks to PatrickMcDonald.
* Issue #33. Shorten GeneratedCodeAttribute to GeneratedCode. Thanks to ErikEJ.

**What's new in v2.19.2:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.19.2)
* Support for timestamp (rowversion) with SQLCE. Thanks to ErikEj.
* Allow DbContextInterfaceName to be partial. Thanks to Joe Friel.
* Case 31. Escape backslash characters in column names. Thanks to ErikEj.

**What's new in v2.19.1:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.19.1)
* Moved WriteStoredProcFunctionName callback into the experienced developer section.
* Include the namespace for the DbMigrationsConfiguration
* Make the DbMigrationsConfiguration class internal sealed
* Include namespace for the MigrationStrategy
* All classes are decorated with CodeGeneratedAttribute. Thanks to Andrew Pattison.
* Include Hidden column in the exclusion list for detecting mapping columns. This means that the use of ColumnFilterExclude can be used to hide columns from the mapping table detection function.
* Fixed bug. Needed to check stored procedure schema.name, not just name. This bug appears when there are two identically named stored procedures, sitting in two schemas.
* Default to NullableShortHand = true
* Added example of removing table names from primary keys. e.g. CustomerId to Id
* #21. Updated the comment for IncludeTableValuedFunctions as IncludeStoredProcedures also needs to be set to true. Thanks to davidsk
* #22 Run the exclusion/inclusion regex's before the checking for table name clashes. Thanks to davidsk.

**What's new in v2.19.0:** [Release notes](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/releases/tag/v2.19.0)
* Include length of fields in comments. Thanks to Matt Slay.
* #1 Show tables in comments that are ignored due to not having a primary key. Thanks to beernutz.
* #12 Include extra constructors which include the contextOwnsConnection flag in the db context. Thanks to ErikEJ. Please note there are new constructors implemented in the database context, which you will need to implement if you have your own implementation.
* #4 Change primary keys with ROWGUIDCOL to be identity columns and not computed. Thanks to yyjdelete.
* #7 Customize interface name. Thanks to blyry.
* #8 Ability to override the default context constructor argument. Thanks to blyry.
* #10 Add configuration to switch between Nullable<T> and T?. Thanks to blyry.

**Whats new in v2.18.1:**

1.  Minor bug fix for case 147 regarding user defined table types and stored procedures. Thanks to _[mhwlng](https://www.codeplex.com/site/users/view/mhwlng)_

**Whats new in v2.18.0:**

1.  Case 158. Use correct case for table alias in case of case sensitive collation setting on database. Thanks to _Luoti_.
2.  Use an @ Symbol if default constraint contains a new line character.
3.  Case 173. ReadStoredProcReturnObject throws an exception if a parameter contains a user defined type. Thanks to _[AndyGJP](https://www.codeplex.com/site/users/view/andygjp)_.
4.  Case 177. bit with string as default value always returns true. Thanks to _[thbaan](https://www.codeplex.com/site/users/view/thbaan)_.
5.  Case 176. Adding Visual Studio Installer Setup Project to Solution causes issues. Thanks to _[bbieb](https://www.codeplex.com/site/users/view/bbieb)_.
6.  Case 174 Using DB "newsequentialid()" to help with indexing. Thanks to _[mbargar13](https://www.codeplex.com/site/users/view/mbargar13)_.
7.  Remove** Elements.StoredProcedures enum**, and replace it with ** IncludeStoredProcedures** boolean flag.
8.  Case 172. Minimise usings to the bare minimum required.
9.  Case 169. WCF flag does not add [DataContract] and [DataMember] to stored proc return model. Thanks to _[DontEatYellowSnow](https://www.codeplex.com/site/users/view/DontEatYellowSnow)_.

**Whats new in v2.17.2:**

1.  Regex schema filtering.
2.  Case 166. Remove "Elements.StoredProcedures" causes build errors. Thanks to _[bbieb](https://www.codeplex.com/site/users/view/bbieb)_.
3.  Support for HierarchyId.
4.  Prevent the use of tables which contain periods '.' as these are invalid within entity framework.
5.  Case 167. Fix ColumnFilter fully qualified name check is schema.table.columnName. Thanks to _[AndyGJP](https://www.codeplex.com/site/users/view/andygjp)_.

**Whats new in v2.17.1:**

1.  Case 162. Still using Async if TargetFrameworkVersion = "4.0". Thanks to _ cowpy520_.
2.  Case 163. Handle views and table names with periods. Thanks to _[flodpanter](https://www.codeplex.com/site/users/view/flodpanter)_.
3.  Changed NotNullable to be List<string> and include object. Thanks to _[philboyd](https://www.codeplex.com/site/users/view/philboyd)_.
4.  Include System.Collections.Generic if generating stored procedures.
5.  Finally sorted out Stored Procedure generation. You can now split out the interface/context/poco's with included stored procedures.
     For example, if you had 4 separate projects (extreme example) you can generate these with:
    *   **Configuration project:** ElementsToGenerate = Elements.PocoConfiguration;
    *   **Context project:** ElementsToGenerate = Elements.Context | Elements.StoredProcedures;
    *   **Entities project:** ElementsToGenerate = Elements.Poco | Elements.StoredProcedures;
    *   **Interface project:** ElementsToGenerate = Elements.UnitOfWork | Elements.StoredProcedures;

**Whats new in v2.17.0:**

1.  Case 156. Should get null instead of "NULL" for varchar DEFAULT NULL. Thanks to _[yyjdelete](https://www.codeplex.com/site/users/view/yyjdelete)_.
2.  Case 147: Add support for stored procedure user defined types. Thanks to _[mhwlng ](https://www.codeplex.com/site/users/view/mhwlng)_and _[Mathias](https://www.codeplex.com/site/users/view/MarvelX)_.
3.  Add Find and FindAsync methods to FakeDbSet. Thanks to _[SoichiSaito](https://www.codeplex.com/site/users/view/SoichiSaito)_.
4.  Changed the default for the IncludeExtendedPropertyComments to be InSummaryBlock so that if extended properties are present in the database, they provide intellisense for you.

**Whats new in v2.16.1:**

1.  Allow ColumnFilterExclude to target a specific Table.Schema.Column by including escaped dots in regex:
     "^Table.dbo.column$". Thanks to _[Paul Lively](http://www.codeplex.com/site/users/view/StormRider)_.
2.  Added support for EF6 Migration ContextKey. Thanks to _[ac_4](https://www.codeplex.com/site/users/view/ac_4)_.
3.  Case 154. Add precision and scale when using numeric parameters for stored procedures. Thanks to _[0v3rCl0ck](https://www.codeplex.com/site/users/view/0v3rCl0ck)_.
4.  Case 148: No new line after each property "public DbSet" in DbContext. Thanks to _[sankan1gb](https://www.codeplex.com/site/users/view/sankan1gb)_.

**Whats new in v2.16.0:**

1.  Case 130. A new exciting feature: Support for **multiple result sets** returned from stored procedures.
2.  Fix bug: Stored Procedure with Nullable DateTime2 has invalid cast. Thanks to _[Neal Culiner](https://visualstudiogallery.msdn.microsoft.com/site/search?f[0].Type=User&f[0].Value=Neal%20Culiner)_.
*   Mapping tables cannot include spaces in their name, so make them a regular table. Thanks to [_Andrey Stepanov Pro-Log_](https://visualstudiogallery.msdn.microsoft.com/site/search?f[0].Type=User&f[0].Value=Andrey%20Stepanov%20Pro-Log).
4.  Made it possible to create a many-to-many relationship with the same table on each side. Thanks to Jon Califf.
5.  Case 151. ZapPassword doesn't replace passwords that don't have a trailing semicolon. Thanks to _[Brad Westness](https://www.codeplex.com/site/users/view/bradwestness)_.
6.  Do not include excluded columns in POCO constructor. Thanks to _[Bacchus](https://www.codeplex.com/site/users/view/Bacchus)_.
7.  Case 127. Fix bug where @ was removed from stored proc C# reserved word parameter. Thanks to _[pinger](https://www.codeplex.com/site/users/view/pinger)_.
8.  Case 144. Code clean up and bug fix. Thanks to _[jeffinflection](https://www.codeplex.com/site/users/view/jeffinflection)_.
9.  Better handling for property name clashes in columns. E.g. [user_id], [UserId], [user id] would all map to UserId
10.  Implemened fake functionality for SaveChangesAsync()
11.  Case 140. Include <auto-generated /> in the generated code when outputting separate files. Thanks to _[NeilCross](https://www.codeplex.com/site/users/view/NeilCross)_ and _[GeoArion](https://www.codeplex.com/site/users/view/GeoArion)_.
12.  Case 53. Ignore read-only columns for determining mapping tables. Thanks to _[rvlieshout ](https://www.codeplex.com/site/users/view/rvlieshout)_and _[paultjls.](https://www.codeplex.com/site/users/view/paultjls)_
13.  Custom data annotations for ReverseNavigationProperty and ForeignKeys. Thanks to _[PetrettoS](https://www.codeplex.com/site/users/view/PetrettoS)_
14.  Corrected indent formatting of output

**Whats new in v2.15.2:**

1.  Make the FakeMyDbContext partial when MakeClassesPartial = true. Thanks to _[Police Officer](https://visualstudiogallery.msdn.microsoft.com/site/search?f[0].Type=User&f[0].Value=Police%20Officer)_.
2.  Case 140. Include <auto-generated /> in the generated code. Thanks to _[NeilCross](https://www.codeplex.com/site/users/view/NeilCross)_ and _[GeoArion](https://www.codeplex.com/site/users/view/GeoArion)_.
3.  Case 142. Handle composite foreign keys. Thanks to _[GeoArion](https://www.codeplex.com/site/users/view/GeoArion)_.
4.  Case 143. Add use of [DbFunctionDetails] attribute to specify schema name for TVF functions. Thanks to _[oatley](https://www.codeplex.com/site/users/view/oatley)_.

**Whats new in v2.15.1:**

1.  Fix bug with stored procedure nullable parameters. Thanks to _[DannyGB](https://www.codeplex.com/site/users/view/dannygb)_.

**Whats new in v2.15.0:**

1.  For NTEXT fields, use .IsMaxLength(). Thanks to _[lucwuyts](https://visualstudiogallery.msdn.microsoft.com/site/search?f[0].Type=User&f[0].Value=lucwuyts)_.
2.  Pass in false for the isFake parameter to WriteStoredProcFunctionSetSqlParameters when not generating a fake. Thanks to _[Sur1969333](https://visualstudiogallery.msdn.microsoft.com/site/search?f[0].Type=User&f[0].Value=Sur1969333)_.
3.  Ignore defaults we cannot interpret, such as "CREATE DEFAULT ..." (we would need SQL to C# compiler). Thanks to _[booler](https://www.codeplex.com/site/users/view/booler)_.
4.  Case 133. Use full path for System.Threading.Tasks.Task to avoid clashes with table name 'Task'. Thanks to _[DominikDito](https://www.codeplex.com/site/users/view/DominikDito)_.
5.  Case 89. **Use DbSet instead of IDbSet**. Thanks to _[0v3rCl0ck](https://www.codeplex.com/site/users/view/0v3rCl0ck)_.

**Whats new in v2.14.3:**

1.  Pluralize / Singularize just the last word if separated by underscore (schema_table) . Thanks to _[PetrettoS](https://www.codeplex.com/site/users/view/PetrettoS)_.
2.  Case 129. The Copyright use Western European Encoding for non-ascii char '©', and can not be recognized on other Encoding. I changed the copyright symbol to plain text. Thanks to _[yyjdelete](https://www.codeplex.com/site/users/view/yyjdelete)_.
    ![Copyright symbol](http://www.hicrest.net/images/copyright_symbol_source_control.png)
3.  Include schema name for enum definitions. Thanks to _[TheEdge3](https://visualstudiogallery.msdn.microsoft.com/site/search?f[0].Type=User&f[0].Value=TheEdge3)_.
4.  Include .HasColumnType("sql type") in the configuration mappings. Thanks to _[lucwuyts](https://visualstudiogallery.msdn.microsoft.com/site/search?f[0].Type=User&f[0].Value=lucwuyts)_.
5.  Added a parameterless constructor for the EntityTypeConfiguration classes. This is useful when you use your own context and use something like `modelBuilder.Configurations.AddFromAssembly(Assembly.GetExecutingAssembly());` when creating the model. Thanks to _[lucwuyts](https://visualstudiogallery.msdn.microsoft.com/site/search?f[0].Type=User&f[0].Value=lucwuyts)_.
6.  If MakeClassesPartial=true, include a ctor even if there is no ICollection to initialise, so the call is made to InitializePartial();. Thanks to _[lucwuyts](https://visualstudiogallery.msdn.microsoft.com/site/search?f[0].Type=User&f[0].Value=lucwuyts)_.

**Whats new in v2.14.2:**

1.  Case 128. Fixed Many-to-Many mapping for tables in different schemas. Thanks to _[cjmorelock](https://www.codeplex.com/site/users/view/cjmorelock)_.
2.  Include System.Data.SqlTypes if generating stored procedures as it's required for the INullable interface.

**Whats new in v2.14.1:**

1.  Handle stored procedure DBNull parameters. Thanks to _[rorourke](https://www.codeplex.com/site/users/view/rorourke)_.
2.  Handle stored procedure DBNull return values.
3.  Remove property restriction for HasDatabaseGeneratedOption. Thanks to _[fjrodriguez.](https://www.codeplex.com/site/users/view/fjrodriguez)_

**Whats new in v2.14.0:**

1.  Handle a string default using the SPACE() keyword. Thanks to _[BBauer42](https://www.codeplex.com/site/users/view/BBauer42)_.
2.  Case 125. Enable Computed Columns for type bool. Thanks to _[d1ner](https://www.codeplex.com/site/users/view/d1ner)_.
3.  Override Stored Procedure Return Types. Thanks to _[Leonard Lobel](https://lennilobel.wordpress.com/)_.
4.  Overloaded Stored Procedure Methods without procResult Output Parameter. Thanks to _[Leonard Lobel](https://lennilobel.wordpress.com/)_.
5.  Add enum property types support for columns. Thanks to _[Leonard Lobel](https://lennilobel.wordpress.com/)_.
6.  Added support for Azure databases. If the database is Azure, then sys.extended_properties is not used.
7.  Added support for Table Valued Functions. Thanks to _[Leonard Lobel](https://lennilobel.wordpress.com/)_. See the new variable **IncludeTableValuedFunctions**.
     The generator now produces strongly-typed wrappers for making TVF calls. They surface very much like stored procedures in the context, but the wrapper methods are implemented quite differently.
     Like stored procs, TVFs can be parameterized and can encapsulate custom server-side logic. But TVFs are also _composable_, while stored procs aren’t. Meaning a LINQ query against a stored proc executes the where clause of the LINQ query on the client, whereas a LINQ query against a TVF translates the where clause of the LINQ query into a WHERE clause in T-SQL to run on the server.
     If the stored proc has a WHERE clause, then that will be executed on the server, but will then get filtered down further on the client, meaning that unneeded data was returned from the server. If the TVF has a WHERE clause, then that will also be executed on the server, but it will then get filtered down even further on the server with an “outer” WHERE clause generated by EF, meaning that no unneeded data gets returned from the server.
     If you want to use this new feature, you must also install the **EntityFramework.CodeFirstStoreFunctions** Nuget Package created by _[Pawel Kadluczka (moozzyk) ex-EF team at Microsoft](http://www.codeplex.com/site/users/view/moozzyk)_. Source code and documentation is here [codefirstfunctions.codeplex.com](http://codefirstfunctions.codeplex.com/).
8.  Handle table names with underscores - singularise just the last word. i.e. Handle table names such as "IMPORTANT_THINGS" and just singuarlise the last 'word' to "ImportantThing". Thanks to _[David Gardiner](https://www.codeplex.com/site/users/view/flcdrg)_.
9.  Added full namespace to database static initializer line to prevent some users experiencing compiler errors. Thanks to _[Paul McIlreavy](https://www.codeplex.com/site/users/view/fallenidol)_.

**Whats new in v2.13.1:**

1.  Case 122. Bug Fix. Make use of the PrimaryKeyOrdinal for sorting when generating primary keys. Thanks to _[samiljan](https://www.codeplex.com/site/users/view/samiljan)_.
2.  Fixed bug. In cases where a column had multiple foreign keys, only one foreign key was used. Thanks to _[Christopher Stamm](https://www.codeplex.com/site/users/view/ChristopherStamm)_.

**Whats new in v2.13.0:**

1.  { get; internal set; } for stored generated fields has been changed to { get; set; }. In some situations you may want to assign it manually, and another when serializing across a WCF service. The ID is lost when serializing because it was marked internal. Thanks to _[fjrodriguez](https://www.codeplex.com/site/users/view/fjrodriguez)_.
2.  Bug fix: Exception was thrown when culture specific decimal separator was not '.'. Thanks to _[Andrew A. Evdokimov](https://visualstudiogallery.msdn.microsoft.com/site/search?f[0].Type=User&f[0].Value=Andrew%20A.%20Evdokimov)_.
*   Added the ability to specify base interfaces for the database context interface. See DbContextInterfaceBaseClasses. Thanks to [_DannyGB_](https://www.codeplex.com/site/users/view/dannygb "DannyGB").
4.  Check for not nullable stored procedure parameters, such as string and byte[].

**Whats new in v2.12.3:**

1.  Remove use of [GeneratedCodeAttribute] where not necessary.
2.  Case 108. Include the schema when calling stored procedures. Thanks to [_emdadgar2_](https://www.codeplex.com/site/users/view/emdadgar2 "emdadgar2").
3.  Case 109. Nullable uniqueidentifier with default value generates exception. Thanks to [_markuspeter_](https://www.codeplex.com/site/users/view/markuspeter "markuspeter").
4.  Case 107. Stored procedure return column name tidy up could bring all Null value. Thanks to _[disanxian](https://www.codeplex.com/site/users/view/disanxian)_.
5.  Case 106. Add support for async methods. Thanks to _[youngcm2](https://www.codeplex.com/site/users/view/youngcm2)_.
6.  Changed the stored procedure parameters to be nullable. Thanks to _Suraj Ramalingam_.
7.  Case 110. Do not remove stored procedure where it has no return fields. Thanks to [_emdadgar2_](https://www.codeplex.com/site/users/view/emdadgar2 "emdadgar2").

**Whats new in v2.12.1:**

1.  Case 101. SQL Server compact connection string only looks in current project. It now looks in all project paths for the SDF file, in a similar way to finding the app.config file for the connection string.
2.  Much faster TableSQL. Query plan cost is 97% vs 3%. Thanks to _Glenn Orr_.
3.  Much faster ForeignKeySQL. Query plan cost is 71% vs 29%.
4.  Unique indexes are now checked for. Previously, for tables without primary keys, all the NOT NULL columns used to be marked as a primary key. Now, if the table has a unique index, these unique index columns are used instead. However, the columns are still checked for being NOT NULL as entity framework will not allow a primary key to be made up of a column which can be NULLable.
5.  MakeClassesPartial flag now adds partial keyword to the stored procedure model classes.
6.  Added AdditionalContextInterfaceItems array to allow adding of extra functions to the db context interface.
*   Fix schema prepending for Stored Procedures. Thanks to [_Emanov_](https://www.codeplex.com/site/users/view/emanov "Emanov").
8.  Fix bug in MigrationStrategy when set to CreateDatabaseIfNotExists or DropCreateDatabaseIfModelChanges. Thanks to _Will_.
9.  Case 102. Stored procedures with no input parameters and all columns are nullable views cannot get populated in .cs. Thanks to _[disanxian](https://www.codeplex.com/site/users/view/disanxian)_.
10.  Calls to stored procedures are now placed in [square brackets] in case there are spaces in its name.
11.  Case 103. Check for column name C# reserved word name clashes. Thanks to _[swago](https://www.codeplex.com/site/users/view/swago)_.
12.  Do not include foreign keys which use composite keys.

**Whats new in v2.11.0:**

1.  Case 61. Allow excluding/modifying columns. Also permits you to run a function against each column to optionally modify the column properties (eg. to tweak the name of the generated property etc). Thanks to _[David Gardiner](https://www.codeplex.com/site/users/view/flcdrg)_.
*   Case 99. Add ability to specify additional using namespaces. Thanks to [_rorourke_](https://www.codeplex.com/site/users/view/rorourke "rorourke").
3.  Case 100. Apply GeneratedCodeAttribute to generated code. Thanks to _[David Gardiner](https://www.codeplex.com/site/users/view/flcdrg)_.

**Whats new in v2.10.2:**

1.  Case 93. Merge logic for foreignKey column matching, previously .col=null was possible. Thanks to _[AHewgill](https://www.codeplex.com/site/users/view/ahewgill)_.
*   StoredProcs that return nullable binary types generate invalid "ReturnModel" code. Thanks to [_WallyHDisplayName_](https://visualstudiogallery.msdn.microsoft.com/site/search?f%5B0%5D.Type=User&f%5B0%5D.Value=WallyHDisplayName).
3.  Case 96. Add a default for getutcdate(). Thanks to _[mbargar13](https://www.codeplex.com/site/users/view/mbargar13)_.
4.  Case 94. Missing "using DatabaseGeneratedOption = System.ComponentModel.DataAnnotations.Schema.DatabaseGeneratedOption;" when targeting Framework 4.5. Thanks to _[alexdeblasis](https://www.codeplex.com/site/users/view/alexdeblasis)_.
*   StoredProcedureRename was being ignored. Thanks to [_slyCzar_](https://social.msdn.microsoft.com/profile/slyczar/).
6.  Case 98. Corrected bridge table issue. Thanks to _[simooo985](https://www.codeplex.com/site/users/view/simooo985)_.

**Whats new in v2.10.1:**

*   Stored Procedure arguments that are C# reserved keywords need escaping. Thanks to [_Jimstr_](https://www.codeplex.com/site/users/view/jimstr).
*   Make mapping variables consistent during name clashes. An an edge case could cause different names for the reverse navigation as compared to the Map during name clashes. Thanks to [_FJRodriguez_](https://www.codeplex.com/site/users/view/fjrodriguez "FJRodriguez").
3.  Fix indentation when MakeClassesPartial is set.

**Whats new in v2.10.0:**

*   Auto Migrations. To enable set MigrationConfigurationFileName to a class name, "MyDbContextDBMigrationConfiguration" for example. This enabled Entity Framework to update the schema when it is deployed in production. Thanks to [_FJRodriguez_](https://www.codeplex.com/site/users/view/fjrodriguez "FJRodriguez").
2.  Remove use of uses_native_compilation column in Stored Procedure SQL to support older database (< 2014). Thanks to _[Nicholas Head](https://www.codeplex.com/site/users/view/nicholashead8485)_.

**Whats new in v2.9.1:**

1.  GetSqlDbType was missing some types (nvarchar, and uniqueidentifier). Thanks to _Wally_.
2.  Add in "using System.Linq" if Elements.StoredProcedures declared and not Elements.Context. Thanks to _Wally_.

**Whats new in v2.9.0:**

*   **Stored procedure support !**
    *   This includes the ability to retrieve the RESULT from stored procs, as well as the data. A result of 0 means success, any other value is an error.
    *   Include stubs for the stored procs in the FakeDbContext.
2.  Sort contents of HasForeignKey(...) by foreign key ordinal.
3.  Prevent creating maps where the left and right side of the map are the same table.
*   Use a try/catch for WCF projects. Thanks to [_FJRodriguez_](https://www.codeplex.com/site/users/view/fjrodriguez "FJRodriguez").
5.  Include examples of CustomPluralizationEntry. Thanks to _[Carrie Kroutil](https://www.linkedin.com/in/carriekroutil)_.
6.  Allow for manual setting of the targeted .Net framework version.

**Whats new in v2.8.3:**

1.  Added new setting **IncludeQueryTraceOn9481Flag** so that you are now in control if "OPTION (QUERYTRACEON 9481)" is appended to the SQL. SqlServer 2014 is known to appear frozen / take a long time when this file is saved. If it does, set this to true (however you will also need elevated privileges).
2.  Added new setting **DbContextBaseClass.** You can now specify what the base class for your DbContext class is. For example ASP.NET Identity use "IdentityDbContext<ApplicationUser>", or even go so far as a custom: IdentityDbContext<CustomUser, CustomRole, int, CustomUserLogin, CustomUserRole, CustomUserClaim>. Thanks to _Parag Shravagi_.
3.  Fixed bug: IndexOutOfRangeException thrown inside GetCurrentProject. Thanks to [_David Gardiner_](https://www.codeplex.com/site/users/view/flcdrg "David Gardiner").

**Whats new in v2.8.2:**

1.  This update is required to fix a problem with Sql Server 2014 as it freezes when obtaining the Foreign Keys. See [ here](https://entityframework.codeplex.com/SourceControl/changeset/6f4a59148c5c980d42d61bcc594a2837a236ef6f) for more info. The solution was to add **OPTION (QUERYTRACEON 9481)**. Thanks to [@ErikEJ](https://twitter.com/erikej) for the solution. 
     Using this option flag needs a higher SQL privilege, so you may experience:
    **User 'Your.Name' does not have permission to run DBCC TRACEON.**More info (requires sysadmin rights) [ http://spaghettidba.com/2013/02/08/using-querytraceon-in-plan-guides/](http://spaghettidba.com/2013/02/08/using-querytraceon-in-plan-guides/)

**Whats new in v2.8.1:**

1.  Bug fix: If property had _ appended, and is used as key, it breaks template generation. Thanks to [Nicholas Head](https://github.com/nicholashead).

**Whats new in v2.8.0:**

1.  Added a new flag: **AddUnitTestingDbContext**. If true, this will create a Fake DbContext and a FakeDbSet<T>. This will allow easy unit testing. Can't believe I never added this sooner. See the documentation [ Unit Testing](https://efreversepoco.codeplex.com/wikipage?title=Unit%20testing "what's new").

**Whats new in v2.7.0:**

1.  Fixed bug: Missing schema specification in ManyToMany tables. Thanks to Vtanman & [ Snajahi](https://www.codeplex.com/site/users/view/snajahi "Snajahi").
2.  Add a timeout when obtaining the schema info from a slow database. Thanks to [ DotNetWise](https://social.msdn.microsoft.com/profile/dotnetwise/ "DotNetWise").
3.  Changed table renaming to use a function. Thanks to [ DotNetWise](https://social.msdn.microsoft.com/profile/dotnetwise/ "DotNetWise").

********Whats new in v2.6.3:********

1.  Add IsUnicode(false) for the char/varchar columns. Thanks to [ Naomi N](https://www.codeplex.com/site/users/view/NaomiN).
2.  **Rollback a feature added in 2.5.1: **For database types such as Numeric(17,0), the C# type should resolve to something in the "int" family. Thanks to [Simmered](https://www.codeplex.com/site/users/view/simmered).

**Whats new in v2.6.2:**

1.  Include another namespace if Target framework is not 4.0. Thanks to [ NazmulRockOn](https://twitter.com/nazmulrockon).
2.  CR/LF in extended properties caused errors. Thanks to [ Simmered](https://www.codeplex.com/site/users/view/simmered).
3.  Use IsFixedLength() for char/nchar types. Thanks to [ Naomi N](https://www.codeplex.com/site/users/view/NaomiN).

**Whats new in v2.6.1:**

1.  Added the same extended properties comments facility for SQL CE. Thanks to [@ErikEJ](https://twitter.com/erikej)

**Whats new in v2.6.0:**

1.  It now reads the extended properties and can add them to the poco classes in comments. See the new IncludeExtendedPropertyComments flag which is an enumeration of

*   ExtendedPropertyCommentsStyle.None: No extended properties are shown.
*   ExtendedPropertyCommentsStyle.InSummaryBlock: extended properties are shown above field in a ///<summary> block.
*   ExtendedPropertyCommentsStyle.AtEndOfField: extended properties are shown at the end of the field in a comment block.

The **IncludeComments** flag is completely independent to ** IncludeExtendedPropertyComments**.

If you want completely comment free generate code, set IncludeComments = false, and IncludeExtendedPropertyComments = ExtendedPropertyCommentsStyle.None;

**Whats new in v2.5.1:**

1.  Move the call to tables.SetPrimaryKeys(); higher up. This allows support of tables with no primary keys to be able to be used. Thanks to _Javed_.
2.  For database types such as Numeric(17,0), the C# type should resolve to something in the "int" family. Thanks to _[simmered](https://www.codeplex.com/site/users/view/simmered)_.

****Whats new in v2.5.0:****

1.  Added option to strip and alter table names. Such as tblOrders to Orders, AB_Shipments to Shipments, etc. See **Table renaming** section.
2.  Added ability to switch off the Pluralization service.
3.  Added ability to use other Pluralization services, such as the SpanishPluralizationService as provided in the "**EF6.Contrib**" Nuget Package. If you are to use the SpanishPluralizationService, add the following to the top of your database.tt file: `<#@ assembly name="C:\<Your path here>\packages\EF6.Contrib.1.0.5\lib\net45\EntityFramework.Contrib.dll" #>` Changing the path to where your DLL is situated.

**Whats new in v2.4.1:**

1.   Fixed bug: When using .HasForeignKey(...) for multi-column keys, the columns should be listed in ordinal order. Thanks to [_Scott Hodges_](https://www.codeplex.com/site/users/view/ScottHodges).

**Whats new in v2.4.0**

1.  Removed use of System.Data.Entity.DLL from the installation template as it is no longer required for EF 6.
2.  Moved spatial types from System.Data.Spatial to System.Data.Entity.Spatial for EF 6.
3.  Singular names and camel casing configuration were accidentally combined by using the UseCamelCase boolean. Thanks to _[Rune Gulbrandsen](http://social.msdn.microsoft.com/profile/rune%20gulbrandsen)_.
4.  Added new flag **IncludeComments**. This controls the generation of comments in the output.
5.  Fixed bug in constructor where a UNIQUEIDENTIFIER column had default value. Thanks to _[gonglei](https://www.codeplex.com/site/users/view/gonglei)_.

**Whats new in v2.3.2**

1.  Singularize one-to-one Reverse Navigation. Thanks to _[StormRider](http://www.codeplex.com/site/users/view/StormRider)_.
2.  Bugfix for IsRowVersion() for timestamp columns. Thanks to _[StormRider](http://www.codeplex.com/site/users/view/StormRider)_.
3.  Do not append "m" to decimal value in poco ctor if default contains an unparsable value.

**********Whats new in v2.3.0:**********

1.  SQL Server Compact 4.0 support. Thanks to _[ErikEJ](https://www.codeplex.com/site/users/view/ErikEJ)_.

******Whats new in v2.2.1:******

1.  Add strings to be allowed as computed columns. Thanks to _[JBJBJB](https://www.codeplex.com/site/users/view/JBJBJB)_ and [BrhineScot.](https://www.codeplex.com/site/users/view/BrhineScot)
2.  Now includes callbacks during code generation. This means you can add attributes to classes, specify a base class, specify custom code within the class, and finally a call back for each column within the class. Thanks to _[SimplyFoolish](https://www.codeplex.com/site/users/view/SimplyFoolish)_. 
3.  OData doesn't support entities with geometery/geography types. Provided a flag to turn these off if entities are being generated from ODATA.  Thanks to _[SimplyFoolish](https://www.codeplex.com/site/users/view/SimplyFoolish)_. Flag is called DisableGeographyTypes.
4.  Fixed bug with the Pluralisation service. If your current culture was not en, then it would throw an exception. Thanks to _[ErikEJ](https://www.codeplex.com/site/users/view/ErikEJ)_.

**Whats new in v2.2.0:**

*   Now uses the .Net Pluralization service. Thanks to[_ James Manning_](https://www.codeplex.com/site/users/view/jmanning).
2.  Bug fixed when you have foreign keys between two tables where the FK/PK columns have spaces in the column name. Thanks to _Colin Smith_.
3.  Bug fixed. Solution Folders are not searched for config settings. Thanks to _[scaftw](https://www.codeplex.com/site/users/view/scaftw)_.
4.  Generate navigation property based on FK name. If there are two FK links to a table, the second link would appear as linkName1. This is now detected and both the FK properties will make use of the FK name. If only one FK is used, then the FK name is not appended to the table name. Thanks to _[saber_solomon](https://www.codeplex.com/site/users/view/saber_solomon)_.
5.  Sort the generated Reverse navigation and foriegn keys in POCO classes.

****Whats new in v2.1.0:****

1.  Fixed bug if default constraint was not in expected format. Thanks to _Filipe Fujiy_.
2.  Now detects name clashes with C# keywords.
3.  Added "System." to DateTime.Now(), etc to prevent clashes with table field names.
4.  "Configuration" class names are now configurable as "Mapping", "Map", etc.
5.  Added support for Spatial.DbGeometry and Spatial.DbGeography. Thanks to [_Simply Foolish_](https://www.codeplex.com/site/users/view/SimplyFoolish) and _[Jorge Bustos](mailto:jabustosp@gmail.com)._
6.  Can now have custom collection type for Navigation Properties. "ObservableCollection" for example. Thanks to [_Simply Foolish_](https://www.codeplex.com/site/users/view/SimplyFoolish).

****Whats new in v2.0:****

1.  Fixed issue when running 'Transform All T4 Templates' from Visual Studio Build Menu. _Thanks to [JRoselle](https://www.codeplex.com/site/users/view/SimplyFoolish)._
2.  Changing mappings during runtime is not possible/expensive. A specific DbModelBuilder can be used for each needed database schema. _Thanks to [ meixger](https://www.codeplex.com/site/users/view/meixger)._
3.  Added ability to detect and use .IsRowVersion().
4.  Added many-to-many mappings. The generated code now includes calls to .Map(). Therefore the generated code will be different to what you had previously in v1 if you have many-to-many table mappings in your database. Hence the revision change to v2.0.0 as I'm using [semantic versioning](http://semver.org/).

**Whats new in v1.12:**

1.  VARBINARY(MAX) is now correctly assigned to byte[]. _Thanks to [ Luke91577](http://visualstudiogallery.msdn.microsoft.com/site/search?f%5B0%5D.Type=User&f%5B0%5D.Value=Luke91577)_.
2.  Extending partial class support. Allow specification of file extension for partial classes (i.e. ".generated.cs"). _Thanks to [ AB_dreeve](https://www.codeplex.com/site/users/view/AB_dreeve)_.
3.  Fixes issues when targeting .NET 4. .NET 4.0 doesn't include the System.ComponentModel.DataAnnotations.Schema namespace, allow specification of TargetFrameworkVersion. _Thanks to [ AB_dreeve](https://www.codeplex.com/site/users/view/AB_dreeve)_.

**Whats new in v1.11:**

1.  Including views is now working. For a view to be included, at least one column must not be nullable. _Thanks to Delmo Carruzzo. _
2.  Added selective generation of components (Poco, Context, UnitOfWork, PocoConfiguration). You can now build entities in your Model project, and context, configuration, unit of work in your Data project.  _Thanks to kscelfo._
3.  Added PrependSchemaName flag. You can now control if the schema name is prepended to the table name.  _Thanks to kscelfo._

**Whats new in v1.10:**

1.  Added UseCamelCase flag to the tt file. You can now control if you want your table and column names CamelCase or left alone: i.e. FieldPersonOrder or field_person_order

**Whats new in v1.9.2:**

1.  Removed the Linq de-duplication code as it is now being done in SQL. The Linq version did not include the schema name when de-duplicating FK's.

**Whats new in v1.9.1:**

1.  Added DISTICT to the foreign key SQL. This prevents duplicates from appearing.
     They can appear with SQL such as:
    <div style="color: black; background-color: white;"></div>

**Whats new in v1.9.0:**

1.  It now has the ability to read connection strings from other config files/projects.
     It starts by looking at the local project for the named connection string in the following files:
    *   app.config
    *   web.config
    *   app.config.transform
    *   web.config.transform
    *   or edit the above list in the .tt and specify which file(s) to use

    If not found, it then looks for those files in all the projects within the solution.

**Whats new in v1.8.0:**

1.  Can now optionally generate separate files. See the new boolean flag ** GenerateSeparateFiles**.
2.  Removed the hard coded 300 second timeout. The timeout can be specified in the connection string.

**Whats new in v1.7.1:**

1.  Add support for DateTime2
2.  Add support for UnitOfWork and the repository pattern. This means you can now unit test your repositories. See the source code for examples.
3.  Add IDisposable to db context.

**Whats new in v1.7.0:**

1.  Add .HasPrecision(precision, scale) for fields that have scale. Thanks to @choudeshell

**Whats new in v1.6.0:**

1.  Enhance ReadSchema performance with early table exclusion.
2.  Now supports columns with symbols and punctuation.
3.  Handles decimal default values.

**Whats new in v1.5.1:**

1.  A bugfix for WCF. See issue [ https://efreversepoco.codeplex.com/workitem/4 ](https://efreversepoco.codeplex.com/workitem/4 "Issue 4")

**Whats new in v1.5.0:**

1.  Ability to add WCF(DataMember, DataContract attributes) support on Entity. Requested by [ spatemp](http://visualstudiogallery.msdn.microsoft.com/site/search?f[0].Type=User&f[0].Value=spatemp)

**Whats new in v1.4.1:**

1.  Foreign keys are only included if they point to a primary key.

**Whats new in v1.4.0:**

1.  If a field has a default contrainst of GetDate(), add DateTime.Now() in the ctor for the field.
2.  Add support for the datetimeoffset type, including support for the default constraint sysdatetimeoffset().
3.  Add Resharper naming comments.
4.  Mappings should be marked internal. Requested by [ Hobbes Pirakitti](http://visualstudiogallery.msdn.microsoft.com/site/search?f%5B0%5D.Type=User&f%5B0%5D.Value=Hobbes%20Pirakitti)
