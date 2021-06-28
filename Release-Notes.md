Originally for check-ins that might need a bit more detail than the simple check in message but becoming more of a Release Note page.

# Version 0.7.2

Closed / added:
* Sort issue between MySQL versions #69
* Fix issue with non String header #70
* Fix sign up issue #71
* Change tests #72
* Add support for boolean fields #73
* Make Selenium tests headless #74
* Fix issue with message file encoding #75
* Bump mybatis from 3.4.5 to 3.5.6

[Changed Files](https://github.com/avatar42/genSpring/blob/master/changes.lst)

# Version 0.7.1

Closed / added:
* GenSpring: add search option #22
* Fix pagination issue #53
* Change current search to advanced search and make list page use jquery datatables #55
* Sort issue with DB connection failing because of DamnSillyTime creating multiple defs for a time zone #67
* Added Spanish lang file.

# Version 0.7.0
A checkpoint check in. All tests pass, of course, but still needs some final tweaking before I'll close the related issues. There is a fair bit of commented out code to indicate where things changed and how that will be removed in the next check in.
* Changed the list page to use [jQuery Datatables](https://datatables.net/reference/index) with a simple all text fields ORed search
* Previous search page is now the advanced search page supporting ANDing or ORing all filled in fields
* Added reset button to search page
* Changed text search to no longer add % before and after passed text so you can now do an equals string search
* Enhanced search backend to sub object fields
* Fixed some formatting issues with language files (though some of these seem to reappeared after check in)
* Changed some column names to avoid possible keyword conflicts with currently unsupported DBs I may want to add later
* Made tables fill more of the screen on larger screens
* Fixed some HTML formatting to make changes easier to see after a page format
* Moved screenshots of failed web tests to target folder to simplify clean up

# Version 0.6.4
Closed
* Ignore check for number of rows or columns found if not defined. #52
* Add display name to Account table #51
* Maintain tab order in DB #50

# Version 0.6.3
Closed
* Move to linux dev env #49
* Add check for missing label properties in regression tests. #48

# Version 0.6.2
Closed
* Switch GenSpring to see configured column name as userId field #46
* Fail fast if unable to make connection to DB #47

More done / Mostly in
* Added more comments to README.md
* Made property keys more consistent changing most uses of tab names to table names so tabs with spaces in names to not break things.
* Added toString() to SearchSpecification for debugging
* Added more comments and debug code.
* Add better validation of imported data #42

# Version 0.6.1
Closed
* Sheets2DB dump SQL to recreate DB to Scripts folder #44
* Add more tests for Sheets2DB handling of data types #43
* Upgrade to bootstrap version 4 #39
* Improve error display #45

More done / Mostly in
* Add date picker to edit and search pages #38
* GenSpring: add search option #22
* Add better validation of imported data #42

Also
* Added genSpring.tomcatPort property to override default cargo port
* Cleaned up some class comment headers
* added app version to footer

# Version 0.6.0
* Add more search and pagination functions.
* Move MockBase mostly to a template.

# Version 0.5.6
* Closed Add way to store custom files for and app. #37 - files in static/**[bundleName]** will copied to the folder indicated by the property **genSpring.outdir** before generating of app starts.
* Added backend for GenSpring: add search option #22

# Version 0.5.5
* Closed Issue with SQLite dates #36

See [Stackoverflow:How do DATETIME values work in SQLite?](https://stackoverflow.com/questions/17227110/how-do-datetime-values-work-in-sqlite)
While adding search I found dates being stored as Integers (the way Sheets2DB was doing it in version 0.5.4 and before) was not always working correctly. For example 2020-01-02 00:00:00.0 night be returned as 2020.

Switching to the technically not supported DATETIME works with the exception that empty strings cause a parsing exception. So Sheets2DB will also convert empty strings to nulls. If using GenSpring on a SQLite DB storing dates some other way will require converting the DB manually.

# Version 0.5.4
* Upgraded Spring Boot from 2.1.3 to 2.3.4
* Upgraded Junit form 4.12 to 4.13.1

# Version 0.5.3

* Fixed some issues with src/main/resources/base/README.md.vm
* Changed Java2VMTest so vm to Java test run without need of gened apps and Java to vm tests auto skip if gened apps files not available to test against and added tests.
* Fixed BaseConstraintValidator.isNew() to not log a warning on objects the null ids.
* Added idparse to Velocity template vars for use like this ${idCls} id = ${idCls}.${idparse}(String);
* Added method String getPathAsString(final String path, final String... more) to Utils.java.vm
* Added method Path createFile(String baseDir, String relPath, boolean deleteFirst) to Utils.java.vm
* Added method void deletePath(Path path) throws IOException to Utils.java.vm

# Version 0.5.2
### Closed issues 
* Add auto doc feature #27 - most pages have linked screen shots. Added app description and auto gen of files list page. Will add new pages going forward.
* Use Velocity templates where can. #28 - calling done though will probably add more templates later as features are added.
* Pull genSpringVersion from pom.xml #34 -  the default version for a generated app is set from the GenSpring pom version. "-SNAPSHOT" is removed if there. For example "<version>0.5.2-SNAPSHOT</version>" yields 0.5.2

# Version 0.5.1
### Closed issues 
* Change default app version from 1.0 to GenSpring.genSpringVersion #30
* merge property keys #31 - New common class of CommonMethods added
* Add check pom version matches genSpringVersion #32 - though opened Pull genSpringVersion from pom.xml #34
* Add app description to pom and landing page. #33 - app.description in properties, defaults to ""
### updated issues
* Use Velocity templates where can. #28 - Fixed up some unconverted bits in the templates checked in with Version 0.5.0

# Version 0.5.0
Another major refactor
* Moved to lombok annotations to drastically reduce code in beans and forms. (And the code to generate them.) **Note this means -toString is ignored and is always true now.** 
* Converted all the "static" java files to Velocity templates. **Note this required moving the tree into the main resources tree.**
* Also added methods and tests for conversion of templates to files and files to templates. The reverse template methods make it easier to import prototyping changes made to a gened app back into templates. 

# Version 0.4.1
* Added Watchlist as regression test
* "sheet.tabs" can now be tab or table names
* Added option to stop endToEnd tests if there are issues creating the DB instead of failing much later.
* Fixed bug in getTestString() and getTestEmailString()

# Version 0.4.0
* Phase 2 GenSpring: needs to deal with foreign keys in tables. #5
* Fixed issue with user foreign key
* Added hiding of accounts and user object parent tables when not logged in as admin.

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

**Note maven install runs regression tests that that generate up to 4 sample web apps using different sets of options. 2 Against SQLite and 1 each against MySQL and SQL server DBs if they exist. Set enabled=false in their properties files (in /genSpring/src/test/resources) to skip. As part of testing, regression tests are run on all sample apps generated.**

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