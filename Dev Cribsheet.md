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

