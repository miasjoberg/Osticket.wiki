# OSTicket-sovellus

_OSTicket on palvelupyyntöjen hallintaan tarkoitettu avoimen lähdekoodin sovellus. Se asennetaan Linux-virtuaalikoneeseen._ 

# Hyper-V virtuaalikone
Palvelupyyntöjen hallintajärjestelmä asennetaan **Debian 12**- virtuaalikoneeseen. Hyper-V-koneen asetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo | 
|---|---|
RAM | 4 GB
CPU / ydin | 3 kpl
Levytila  | 20 GB
Verkkoliitäntä | NatSwitch
Secure Boot | Microsoft UEFI Certificate Authority
Kiintolevy |Helpdesk.vhdx
DCV-Asema | `M:\lnx\Debian\debian-12.7.0-amd64-netinst.iso`

![image](https://github.com/user-attachments/assets/6b1525ad-c7f1-460b-843e-f8bd1617e106)

Nimetään virtuaalikone (1)
Valitaan tallennus hakemisto (2)
Painetaan Next-painiketta (3).

![image](https://github.com/user-attachments/assets/351de594-5291-496f-a0b3-7084f4d886aa)

Nykyaikaiset käyttöjärjestelmät kannattaa määritellä 2. sukupolven virtuaalikoneksi (Generation 2).

![image](https://github.com/user-attachments/assets/f4a37ab0-5f51-45cf-bc47-c5436b5136fe)

Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetann dynaamisen muistin kasvatus.
Tarkista aina asennettavan järjestelmän dokumentaatiosta minimivaatimukset tai suositukset. 

