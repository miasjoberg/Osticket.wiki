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

![image](https://github.com/user-attachments/assets/c512e8c3-1c34-4551-ad90-985671280aa0)


Nykyaikaiset käyttöjärjestelmät kannattaa määritellä 2. sukupolven virtuaalikoneksi (Generation 2).

![image](https://github.com/user-attachments/assets/f4a37ab0-5f51-45cf-bc47-c5436b5136fe)

Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetaan dynaamisen muistin kasvatus.
Tarkista aina asennettavan järjestelmän dokumentaatiosta minimivaatimukset tai suositukset. 

![image](https://github.com/user-attachments/assets/c0556965-48c3-4877-ab7d-b7f8daf4c81b)


Valitaan tarkoitukseen soveltuva virtuaalikytkin ´Bridged`-verkko mahdollistaa virtuaalikoneen kytkemisen suoraan todelliseen lähiverkkoon. Virtuaalikoneelle on silloin annettava oikeassa verkossa toimivat IP-asetukset. `NatSwitch` mahdollistaa sen, että virtuaalikoneella on jokin muu kuin oikean verkon IP-osoite. Kun kone liikennöi Internettiin, sen IP-osoitteen tilanne annetaan oikean koneen IP-osoite. `Default Switch`-asetusta voi kokeilla, mikäli `NatSwitch`-asetuksella ei saa yhteyttä.

![image](https://github.com/user-attachments/assets/434afaa7-6360-4a93-afd3-160134a9b5d0)

Virtuaalikoneelle määritellään kiintolevy, joka voidaan luoda samalla kuin virtuaalikone (1) tai virtuaalikone voi käyttää aiemmin luotua levyä (2) tai se voidaan luoda myöhemmin (3).

> :warning: Oletuksena kiintolevyn koko on 127 gb, levyn koko OSTickettille voi olla esim 20 Gb.