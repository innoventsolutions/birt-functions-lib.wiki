10/26/2022

Unit tests for birt-functions-lib, when run in eclipse (right-click on test-src -> Run As -> JUnit Test), all fail.  Most fail because:

```
java.lang.AssertionError: org.eclipse.birt.report.engine.api.UnsupportedFormatException: The output format HTML is not supported.
```

When examining the unit test in Run Configurations it can be seen that org.eclipse.birt.report.engine.emitter.html is not included in the Plug-in Dependencies and this is probably causing the error.  However that plugin is not required by birt-functions-lib and should not be included.  Therefore the unit tests should be in a separate project and not included in birt-functions-lib.

10/28/2022

I got the idea from this [stack-overflow question](https://stackoverflow.com/questions/44662161/how-to-efficiently-junit-test-eclipse-rcp-plugins) to use the JUnit Plug-in Test run configuration and then with experimentation I found that I could get all the unit tests but one to run successfully by manually selecting the plugins, selecting everything, and checking "Include required Plug-ins automatically while launching".  The only test that failed was AppendLibraryContentTest because Mockito wasn't doing what was expected.
