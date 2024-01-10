# Groove Automator Dev Cribsheet

### darkhttpd

* [`darkhttpd` GitHub - emikulic/darkhttpd](https://github.com/emikulic/darkhttpd)
* [`darkhttpd` Homepage]()

Make sure you're in the GrooveScribe repo's directory

Run `darkhttpd` in foreground to serve GrooveScribe

```sh
darkhttpd . --port 8080 --addr 127.0.0.1
```

Or run `darkhttpd` in background to serve GrooveScribe

```sh
darkhttpd . --port 8080 --addr 127.0.0.1
```


------------------------------------------------------------


### Gems used for debugging in Pry

* byebug
* pry-byebug
* ruby/debug


------------------------------------------------------------


### Create and run container

```sh
docker run -it \
  --mount type=bind,source="$(pwd)",target="/src" \
  --name groove-automator \
  chruby-dde-3.3
```

Start container

```sh
docker start -ai groove-automator
```

Change to `/src` directory (__TODO__: add to `Dockerfile`)

```sh
cd /src
```

Run Pry and load Groove Automator

```sh
pry 
```

```ruby
load './groove_automator.rb'
```


------------------------------------------------------------

### `ruby/debug` command processing as of [v1.9.1](https://github.com/ruby/debug/commit/9de0ff46faeea73aed27bb090ee052db8fb74c14)

[How `Session` is created and set](https://github.com/ruby/debug/blob/9de0ff46faeea73aed27bb090ee052db8fb74c14/lib/debug/session.rb#L2274-L2281)

```ruby
class << self
  define_method :initialize_session do |&init_ui|
    DEBUGGER__.info "Session start (pid: #{Process.pid})"
    ::DEBUGGER__.const_set(:SESSION, Session.new)
    SESSION.activate init_ui.call
    load_rc
  end
end
```

[How `Session` is referenced](https://github.com/ruby/debug/blob/9de0ff46faeea73aed27bb090ee052db8fb74c14/lib/debug/session.rb#L2308-L2318)

```ruby
#...
          ::DEBUGGER__::SESSION.add_preset_commands path, File.readlines(path)
        end
      elsif !rc
        warn "Not found: #{path}"
      end
    }

    # given debug commands
    if CONFIG[:commands]
      cmds = CONFIG[:commands].split(';;')
      ::DEBUGGER__::SESSION.add_preset_commands "commands", cmds, kick: false, continue: false
#...
```

[definition of `SessionCommand`](https://github.com/ruby/debug/blob/9de0ff46faeea73aed27bb090ee052db8fb74c14/lib/debug/session.rb#L89)

```ruby
SessionCommand = Struct.new(:block, :repeat, :unsafe, :cancel_auto_continue, :postmortem)
```

[definition of `@commands`](https://github.com/ruby/debug/blob/9de0ff46faeea73aed27bb090ee052db8fb74c14/lib/debug/session.rb#L133)

```ruby
@commands = {}
```

[definition of `register_command`](https://github.com/ruby/debug/blob/9de0ff46faeea73aed27bb090ee052db8fb74c14/lib/debug/session.rb#L457-L465)

```ruby
private def register_command *names,
                             repeat: false, unsafe: true, cancel_auto_continue: false, postmortem: true,
                             &b
  cmd = SessionCommand.new(b, repeat, unsafe, cancel_auto_continue, postmortem)

  names.each{|name|
    @commands[name] = cmd
  }
end
```

[definition of `register_default_command`](https://github.com/ruby/debug/blob/9de0ff46faeea73aed27bb090ee052db8fb74c14/lib/debug/session.rb#L467-L1141)

```ruby
# too big to list
```

[definition of `process_command`](https://github.com/ruby/debug/blob/9de0ff46faeea73aed27bb090ee052db8fb74c14/lib/debug/session.rb#L1143-L1182)

```ruby
def process_command line
  if line.empty?
    if @repl_prev_line
      line = @repl_prev_line
    else
      return :retry
    end
  else
    @repl_prev_line = line
  end

  /([^\s]+)(?:\s+(.+))?/ =~ line
  cmd_name, cmd_arg = $1, $2

  if cmd = @commands[cmd_name]
    check_postmortem      if !cmd.postmortem
    check_unsafe          if cmd.unsafe
    cancel_auto_continue  if cmd.cancel_auto_continue
    @repl_prev_line = nil if !cmd.repeat

    cmd.block.call(cmd_arg)
  else
    @repl_prev_line = nil
    check_unsafe

    request_eval :pp, line
  end

rescue Interrupt
  return :retry
rescue SystemExit
  raise
rescue PostmortemError => e
  @ui.puts e.message
  return :retry
rescue Exception => e
  @ui.puts "[REPL ERROR] #{e.inspect}"
  @ui.puts e.backtrace.map{|e| '  ' + e}
  return :retry
end
```

### Alias & Custom commands for ruby/debug

#### Monkey patch `DEBUGGER__::Session` and register commands

# 🐵🩹

```ruby
def register_my_command *names, :repeat, :unsafe, 
                        :cancel_auto_continue, :postmortem,
                         &b
  register_command *names, repeat, unsafe, 
                   cancel_auto_continue, postmortem,
                   &b
end

def clone_commands
  Marshal.load(Marshal.dump(@commands))
end
```

#### Add `nl` command. It combines both `n[ext]` and `i[nfo] l[ocals]`

[`n[ext]` definition](https://github.com/ruby/debug/blob/9de0ff46faeea73aed27bb090ee052db8fb74c14/lib/debug/session.rb#L481-L490)
[`i[nfo]` definition](https://github.com/ruby/debug/blob/9de0ff46faeea73aed27bb090ee052db8fb74c14/lib/debug/session.rb#L766-L849)
[`i[nfo] l[ocals]` definition](https://github.com/ruby/debug/blob/9de0ff46faeea73aed27bb090ee052db8fb74c14/lib/debug/session.rb#L830-L831)

SessionCommand settings _(* means default is used)_:

| Context                           | `:repeat` | `:unsafe` | `:cancel_auto_continue` | `:postmortem` |
|:--------------------------------- | --------- | --------- | ----------------------- | ------------- |
| `register_command` defaults       |  `false`  |  `true`   |         `false`         |    `true`     |
| `register_default_command`:`next` |  `true`   |  `true`*  |         `true`          |    `false`    |
| `register_default_command`:`info` |  `false`* |  `false`  |         `false`*        |    `true`*    |

```ruby
register_my_command 'nl' do |arg|

  # TODO: `next` can take an int arg, and `info` can take a regex arg
  
  # Run to next line
  next_line = "next"
  next_line += " #{next_arg}" unless next_arg.nil? or next_arg.empty?
  process_command next_line

  # Show local variables
  info_locals_line = "info locals"
  info_locals_line += " #{info_locals_arg}" unless info_locals_arg.nil? or info_locals_arg.empty?
  process_command info_locals_line
end
```