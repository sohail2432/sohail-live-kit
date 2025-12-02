1.Disable IPv6 SIP profiles in FreeSWITCH (simplest)
docker exec -it vocare_freeswitch_1 /bin/sh
cd /etc/freeswitch/sip_profiles
mv internal-ipv6.xml internal-ipv6.xml.disabled
mv external-ipv6.xml external-ipv6.xml.disabled
exit
docker restart vocare_freeswitch_1

...............................................................................
...............................................................................
replase
:: to 0.0.0.0

verto.conf.xml

<settings>
  <param name="bind-params" value=""/>
</settings>

<settings>
 <param name="bind-params" value="ip=0.0.0.0"/>
</settings>