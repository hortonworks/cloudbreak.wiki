#### Bootstrapping infrastructure failed on some nodes what happened?
Check the logs on the cbgateway machine which has static IP. The user can show the container id with `docker ps -a` command and then `docker logs -f <container-id>`

#### Do we support On prem clusters?
We are support RDO type of Openstack(KILO and JUNO)