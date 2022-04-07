**Install wireguard**
* https://www.wireguard.com/install/

**configure wg0 on edge**
* input these comands:
> set interfaces wireguard wg0 address '10.0.99.1/24'
> set interfaces wireguard wg0 peer traveler-yourname allowed-ips '10.0.99.100/32'
> set interfaces wireguard wg0 peer traveler-yourname public-key traveler-key-goes-here
> set interfaces wireguard wg0 port '51820'
> run generate pki wireguard key-pair install interface wg0

**wireguard config traveler**
* use private key genorated from traveler and public key from edge01 and the ip address

**firewall rules**
* vPN to lan: source address 10.0.99.100 can connect to mgmt through 3389/tcp
* lan to vpn: allow established
* create firewall zone for vpn
* duplicate vpn to lan on fw-mgmt 