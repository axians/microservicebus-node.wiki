```
   # On a SSH-session
   ## Look at syslogs
   sudo less -S /var/log/syslog.1
   ## Unzip and look at syslog
   sudo cat /var/log/syslog.4.gz | gzip -d - | less -S
   ## You can also grep this output by using :
   sudo cat /var/log/syslog | grep -v modemManager | less -S
   # On your local machine
   ## Fetch syslogs to local computer
   scp [user]@[hostname]:/var/syslog/syslog.1 /[destination]
```

[For "people" who forget all Less commands](https://gist.github.com/glnds/8862214)
