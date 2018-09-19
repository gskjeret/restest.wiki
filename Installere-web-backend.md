Last ned og installer Python (siste versjon). Under installasjon, kryss av for "Add to PATH".
Kjør følgende kommandoer i et nytt DOS-vindu:
* py -m pip install --upgrade pip
* py -m pip install --user virtualenv
* cd til der du vil opprette prosjektfolderen
* py -m virtualenv resttest (dette oppretter folderen og ymse innhold - det er valgfritt navn. Dette blir prosjektfolderen)
* cd resttest	
* .\Scripts\activate.bat (prompt endrer seg nå til å starte med (resttest)
* pip install django djangorestframework django-rest-swagger

Download og installer git: https://git-scm.com/download/win
Åpne File explorer. Naviger til prosjektfolderen 
Høyreklikk og ”Git create repository here’
Høyreklikk og ”Git bash here”, utfør:
git clone https://github.com/gskjeret/restest	

Utfør nå trinnene her: https://github.com/gskjeret/restest/wiki/Initialisere-database

Nå kan du starte backenden slik
* cd resttest\restest\djangorest
* py manage.py runserver

Nå kan du åpne websiden med URL http://127.0.0.1:8000/home/home/

---

Neste gang du vil jobbe med serveren, utfør følgende:
* cd til prosjektfolderen
* cd restest
* .\Scripts\activate.bat
* cd restest\djangorest
* py manage.py runserver