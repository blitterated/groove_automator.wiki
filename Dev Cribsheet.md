# Groove Automator Dev Cribsheet

### darkhttpd

[`darkhttpd` GitHub - emikulic/darkhttpd](https://github.com/emikulic/darkhttpd)
[`darkhttpd` Homepage]()

Make sure your in the GrooveScribe repo directory

Run `darkhttpd` in foreground to serve GrooveScribe

```sh
darkhttpd . --port 8080 --addr 127.0.0.1
```

Run `darkhttpd` in background to serve GrooveScribe

```sh
darkhttpd . --port 8080 --addr 127.0.0.1
```


------------------------------------------------------------


### Gems used for debug

* byebug
* pry-byebug
* ruby/debug


------------------------------------------------------------

### Custom and aliased commands for ruby/debug

* [definition: `SessionCommand`](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L89)
* [definition: `@commands`](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L133)
* [definition: `register_command`](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L457)
* [definition: `register_default_command`](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L467)
* [definition: `process_command`](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L1143-L1169)
* [definition: ``](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L)
* [definition: ``](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L)
* [definition: ``](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L)
* [definition: ``](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L)
* [definition: ``](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L)
* [definition: ``](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L)
* [definition: ``](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L)
* [definition: ``](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L)
* [definition: ``](https://github.com/ruby/debug/blob/master/lib/debug/session.rb#L)


SessionCommand = Struct.new(:block, :repeat, :unsafe, :cancel_auto_continue, :postmortem)

@commands = {}

private def register_command *names,
                             repeat: false, unsafe: true, cancel_auto_continue: false, postmortem: true,
                             &b
  cmd = SessionCommand.new(b, repeat, unsafe, cancel_auto_continue, postmortem)

  names.each{|name|
    @commands[name] = cmd
  }
end
------------------------------------------------------------


Create and run container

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

```sh
cd /src
```

```sh
pry -r ./groove_automator.rb

./run_pry -p

GrooveBag.groove_
```



