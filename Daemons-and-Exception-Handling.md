There are certain considerations when creating a Ruby Daemon that you must take into account when dealing with errors in your code. This could be anything from bad `require` statements, to syntax errors, to genuinely unhandled conditions. If these things happen, your Ruby service will fail to start and you won't know why.

### Safety Tip #1 - Wrap your Daemon in an Exception clause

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

At the very least, this will catch any obvious errors, such as a syntax error, when you launch your service. Your handling may vary, but this will at least show the backtrace. Not that the Windows Event Log will show that your service failed to start, but it will not display the backtrace explaining why it failed.