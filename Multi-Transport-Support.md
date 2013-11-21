### Configuring ServiceControl to use non-MSMQ Transports:

Here are the instructions on how to configure Pulse to use RabbitMQ.

1. Download this zip file for the relevant transport:
   * [RabbitMQ](https://s3.amazonaws.com/Service.Control/RabbitMQ.zip) (see [notes](#rabbitmq))
   * [ActiveMQ](https://s3.amazonaws.com/Service.Control/ActiveMQ.zip)
   * [SQL Server](https://s3.amazonaws.com/Service.Control/SqlServer.zip)
   * [Windows Azure Storage Queues](https://s3.amazonaws.com/Service.Control/WindowsAzureStorageQueues.zip)
   * [Windows Azure ServiceBus](https://s3.amazonaws.com/Service.Control/WindowsAzureServiceBus.zip)
* Stop the ServiceControl service (from an admin cmd line, run ```net stop Particular.ServiceControl```)
* Unzip the file content to ```C:\Program Files (x86)\Particular Software\ServiceControl``` (assuming you used the default install location)
* Open ServiceControl.dll.config in notepad and locate:    
   ```
   <connectionStrings>
       <add name="NServiceBus/Transport" connectionString="type connection string here" />
   </connectionStrings>
   ```
* Update the ```"type connection string here"``` text above with the correct connection string for your transport
* Save ServiceControl.dll.config
* The necessary queues for ServiceControl in the desired transport need to be created. This can be done by uninstalling and re-installing the ServiceControl service.
   * To uninstall the ServiceControl service, from a command line with administrator privileges, run the following command: 
      ```
      NServiceBus.Host.exe -uninstall -serviceName="Particular.ServiceControl"
      ```
   * Re-Install the ServiceControl service by running: 

      ```
      NServiceBus.Host.exe -install -serviceName="Particular.ServiceControl" -displayName="Particular ServiceControl" -description="Particular Software ServiceControl for NServiceBus (version 1.0.0)"
      ``` 

   * Start the ServiceControl service by running: ```"net start Particular.ServiceControl"```
   * Ensure Particular.ServiceControl windows service has started and is functioning properly (try to access the main HTTP API URI exposed by ServiceControl, e.g. do an HTTP GET on [http://localhost:33333/api](http://localhost:33333/api)

### Notes:

<a name="rabbitmq"></a>
#### RabbitMQ:
* If you are using RabbitMQ version 3.0.4, use Rabbit.Client version 3.0.4 instead of the attached which is version 3.2.1.0

**Inform [ServicePulse Beta team](mailto:pulsebeta@nservicebus.com) of any issues**
