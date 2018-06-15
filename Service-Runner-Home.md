Welcome to the ServiceRunner Documentation

The ServiceRunner helps to develop and test c# based windows services.

if the servicerunner.dll is included in your windows service project you can debug and start your service like a normal application. If the service is started as a windows service, now GUI is displayed or executed. The service behaves like normal. 


![Service GUI](https://github.com/DAVIDSystems/ServiceRunner/blob/master/Images/application.png)

Service Runner detects automatically if the application is started as a service or as application. 
If started under a debugger or as a normal application a windows-gui is displayed which allows to simulate the 'Start' and 'Stop' methods of a windows service. the application-window consists of a log windows so it's possible to display logmessages from every point in the code.

HowTo:

### 1. Add assembly to the windows service project

![Solution](https://github.com/DAVIDSystems/ServiceRunner/blob/master/Images/solution.png)

### 2. Update the Program.cs file in your service-project

```
using DigaSystem.ServiceRunner;

namespace ServiceRunnerTest
{
    static class Program
    {
        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        static void Main(string[] args)        {
            ServiceBaseEx[] ServicesToRun;
            ServicesToRun = new ServiceBaseEx[]
            {
                new TestService()
            };

            if (ServiceRunner.RunningAsService)
            {
                ServicesToRun.LoadServices();
            }
            else
            {
                ServicesToRun.StartServices();
            }
        }
    }
}
```

### 3. Inhertit service class from ServiceBaseEx instead of ServiceBase

```

using DigaSystem.ServiceRunner;

namespace ServiceRunnerTest
{
    public partial class TestService : ServiceBaseEx
    {
        public TestService()
        {
            InitializeComponent();
        }

        protected override void OnStart(string[] args)
        {
            LogMessage("Successfully started Test Service !");
        }

        protected override void OnStop()
        {
            LogMessage("Successfully stopped Test Service !");
        }   
     }
}

```

### 4. LogMessages

LogMessage(string msg) is a static function of the ServiceBaseEx, so you can call it in your service class directly or anywhere in your code like:
```
ServiceBaseEx.LogMessage(string msg);
```

### 5. System Requirements

* The projects are compiled with Visual Studio 2017
* The ServiceRunner projects runs on .NET 4.5
* The Assembly has no additional dependencies
* The TestService is set to .NET 4.6.2, but runs also with 4.5
* The project is inspired by Anderson Imes - ServiceProcess.Helpers
