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

![image](https://github.com/user-attachments/assets/2976e349-a99f-41fe-830f-508cf54c9d82)

Nimetään virtuaalikone (1)
Valitaan tallennus hakemisto (2)
Painetaan Next-painiketta (3).

![image](https://github.com/user-attachments/assets/4f2b0da1-28b8-4d9e-beda-0cde900656de)

Nykyaikaiset käyttöjärjestelmät kannattaa määritellä 2. sukupolven virtuaalikoneksi (Generation 2).

![image](https://github.com/user-attachments/assets/f4a37ab0-5f51-45cf-bc47-c5436b5136fe)

Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetaan dynaamisen muistin kasvatus.
Tarkista aina asennettavan järjestelmän dokumentaatiosta minimivaatimukset tai suositukset. 

![image](https://github.com/user-attachments/assets/c0556965-48c3-4877-ab7d-b7f8daf4c81b)


Valitaan tarkoitukseen soveltuva virtuaalikytkin ´Bridged`-verkko mahdollistaa virtuaalikoneen kytkemisen suoraan todelliseen lähiverkkoon. Virtuaalikoneelle on silloin annettava oikeassa verkossa toimivat IP-asetukset. `NatSwitch` mahdollistaa sen, että virtuaalikoneella on jokin muu kuin oikean verkon IP-osoite. Kun kone liikennöi Internettiin, sen IP-osoitteen tilanne annetaan oikean koneen IP-osoite. `Default Switch`-asetusta voi kokeilla, mikäli `NatSwitch`-asetuksella ei saa yhteyttä.

![image](https://github.com/user-attachments/assets/434afaa7-6360-4a93-afd3-160134a9b5d0)

Virtuaalikoneelle määritellään kiintolevy, joka voidaan luoda samalla kuin virtuaalikone (1) tai virtuaalikone voi käyttää aiemmin luotua levyä (2) tai se voidaan luoda myöhemmin (3).

> :warning: Oletuksena kiintolevyn koko on 127 gb, levyn koko OSTickettille voi olla esim 20 Gb.


![image](https://github.com/user-attachments/assets/58b99354-9927-449e-9917-d6a9f4328aa4)


Lopuksi määritellään, mistä virtuaalikoneen käyttöjärjestelmä asennusmedia löytyy. Usein on järkevää valita myöhemmin tapahtuva asennus (1). Asennuksen voi tehdä myös oikeaslta DVD-asemalta tai ISO-tiedostosta (2), levykkeeltä (3) tai verkon asennuspalvelimelta (4).

```
Name: Helpdesk1
Generation: Generation 2
Memory: 4096 MB
Network: NatSwitch
Hard Disk: D:\Hyper-V\Helpdesk1\Helpdesk1\Virtual Hard Disks\Helpdesk1.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed at a later time

```
## Asetusten korjaaminen 

![image](https://github.com/user-attachments/assets/31391fbc-7206-4086-a065-96cb452f6463)

![image](https://github.com/user-attachments/assets/fe5db9d6-7773-4ac3-a935-c63791d07642)

⚠️ DVD-asema ei toimi, jos asennusmedia lisätään jälkikäteen. Valitse siis asennusmedian sijainti luontivaiheessa. DVD-aseman toimimattomuus johtuu siitä, että käynnistysjärjestys asettaa verkkokäynnistyksen (Preboot Execution Enviroment, PXE) ensimmäiseksi laitteeksi, josta käyttöjärjestelmää etsitään. Sille ei ole määritelty aikakatkaisua ( timeout), joten virtuaalikoneen käynnistyminen jumittuu tähän vaiheeseen. `Firmware` -kuvakkeen avulla voi avat ikkunan, jossa DVD-asema saadaan siirrettyä ennen verkkokorttia, jolloin käynnistys onnistuu

![image](https://github.com/user-attachments/assets/f08aef60-b11a-4fae-89df-588d258e0334)

Valitse `Firmware` (1), DVD-Asema (2) ja siirrä se verkkokortin yläpuolelle (3()

