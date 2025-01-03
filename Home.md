### STACK on the Raspberry PI/Moodlebox

The Moodlebox website can be found at https://moodlebox.net

This describes my activities with a Raspberry Pi 5 with 8GB of RAM. it assumes a setup/dns/hosts setup so it can be seen at

http://moodlebox.home

Because there is no Goemaxima on Dockerhub for the arm architecture I followed the instructions at 
https://github.com/mathinstitut/goemaxima.

I installed docker on the pi then built an image on the Pi with the command

./buildimage.sh 2020061000

I then ran the image with the following command.
docker run -d --restart=no --tmpfs /tmp -p 0.0.0.0:8080:8080 goemaxima:2024111900-dev

I then checked that the image was present by viewing the following with my browser
http://moodlebox.local:8080/goemaxima.

After that I installed the STACK question type on Moodle and ran the healthcheck.

I then imported some questions from xml and an example running can be seen in this Mastodon post

https://fosstodon.org/@marcusgreen/113760941129004335
