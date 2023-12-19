Installa `podman` e `pods`
 
Edita i registri:
`sudo nano /etc/containers/registries.conf`

ed inserisci:
`unqualified-search-registries = ["registry.fedoraproject.org", "registry.access.redhat.com", "docker.io", "quay.io"]`

Esempio di comando che funziona su Fedora su porta 8080:

```
podman run -p 8080:80
 -e URL=http://shibax.ge.dipvvf.it:8080
 -e TEAM=vvf-ge
 -e EMAIL=emanuele.gissi@gmail.com
 -e PASSWORD=topsecret
 -v /tmp/grist-test:/tmp/persist
 --name grist
 --rm
 -it gristlabs/grist-omnibus
```

è possibile anche aprire la porta 80, lanciando podman con sudo.
