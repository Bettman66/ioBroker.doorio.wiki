# Wie nutze ich ioBroker.doorio ?

**Baresip installieren:**
`sudo apt install baresip-core`

**Baresip starten:**
`baresip -v`

**Am Sipserver anmelden:**
`nano .baresip/accounts`
`<sip:doorio2sip@fritz.box>;auth_pass=password;answermode=auto`

**Baresip für ioBroker einrichten:**
`nano .baresip/config`
`module_app ctrl_tcp.so` aktivieren

**Im ioBroker:**
Adapter installieren und einrichten.