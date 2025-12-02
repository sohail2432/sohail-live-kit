Creating vocare_livekit_1 ... done
Creating vocare_freeswitch_1 ... done
Creating vocare_backend_1    ... done


<!-- Common Commands -->
docker-compose up -d
docker-compose ps
docker compose down -v
docker compose up -d --build
docker restart vocare_freeswitch_1

<!-- Check Logs Commands -->

docker-compose logs -f livekit
docker-compose logs -f freeswitch
docker-compose logs -f backend


<!-- Login Docker Freeswitch -->

docker exec -it vocare-freeswitch-1 sh

fs_cli
sofia status
sofia status profile external
show registrations
sudo sngrep

docker exec -it vocare_freeswitch_1 /bin/sh
<!-- Permission -->
sudo chmod -R a+r freeswitch-config/tls
sudo chmod -R a+X freeswitch-config/tls
sudo chmod -R 755 freeswitch-config/tls
sudo chmod -R 755 logs
sudo chown -R smart:smart /home/smart/WORKING/vocare/configs/freeswitch/tls
sudo chown -R smart:smart /home/smart/WORKING/vocare/configs/freeswitch/tls



<!-- Delete Catch -->
sudo rm -rf configs/freeswitch/
docker volume ls
docker volume prune
docker volume rm volume_name

<!-- old -->
docker logs --tail 200 smart-ai-agent_freeswitch_1
docker logs -f smart-ai-agent_freeswitch_1
docker restart freeswitch
docker exec -it smart-ai-agent-freeswitch-1 fs_cli

fs_cli -H localhost -P 8021 -p ClueCon
docker compose down
docker compose up -d --build
🔁 If you only want to restart without rebuilding
docker compose restart
docker-compose ps
🔧 If you want to completely wipe & recreate (full clean)
docker compose down -v
docker compose up -d --build

docker exec -it smart-ai-agent-freeswitch-1 fs_cli

login 
docker exec -it vocare-freeswitch-1 sh


smart@debian:~/WORKING/smart-ai-agent$ mkdir -p logs/freeswitch
smart@debian:~/WORKING/smart-ai-agent$ chmod 777 logs/freeswitch
smart@debian:~/WORKING/smart-ai-agent$ docker compose up -d



docker compose down
rm -rf freeswitch-sounds
mkdir freeswitch-sounds
chmod 777 freeswitch-sounds
chmod 777 vocare
sudo chown -R smart:smart /home/smart/WORKING/vocare/configs/freeswitch/tls

docker compose up -d
docker ps
hostname -I
http://10.187.77.56:8080/admin

docker exec -it vocare_freeswitch_1 fs_cli -x "sofia status"
docker logs -f smart-ai-agent-freeswitch-1 

docker logs -f -freeswitch-1 