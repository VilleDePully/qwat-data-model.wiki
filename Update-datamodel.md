**Update datamodel :**

* Copy the db to qwat_dev

* remove customizations

* remove extensions

* Create qwat_test and qwat_comp

* Run pum test and upgrade

`pum test-and-upgrade -x -pp qwat_prod -pt qwat_test -pc qwat_comp -t qwat_sys.info -d delta/ -f /tmp/qwat_dump -i views rules`

* check db migration 

`pum check -p1 qwat_prod -p2 qwat_test`

* recreate extension and customization views