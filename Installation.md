### Requirements

- [Go](https://golang.org/)

### Linux

- `git clone https://github.com/edoardottt/scilla.git`

- `cd scilla`

- `go get`

- `sudo make linux` (to install)

- Edit the `~/.config/scilla/keys.yaml` file if you want to use api keys

- `make unlinux` (to uninstall)

### Windows

- `git clone https://github.com/edoardottt/scilla.git`

- `cd scilla`

- `go get`

- (install) `make windows` or `.\make.bat windows` (on powershell)

- Create a `keys.yaml` file  if you want to use api keys
   
- (uninstall) `make unwindows` or `.\make.bat unwindows` (on powershell)

- Note: (with this type of installation, you can call the `scilla` command only in the scilla folder, see the [open issue](https://github.com/edoardottt/scilla/issues/10)) 


Once installed, run `scilla help` to verify the correct installation.

## keys.yaml file sample
```yaml
Spyse: APIKEY-HERE
VirusTotal: APIKEY-HERE
```