<your-project-root>/configs/freeswitch/sip_profiles/internal.xml
<your-project-root>/configs/freeswitch/sip_profiles/external.xml

What to edit inside these files:

Find the <param name="sip-ip" value="..."/> line and set it to:

<param name="sip-ip" value="0.0.0.0"/>

...................

/usr/local/freeswitch/conf/autoload_configs/event_socket.conf.xml
<param name="listen-ip" value="0.0.0.0"/>
<param name="listen-port" value="8021"/>
<param name="password" value="ClueCon"/>