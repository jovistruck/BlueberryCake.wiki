#Welcome to the BlueberryCake wiki!

###How it was all set up:
* IntelliJ Idea IDE with cucumber and gherkin plugins
* New Gradle Java Project in IntelliJ
* Add up gradle tasks and dependencies. The gradle test task will execute the the job.
* Create a common methods file under src/test/java/ calles StepBase. This will contain general REST API calls (GET,PUT,POST etc). 
* Under src/test/resources/features/, create the feature files
* Link the feature file steps to use the Rest Methods.
* Add the RunCukes as per https://github.com/cucumber/cucumber-java-skeleton/blob/master/src/test/java/skeleton/RunCukesTest.java

With modifications
```
@RunWith(Cucumber.class)
@CucumberOptions(strict = true, plugin = {"pretty", "json:build/reports/cucumber.json", "html:build/reports/"},
        features = "classpath:features"
)
public class RunCukesTest {

}
```






