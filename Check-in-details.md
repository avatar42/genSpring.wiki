For check-ins that might need a bit more detail than the simple check in message see below.

# Version 0.4.1
Add Watchlist as regression test

"sheet.tabs" can now be tab or table names

Add option to stop endToEnd tests if there are issues creating the DB instead of failing much later.

fix bug in getTestString() and getTestEmailString()

# Version 0.4.0
Phase 2 GenSpring: needs to deal with foreign keys in tables. #5

Fix issue with user foreign key

Add hiding of accounts and user object parent tables when not logged in as admin.

# Version 0.3.0
* A **major** refactor to make account table / object use the common table and code generators instead of static files and have the code generator use form beans instead of POJOs in the edit flows the way account had.
* Separated account and login code more
* Some tests were added.
* Upgraded the version of beanUtils used to sort a Dependabot alert
* The beanEquals option has been forced true since mock testing requires input objects to have an equals() method
* Added option arguments to Utils.getProp() methods
* Added static key for common message keys to MessageHelper to help avoid typos.
* Made usage of column names from the properties case insensitive
* Switch to use DatabaseMetaData instead of ResultSetMetaData for getting column details form the DB
* Changed some variable names to be more readable and remove some unneeded conversions

Note maven install runs regression tests that that generate up to 4 sample web apps using different sets of options. 2 Against SQLite and 1 each against MySQL and SQL server DBs if they exist. Set enabled=false in their properties files (in /genSpring/src/test/resources) to skip. As part of testing, regression tests are run on all sample apps generated.

### closes issues:
* GenSpring: Need user edit process #4
* Both: Change table IDs from integers to longs #6 (note SQLite now only uses ints for IDs)
* Add SQL Server regression test #10 (GenSpring tests added)
* Sheet2DB:Add option to tack on created and last modified columns to DBs #20
* GenSpring:Add option to designate and use created and last modified columns to in DB #21
* GenSpring: change edit pages to use forms instead of POJOs #23



# Version 0.2.1 
Found some hard codes where left in so fixed those and added to complete regression tests that gen 2 sample projects from two sample sheets. The properties used are completely diff so any hard codes left behind going forward should cause these tests to fail. The first /genSpring/src/test/resources/genSpringTest.properties, uses values to make common files as close to what is in the static folder as possible to make using that project for prototyping and then updating the static folder as simple as possible. Also makes documenting easier as only has the 2 tabs.

The above means I added some things:
* Being able to pass bundle names to both GenSpring and Sheets2DB constructors.
* Wrapping java.nio.file.Paths calls to use parent if in target folder to deal with oddities running regression tests from Maven. See com.dea42.common.Utils.getPath(final String path, final String... more)
* Add gen a SQLite DB URL if db.url is blank in properties. See com.dea42.common.Db.getUrl(ResourceBundle bundle, String folder)
* Added some unit test launcher files to run a couple unit tests from the target folder to quick check changes before running the full test suite.

I also removed some no longer used or now generated files from the static folder.