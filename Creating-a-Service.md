# How to Create Your Own Windows Service

To create your own service with Ruby you need to define a custom subclass of the `Win32::Daemon` class. Below is a basic outline. Note that I explicitly require rubygems here because the service will not pick up your local gem environment since it is not running from a shell.

```
require 'rubygems'
require 'win32-daemon'

class MyDaemon < Win32::Daemon
 ...
end
```

A service has several "hooks" that it looks for, an interface that is defined by Microsoft. If you define these methods, they will be invoked by the service depending on the state. The hooks are:

* service_init
* service_main
* service_start
* service_stop
* service_pause
* service_resume



