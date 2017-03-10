# How to Create Your Own Ruby Service

To create your own Ruby service you need to define a custom subclass of the `Win32::Daemon` class. Below is a basic outline. Note that I explicitly `require 'rubygems'` here because the service will not pick up your local gem environment since it is not running from a shell.

```
require 'rubygems'
require 'win32-daemon'

class MyDaemon < Win32::Daemon
 ...
end

MyDaemon.mainloop
```

A service has several "hooks" that it looks for, an interface that is defined by Microsoft. If you define these methods, they will be invoked by the service depending on the state. The hooks are:

* service_init
* service_main
* service_start
* service_stop
* service_pause
* service_resume

Of these, the only one that is effectively mandatory is the `service_main` method. This serves as the "mainloop" of your service. You create this mainloop by using the internal `running?` method in a `while` loop within the `service_main` method. This is the core of your service. For example:

```
class MyDaemon < Win32::Daemon
  def service_main
     while running?
       # Your code here
     end
  end
end
```

As you may have guessed, the `service_start` method is called when the service starts. A service starts by pressing the "start" button in the Services UI, or by using a powershell command. Services can also be configured to automatically start when the operating system boots.

Likewise, the `service_stop` method is called when the service stops. Note that this does not cover stops caused by a code crash, but rather an explicit stop signal received via the Services UI (i.e. the "stop" button) or a powershell command.

```
require 'logger'

class MyDaemon < Win32::Daemon
  def log
    @log ||= Logger.new("C:/my_log.txt")
  end

  def service_start
    log.info("Service starting...")
  end

  def service_main
    while running?
      # Your code here
    end
  end

  def service_stop
    log.info("Service stopping...")
  end
end
```
Note that it is not required for you to create your own hooks for these methods. You can still start and stop a service without defining these methods. It just means that nothing special will happen (beyond the starting and stopping) when it receives those signals.

There are also hooks for `service_pause`, which pauses the service without actually stopping it, and `service_resume`, which resumes a paused service. However, in practice these are rarely defined.

The `service_init` hook runs prior to entering your mainloop. Any setup code you need to run before the service actually starts should be put into this method. If you put setup code directly in the `service_main` method it could cause the service to timeout and fail before it ever has the chance to start. The Microsoft Service API mandates that the service must start within 10 seconds or a timeout will occur.

```
class MyDaemon < Win32::Daemon
  def service_init
    # Do prep work here
  end

  def service_main
    # Put mainloop here
  end
end
```

Finally, calling `MyDaemon.mainloop` is what puts the Daemon into a loop.

### See Also

[Daemons and Exception Handling](https://github.com/djberg96/win32-service/wiki/Daemons-and-Exception-Handling)