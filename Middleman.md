If you use [middleman](http://middlemanapp.com/) with
direnv, and use the layout ruby directive in your
.envrc, add this to you config.rb:

```ruby
config[:file_watcher_ignore] << /^\.direnv/
```

Without this config file, middleman is going to scan all your gem files under
the "./.direnv/" folder and it slows builds down.