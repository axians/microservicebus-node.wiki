### Using LESS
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

[For more Less commands](https://gist.github.com/glnds/8862214)

### Use this when you need to use the ethernet plug to connect to a meter such as MBus TCP:
```
nmcli con mod 'Wired connection 1' ipv4.addresses 192.168.0.10/24
nmcli con mod 'Wired connection 1' ipv4.method manual
nmcli con up 'Wired connection 1'
```