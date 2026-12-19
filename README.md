# 5g-as-fast-as-possible
Learn about cellular netowrks and even build your own :O

Cellular netowking is a topic most ppl dont know much about becuase and there isnt much info about it online and overall its very gaetkept so heres a bunch of resources i found where you can learn how real cellular networks operate and even how to make your own yay!

# Get started with private 5g
bacically just a bunch of ways i found to get up and running on your own netowrk as fast as poossible 

# Shopping
 
https://shop.sysmocom.de/
Basically all your accessories to ur private cellular system sim cards dev bords will be avaible here :O 
https://scctelcom.com/
They may sell you stuff
https://ebay.com
Sadly most gear comes from the used market


# Quick crash cource
The core network: This is essentially the compute and netowkring side of your netowrk over here you can provisoin sim cards as well as handle netowrk traffic

enodeb: This is essentially the part that "drives" the actuall radios that phones connect to it connects to the core network

Often times people use an SDR this is a software defined radio instead of a Enode B this is because not only are femtocells from companys like baicells extremley gatekept they often are locked to a CBRS system that will not work in countrys outside the us or has some other lock attached to it 

Very useful learning resources
https://www.telecomtrainer.com/

Skill level Easiest self serve you can get started in a VM today ✅‍
https://free5gc.org/
Free5gc is a new open source core network much like open5gs it is all in one and ready to go click quick start and follow the instructions to reach the web ui its also created by the Linux foundation but unlike magma the docs are very easy to read and understand.

https://www.rakwireless.com/en-us/5g
Skill level Easiest of all ✅‍
Rak wireless makes a all in one 5g radio however its very expensive but this is the absoloute fastest way to get a 5g netowrk up and running there is also a LTE only varient which id reccomend as its cheaper this is the best solution if you want something as fast as possible and just works

https://open5gs.org/open5gs/docs/hardware/01-genodebs/
https://open5gs.org/open5gs/docs/guide/01-quickstart/
https://open5gs.org/open5gs/docs/tutorial/01-your-first-lte/
Open5gs is a new open source core network that bacicallt is the all in one server core to power your core network and this connects and drives ur radios very easy to use. the rakwireless all in one 5g is powererd by this but they set it up for you

Open5gs is by far the most used and real world teseted id recommend this one espically since it supports 4g and 5g not just 5g like free5gc despite having a worse webui

# actually getting started + more projects
The stack id personally reccomend is Open5gs since its the most rael world tested and compatible running on a server connected to a compatible SDR via SRSran and sim cards from sysmocom.

SRS ran https://www.srsran.com/
This is essentially what drives your SDR you can read about SDRs above sadly they might be needed despite not being intended to host cellular

https://github.com/Easy5GCore/EasyIMS
Add VOLTE wifi calling and various other nice to haves to your private 5g netowrk all managed with a web ui only compatabile with open5gs!

Skill level Easiest of all ✅
https://firecell.io/orion-5g/
https://firecell.io/pegasus-5g/
Similiar to Rak wireless all in one 5g but more expensive sadly they hav discontinued thier labkit so you haveto buy a full network from them
thier web ui is a bit lacking design wise

Skill level Advanced ⚠️
https://gitlab.eurecom.fr/oai/openairinterface5g/-/wikis/LTE-M-Setup i havent read this full thing but it seems promicing but id say its definitly one of the more complicated ones
https://airgain.com/products/skywire-dev-kit-swdk2/ The dev board this toturaial uses

Skill level very Advanced ⚠️
https://osmocom.org/ Another open source team creating tools for cellular networks one of thier most used being PySim however you most likley wont need this most people use Open5gs now

Skill level very Advanced lots of linux stuff uses an SDR ⚠️
https://nickvsnetworking.com/gsm-with-osmocom-part-1-intro/
Important note this is a GSM network not 5g or LTE and uses an SDR rather then something designed for celllular it should work tho

Skill level useless pile of garbage almost impossible ❌️
https://magmacore.org/
a relitivley unpopular garbage hard to use poorly documented mobile core alternative to open5gs i would not reccomend this one the docs are unreadable no real ISP uses this crap but i might as well link it you might be able to buy a premade thing from wavelabs dont even try to set it up yourself tho 

# The actual radios
Sadly most radios are only purchasable through ebay or other used markets however here are some vendors and thier sites as well as some software they use to configue it

WIP



Useful tools:

https://github.com/osmocom/pysim
Program sim cards :o
you can buy sim readers Pc adarpters and the card itself from Sysmocom linked above in the shopping section


https://github.com/jonathanmuller/NoModem
use an ESP32 as a LTE modem!



Stuff you might find useful
https://garageprotocols.com/projects/electronics/nova430h_unlock/


All content is 100% handwritten 0 AI was used and 0 AI is allowed in this repo

<img width="132" height="42" alt="Created-By-Humans-Not-By-AI-Badge-white@2x" src="https://github.com/user-attachments/assets/713cea55-197e-467e-bb9d-f5865d8f37b1" />
