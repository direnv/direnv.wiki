The [gobuild service](https://github.com/ddollar/gobuild) allows to compile and download custom version of direnv. It's useful if you don't have the go toolchain installed.

Example:

```bash
curl https://gobuild.herokuapp.com/zimbatm/direnv/v2.1.0/darwin/amd64 -o direnv
chmod +x direnv
./direnv
```