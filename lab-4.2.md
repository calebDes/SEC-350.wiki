**updating vyos:**
* add system image <URL TO ISO GOES HERE>

**configure rip:**
* set protocols rip interface eth0
* #share routes to the DMZ
* set protocols rip network networkAddress/subnet

**Creating firewall zones:**
* set zone-policy zone WAN interface eth0
* set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN

**Firewall rule creation**
* set firewall name WAN-to-DMZ default-action drop
* set firewall name WAN-to-DMZ enable-default-log
**hit tab after rule number it will show a selection of options and go from there**
* set firewall name WAN-to-DMZ rule # input

**debugging firewall blocks**
* step 7 make sure you set the zones and have the right from/to interfaces set up
* get chrome on MGMT so you can look at greylog internet explorer doesn't work

