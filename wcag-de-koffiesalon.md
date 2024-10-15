Lighthouse test

plus punten
- goede heading element order
- img hebben alt atribute

min punten
- weinig contrast op bepaalde tekst
  - de kleur om het stuk tekst heen kan een background color worden die wat donkerder is.
- html element heeft geen lang attribute
  - deze kan makkelijk opgelost worden door een lang attribute in de html element toe te voegen.
- op de logo is het niet duidelijk dat het een link is (reden geen tekst in de a tag, wel img)
  - de logo op deze site is een link, maar heeft geen text erin alleen een im. De link is naar de index pagina. sinds het een one page website is, is dit niet nodig. de a tag kan dus weg en dat is er alleen een img tag daar.


Handmatige tests
plus punten
- de links en buttons hebben

de tab index werkt over het algemeen goed,er is wel 1 plek waar het door imahes gaat. als oo deze images geklikt worden dan vergroten. ik denk niet dat dat handig is voor iemand die een screen reader gebruikt

de page heeft geen http-equiv="refresh", als dit er wel was dan zou het lastig zijn voor screen readers, want die moeten dan na elke refresh vanaf het begin weer beginnen met lezen.



min punten
- de website maakt bijna geen gebruik van aria labels
er is maar 1 gebruikt dat is aria-current="page".
als de screen reader een bijvoorbeeld een nav aan het lezen is, dan laat aria-current de screen reader weten op welke pagina de grbuiker nu is.

geen aria meter

geen aria progressbar
bijna helemaal geen aria role elementen zoals
meter, progressbar, treeitem, tooltip
aria role wordt alleen op 2 plekken gebruikt:
- role="banner"
- role="navigation"

de website maakt ook geen gebruikmt van aria label of arialabeledby

de hele website is gemaakt met div'jes. in de class name wordt aangegeven wat een header, button of nav is.

html element heeft geen lang

de img element wordt wel gebruikt maar ze hebben allemaal een leege alt attribute

er zijn 4 aparte links daar de instagram account, deze zijn naast elkaar, maar totdat je erop hover of klinkt is het niet duidelijk dat het een link is.


de screen reader werkt heel slecht. het gaat 1 voor 1 door alle stukken tekst. ook als het niet belangrijk is.
de screen reader leest in het engels, maar de website is in het nederlands geschreven