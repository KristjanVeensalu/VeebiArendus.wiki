****Saidil on HTTPS ja kasutakse muid turvalisuse norme (nt admin kataloogile on ligipääs keelatud).****  
![](https://i.imgur.com/EQvTrM5.jpg)


**Saidil on näidissisu piisavas mahus. Lehestik paistab korralik ja ei ole liigseid komponente, mida ei kasutata. Lorem, Hipster, Pirate jm Ipsum ei ole lubatud.**    

**Saidil on kasutusel oma Post Type nt sündmus/arvustus/vms ja on olemas vastav vaade nt /üritused vms. Post Type on ise loodud, mitte ei ole valmislahendus. Post Type’i ja sellele kohase vaate loomiseks võib kasutada mingisugust lisateeki. E-poe puhul on tootel eriväli nt kaunisus, mehelikkus, naiselikkus (1-10) vms.**   

**Saidil saab lisada kommentaare postitustele või e-poe puhul toodetele, soovitavalt eraldi lisatud DISQUS vms, mitte sisseehitatud moodul.**    

Kasutusel on küll sisseehitatud moodul, kuid põhjendame seda sellega, et selle kaudu saab lisada hinnanguid toodetele.   

![](https://i.imgur.com/SCZIOft.jpg)

**Saidil on kontaktivorm, mis kasutab spämmitõrjeks reCAPTCHA‘t või muud alternatiivi.**  

![](https://i.imgur.com/lahP69x.jpg)

**Saidile on lisatud Google Analytics või alternatiiv.**  

Lisasime Google Analytics'i. Selle oma lehega ühendamiseks kasutasime monsterinsights pluginat. (https://www.monsterinsights.com/) 
![googleanalytics](https://janrossliiver.files.wordpress.com/2017/10/guugleanalytics.png?w=1100)

**Saidil on üks leht küljemenüüga alamlehtedest ja nendele saab ligi. Näiteks leht Toidumenüü. Lehele navigeerides on seal alamenüü küljel Päevapakkumised, Joogikaart, Desserdid jne). Nendel lehtedel liikudes küljemenüü säilib.**   

**Saidil on galerii (piltide vahetus töötab ka mobiilsel seadmel näpu pühkimisega), e-poe puhul toote juures tootepiltidele sama nõue.**  

**Saidil on erilahendusena ilus ja huvitav Not Found 404 leht.**    
![](https://i.imgur.com/C8wXbFI.jpg)

 

**Saidil on töötav otsing.**  

![](https://i.imgur.com/NaiL7Bm.jpg)

**Saidil on töötav RSS viide.**  

RSS feed: [https://janrossliiver.me/feed/](https://janrossliiver.me/feed/)

**Saidil on saidikaart XML kujul (ingl sitemap).**   

![](https://i.imgur.com/0ZuwfHf.jpg)

**Saidi kujundus töötab hästi mobiilsel seadmel.**  

![](https://scontent-arn2-1.xx.fbcdn.net/v/t34.0-12/24133413_1944134242270561_73759066_n.jpg?oh=ecd3f099500021f6a909ee5ad8f46a4e&oe=5A1E97B3)   

![](https://scontent-arn2-1.xx.fbcdn.net/v/t34.0-12/24098877_1944134222270563_638937879_n.jpg?oh=89fc46dbd357864f55c0f805092e06de&oe=5A1E8381)   

![](https://scontent-arn2-1.xx.fbcdn.net/v/t34.0-12/24203746_1944134218937230_1197766075_n.jpg?oh=66411fe702ca4c21e3965a49b3ff5337&oe=5A1E750F)

**Saidil on lahendatud varundamine väljaspool serverit (andmebaas ja failid).**  

Kasutasime BackupGuard pluginat.   


![](https://i.imgur.com/aDNWKYX.jpg)

**Saidil on genereeritud sobivad favicon’id (realfavicongenerator.net).**   

**Saidil on üles ühe lehe või selle osa ulatuses A-B testimine (nt Google Analytcs’i kaudu) (näiteks kontaktivorm erinevate väljadega).**  
A-B testimise sai paigaldatud Google Optimize abil. Esilehest on 2 variant, ning kõik külastajad satuvad 50/50 ühele või teisele. 

ORIGINAAL
![originaal](https://imgur.com/MB58Vdo.jpg) 
VARIANT B 
![b variant](https://imgur.com/AJ7doDM.jpg)

**Saidil on vähemalt ühe sotsiaalvõrgustiku (Twitter, Instagram, Facebook) postituste voog.**  

Kasutasime instagram feed pluginat. (https://smashballoon.com/instagram-feed/)  
   



![](https://i.imgur.com/bTfSgRO.jpg)

**On olemas Installeerimise juhis, kuidas sellist lehte üles seada ja eraldi tõendus kogu eelpool loetletud funktsionaalsuste kohta GitHub’i Wiki‘i keskkonnas samas repositooriumis.**  

_Domeen ja server_    


Esmalt on vaja domeeni ja serverit, kuigi need saab osta erinevatelt teenusepakkujatelt ka koos, kirjeldan enda valitud variante.

Domeen: https://www.namecheap.com/  


Server: https://www.digitalocean.com/  


Kui domeen ostetud, saab alustada serveri üles seadmisega, selleks tuleb järgida juhist:

https://www.digitalocean.com/community/tutorials/how-to-create-your-first-digitalocean-droplet

Mina kasutasin seda juhist, mis on mõeldud WordPress’i jaoks.

https://www.digitalocean.com/community/tutorials/how-to-use-the-wordpress-one-click-install-on-digitalocean

Loodud server tuleb siduda domeeniga ning vice versa.

https://www.digitalocean.com/community/tutorials/how-to-point-to-digitalocean-nameservers-from-common-domain-registrars

https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean

_Turvalise keskkonna loomine_   



Loome vundamendi, et edaspidised tegevused oleksid turvalisemad ja lihtsamad: loome SSH key ja uue kasutaja, ning piirame admini õigused.

https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04

Krüpteerime serveri ja kliendivahelise suhtluse tasuta sertifikaadiga

https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04

Admin kataloogi parooli alla panemine ning võimalusel mõned lisa turvaelemendid.

http://www.wpbeginner.com/wp-tutorials/9-most-useful-htaccess-tricks-for-wordpress/

WordPressi enda codex, kust võtsin htacces sisu et ekstra ära kaitsta admin kataloog.

https://codex.wordpress.org/Brute_Force_Attacks

