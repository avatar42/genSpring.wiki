For check-ins that might need a bit more detail than the simple check in message see below.

# genSpring 0.2.1 
Found some hard codes where left in so fixed those and added to complete regression tests that gen 2 sample projects from two sample sheets. The properties used are completely diff so any hard codes left behind going forward should cause these tests to fail. The first /genSpring/src/test/resources/genSpringTest.properties, uses values to make common files as close to what is in the static folder as possible to make using that project for prototyping and then updating the static folder as simple as possible. Also makes documenting easier as only has the 2 tabs.

The above means I added some things:
* Being able to pass bundle names to both GenSpring and Sheets2DB constructors.
* Wrapping java.nio.file.Paths calls to use parent if in target folder to deal with oddities running regression tests from Maven. See com.dea42.common.Utils.getPath(final String path, final String... more)
* Add gen a SQLite DB URL if db.url is blank in properties. See com.dea42.common.Db.getUrl(ResourceBundle bundle, String folder)
* Added some unit test launcher files to run a couple unit tests from the target folder to quick check changes before running the full test suite.

I also removed some no longer used or now generated files from the static folder.