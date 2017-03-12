There are certain considerations when creating a Ruby Daemon that you must take into account when dealing with errors in your code. This could be anything from bad `require` statements, to syntax errors, to genuinely unhandled conditions. If these things happen, your Ruby service will fail to start and you won't know why.

### Tip #1 - Wrap your Daemon in an Exception clause

I typically write a Daemon like this:

```
begin
  require 'rubygems'
  require 'win32-daemon'

  class MyDaemon < Win32::Daemon
    # My stuff here
  end
rescue Exception => err
  File.open(some_file, 'a'){ |fh| fh.puts "Win32::Daemon failure: #{err}" }
  raise
end
```

At the very least, this will catch any obvious errors, such as a syntax error, when you launch your service. Your handling may vary, but this will at least show the backtrace. Note that the Windows Event Log will show that your service failed to start, but it will not display the backtrace explaining why it failed.

### Tip #2 - Dealing with Recovery Options

By default the Daemon class will ensure that the `SERVICE_STOPPED` signal gets reported to the Windows service controller. Normally this is fine, but it does prevent automatic recovery options from working. This is because Windows only recognizes a service failure if it does NOT receive the `SERVICE_STOPPED` signal.

If you want to set custom recovery options you will need to prevent that signal from getting sent. To do that you will need to combine `rescue` with `exit!` within your service_main method like so:

```
class MyDaemon
  def service_main
    while running?
      # Do stuff
    end
  rescue Exception => err
    # Do stuff with err
    exit!
  end
end
```



