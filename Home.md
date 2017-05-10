# Dokumentaatio

### Sisällys
* [Käyttötarkoitus](#käyttötarkoitus)
* [Käyttöohje](#käyttöohje)
* [Datamalli](#datamalli)
* [Testaus](#testaus)
* [Tuntikirjanpito](#tuntikirjanpito)

## Käyttötarkoitus
Sovelluksessa voi 
* kirjautumatta selata ruokareseptejä, kategorioita, ainesosia ja käyttäjiä sekä luoda itselleen käyttäjän.   

kirjautuneena:
* lisätä reseptejä ja kategorioita.
* muokata ainesosia ja kategorioita.
* liittää reseptiin kategorioita.
* muokata ja poistaa vain omia reseptejä.

Jatkokehitys:
* Recipen amountille unit (voi olla esim. kpl eikä pelkästään henkilömäärä)
* Käyttäjille arvostelu- ja kommentointimahdollisuus
* Kuvan liittäminen reseptiin
* Grillaussää API'lla
* Välimuistin käyttö

## Käyttöohje
Reseptit, kategoriat, ainesosat ja käyttäjät näkee kirjautumatta.   
Uuden käyttäjän voi luoda navigointipalkin linkistä. Tämän jälkeen voi suorittaa kirjautumisen.   

Kirjautuneen käyttäjän navigointipalkki on hieman erinäköinen kuin kirjautumattoman.   
Kirjautunut käyttäjä voi navigointipalkin pudotusvalikosta lisätä uuden reseptin tai kategorian sekä tietysti samat ominaisuudet kuin kirjautumattomallakin.   
Lisäksi kirjautuneelle käyttäjälle on pudotusvalikko, josta pääsee omiin tietoihin, salasanan vaihtoon tai kirjautumaan ulos.   

Reseptillä voi olla korkeintaan 5 alaosiota ja kullakin osiolla enintään 15 ainesosaa.   
Aineisosia ei voi luoda yksittäin vaan ne luodaan reseptin luonnin yhteydessä. Ainesosa, joka ei liity mihinkään reseptiin, poistetaan.   

Reseptin new- ja edit-lomakkeet on tehty Javascriptiä hyödyntämällä.   
Ulkoasu on toteutettu Bootstrapilla.   

## Datamalli
Reseptin ja kategorian välillä on välitaulu, jota ei ole merkitty kuvaan.   
![datamodel](http://yuml.me/13a3582c)

## Testaus
- Testikattavuus > 90%
- Modelit tallentuu vain, jos validit arvot   
- Railsin luomat valmiit Routing-, Contoller- ja Views-testit muokattu omaan toteutukseen sopiviksi   
- Features-hakemistossa RecipesPage ja UsersPage testit

Testeissä ei ole
* Selainpuolen Capybara-testausta Ingredientille ja Categorylle
* Kirjautunut käyttäjä ei voi muokata/poistaa toisen reseptiä

## Tuntikirjanpito
| Pv | Tunnit | Aihe 
| --- | --- | --- 
| 14.3. | 4h | Sovelluksen aloitus. Datamallin suunnittelua  
| 16.3. | 4h | Modelien validointi. Tutustumista nested formiin  
| 17.3. | 3h | Reseptin lomake. JavaScript  
| 18.3. | 2h | Reseptilomakkeen JSON-muoto valmistumassa  
|19.3. | 4,5h | Uuden reseptin tallennus onnistuu. Travis. Testejä   
|vk 1  | 17,5h   
| 27.3. | 2,5h | Lomakkeen lähettämisen jälkeen ohjaa kaikkien reseptien sivulle. Näyttää flash-viestin. Travis Yhdistetty Herokuun. Lomakkeen virhetilanteen käsittely aloitettu.   
| 28.3. | 3h | Usean samannimisen id:n löytäminen, lomakkeen muokkaus. Uuden ingredientin lisääminen lomakkeelle aloitettu.   
| 29.3. | 3h | Virhetilanne tulostaa virheen konsoliin. Uuden ingredientin lisääminen toimii.   
| 30.3. | 2h | Epävalidin lomaketiedon näyttäminen toimii. Turbolinks korjattu.   
|vk 3 | 8 h   
| 8.4. | 3h | Javascriptin opiskelua.   
| 9.4. | 2h | Javascriptillä ingredientin lisäys ja poisto.      
|vk 4 | 5 h   
| 10.4. | 3h | JSONin muotoilua ja controllerin puolella aloitettu usean sectionin/ingredientin lisäys.   
| vk 5 | 3 h   
| 27.4. | 1,5h | Reseptin kontrolleria   
| 28.4. | 3h | Reseptin kontrolleri, testaus, user-model   
| 29.4. | 6h | Testejä, userin ominaisuuksia lisää, category-model   
| vk 7 | 10,5 h   
| 3.5. | 2,5h | Ingredientille kontrolleri ja views, categoryn yhteydet, testejä. Userin ja recipen lisäys toimii   
| 4.5. | 3,5h | Categoryn lisääminen/poistaminen reseptiltä, testejä.   
| 5.5. | 6,5h | Reseptin editing, hienosäätöä   
| 6.5. | 3,5 | Testejä ja pientä muokkausta.
| 7.5. | 1,5h | Vain kirjautunut voi lisätä/muokata. Receptien ja ingredienttien järjestys. RecipesControllerin refaktorointia
| vk 8 | 17,5 h
| 8.5. | 4h | Testejä ja refaktorointia
| 9.5. | 4,5h | Reseptin virheilmon tutkimista
| 10.5. | 5,5h | Näyttää reseptin virheilmot oikein new- ja edit-sivuilla. Refaktorointia. Ulkoasun hienosäätöä. Pientä muokkausta
| vk 9 | 14 h
| | | Lisäksi dokumentaation ajantasainen ylläpito koko kurssin ajan.
| yht. | 75,5 h