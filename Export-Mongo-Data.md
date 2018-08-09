zum Server verbinden
doctl compute ssh democracy-[internal|alpa|beta]

als hostuser anmelden
su -l hostuser

container auflisten
docker ps

Container ID von mongo ermitteln (z.B. 10ee50a9815d)


in container joinen
docker exec -it CONTAINER_ID /bin/bash

überprüfen ob dump ordner bereits vorhanden ist und ggf. löscen
ls -l /tmp
rm db.archive

mongodb backup starten
mongodump -h 127.0.0.1 --port 27017 --gzip --archive=/tmp/db.archive

container verlassen
exit

backup auf host kopieren
docker cp CONTAINER_ID:/tmp/db.archive ./

server verlassen
exit
exit

backup vom server kopieren (für SERVER IP doctl compute droplet list)
scp hostuser@SERVER_IP:~/db.archive ./

Mit mongorestore kann das backup wieder eingespielt werden(bearbeitet)
