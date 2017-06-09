![](https://user-images.githubusercontent.com/28784768/26990188-6722c7f8-4d1b-11e7-9393-5660ff33ae1b.png)
## What is FitNesse? 

FitNesse is a wiki web server that is used as a tool for specifying and verifying application acceptance criteria. To learn more about this tool click [HERE](http://fitnesse.org/FitNesse.UserGuide).

## Run FitNesse
FitNesse comes preloaded in our epitope service package. You can see it as a directory inside your service-epitope directory. In order to use Fitnesse to write your own tests follow these simple steps.
1. Navigate to the fitness directory
```
cd fitnesse
```
2. Issue the following maven command from inside the fitnesse directory
```
mvn exec:java
```
3. FitNesse should then be accessible here http://localhost:48082

![](https://user-images.githubusercontent.com/28784768/26990067-01574f7a-4d1b-11e7-9790-0794cc989d77.png)

**Note:** In order for FitNesse to work you must ensure that the epitope service is running on your local machine. Refer to the *B: Deployment for Local Development* page in the sidebar on the right to find out how to get the service running.

Thats it! You can freely edit the FitNesse page to ensure your DPB1 epitope service is running as it should. 



