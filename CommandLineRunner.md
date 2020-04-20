* Command line runners are a useful functionality to execute the various types of code that only have to be run once, right after application startup.  
* FYI, Spring Batch relies on these runners in order to trigger the execution of the jobs.
```
@Order(value=2)
@Component
class ApplicationStartupRunnerTwo implements CommandLineRunner {
    protected final Log logger = LogFactory.getLog(getClass());
 
    @Override
    public void run(String... args) throws Exception {
        logger.info("ApplicationStartupRunnerTwo run method Started !!");
    }
}
```
