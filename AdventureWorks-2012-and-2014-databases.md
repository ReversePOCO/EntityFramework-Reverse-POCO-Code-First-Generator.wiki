Some people have trouble reverse engineering the AdventureWorks database. This is due to it using the HIERARCHYID type.
If some of the tables you want to reverse engineer makes use of the HIERARCHYID type, then you need to install a version of entity framework that supports this. Please see [HierarchyId](https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator/wiki/HierarchyId).

Here is a working demo of an application that reverse engineers both the AdventureWorks 2012 and 2014 databases:
[AdventureWorksDemo.zip](http://www.hicrest.net/AdventureWorksDemo.zip)