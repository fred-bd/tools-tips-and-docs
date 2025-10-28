```sh

# WSL ip
ip addr | grep eth0

# PowerShell
netsh interface portproxy show v4tov4 `

netsh interface portproxy add v4tov4 `
  listenaddress=<windows_local_ip> `
  listenport=<listen_port_on_windows> ` # Any unused port number
  connectaddress=<wsl_internal_ip> `
  connectport=<ssh_service_port>  

netsh advfirewall firewall add rule `
name="<any_name>" `
dir=in `
action=allow `
protocol=TCP `
localport=<listen_port_on_windows>
```

### Configure the hosts file in windows

For example
```
# file: C:\Windows\System32\drivers\etc\hosts

# For K3s to work with --tls-san properly you need to add localhost 
# localhost name resolution is handled within DNS itself.
127.0.0.1       localhost
::1             localhost

172.29.169.112 bede-apps.com
```