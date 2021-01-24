# FAQ

## Das remote-repo zurücksetzen
Sollte nur durchgeführt werden, wenn man als einziger an dem remote-repo arbeitet.
1. Den `.git` Ordner im lokal-repo löschen
2. Das lokal-repo neu aufsetzen
```shell
$ cd (project-directory)
$ git init
$ git add .
$ git commit -m 'Initial commit'
```
3. Push in Richtung remote-repo
```shell
$ git remote add origin (url)
$ git push --force --set-upstream origin master
```