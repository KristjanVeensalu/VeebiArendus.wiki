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