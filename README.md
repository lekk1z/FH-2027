# FH27 front
## Link dizajna i sajta
[link](https://www.figma.com/design/N20CZeL4p5heEslX76QolT/FON-Hakaton-2027?t=coC8cP7QNCtkWplt-1) za dizajn u figmi

[link](https://fh-2027.vercel.app) za glavni sajt na vecel

[link](https://fh-2027-c8zjqwjm0-fonis.vercel.app/) za development sajt na vercel
## Rad na projektu
Projekat preuzimate i instalirate na sledeći način
```git
# Kloniranje repozitorijuma
git clone https://github.com/lekk1z/FH-2027.git

# Instalacija projekta
cd FH-2027
npm install

# Otvaranje projekta u VS code-u
code .
```
## Git
Glavna grana projekta je `main` . U nju ne pišemo commitove, oni su onemogućeni i zahtevaju pull request. Ona služi kada imamo finalan sajt da odjednom deployujemo na hosting.

Glavna grana na kojoj ćemo raditi je `development` grana. Ni nju ne pišemo ništa direktno nego za svaki feature ili bugfix koji dodamo pravimo posebnu granu. Kasnije samo merge-ujemo u development i kada je sve gotovo i testirano možemo da pushujemo na main.

Kada hoćemo da napravimo granu za novi feature, uvek se granamo iz `development` grane. Naravno prvo odemo u `development`  i pullujemo promene koje su se možda desile.
Za svaki deo zaduženja koji imate pravite vašu granu na Git-u. Naziv grane treba da bude `feature/<ime-grane>`. Poželjno da je ovo radite u Git Bash konzoli da lakše vidite u kojoj se grani nalazite. Takođe, lakša i preporučena alternativa je putem aplikacije [Github Desktop](https://github.com/apps/desktop).

Kada popravljamo neki **bug** koji smo našli u `development` ili drugoj grani to radimo u `bugfix/<ime-grane-ili-bug-a>` grani.

Primeri:
```bash
# Kreiranje grane
git branch # da vidite gde se nalazite
git checkout development # prelazak na development granu
git checkout -b "feature/<ime-grane>" # kreiranje grane
git branch # provera da li smo na pravilnoj grani
```
|Dodavanje feature-a|Rešavanje bug-a|
|:-|:-|
|`git branch "feature/agenda"`|`git branch "bugfix/agenda-animacija`
### Spajanje grana
1. Kada smo završili sa poslom na `feature` ili `bugfix` sporednoj grani i uradili zadnji commit, možemo da se checkout-ujemo na development granu `git checkout development`
2. U development grani uzmemo najnovije promene `git pull origin development`
3. Zatim sve te nove promene potrebno je da prenesmo u našu sporednu granu odakle smo izašli. Tako da kucamo `git checkout "<ime-naše-grane>"`
4. Sada mergujemo development granu (sve nove promene koje su se desile) nazad u našu granu komandom `git merge development`
5. Onda izvršimo komandu `git push origin <ime-naše-grane>`
6. Nakon toga potrebno je da odemo na GitHub i napravimo Pull Request ka `development`!!!! grani<br/>
Pull Request se pravi tako što odemo u sekciju "Pull Requst" koja se nalazi ispod naziva repozitorijuma, nakon toga kliknemo na zeleno dugme gde piše "New Pull Request". Postoje u gornjem delu sekcije dva mala rop down menija, **OBAVZENO** izaberite kao `base` granu `development` granu, a kao `compare` granu izaberite vašu sporednu granu. [Youtube Tutorial](https://youtu.be/nCKdihvneS0)
## Komponente
Sav kod koji kucate, kucate na **ENGLESKOM**!!! (uključujući i naziv sekcija, css klasa, funkcija itd. npr. AboutHackathon, Agenda..., getName, EXAMPLE_CONSTANT)
#### Konvencija Imenovanja
* Konvencija imenovanja za JavaScript koda je ***camelCase***.
* Komponente kreću velikim slovom ***ComponentExample***
Konstante se pišu u ***snake_case***-u velikim slovima ***CONST_EXAMPLE***.
* CSS klase se pišu u ***kebab-case***-u malim slovima.
* SCSS fajlovi imaju isti naziv kao i komponente

Sekcije sajta pravite u folderu `./src/components/`. Potrebno je da napravite folder sa fajlom koji ima naziv vaše sekcije na *engleskom jeziku* i u sebi sadrži komponentu. Nakon toga import-ujete i export-ujete vašu komponentu u okviru [`./src/components/index.tsx`](./src/components/index.tsx).
Sve ostale komoponente koje pravite i jedino će se koristiti u vašoj sekciji, ostavite ih u istom folderu ili kreirajte isto folder u vašoj sekciji sa komponentom itd.

Ukoliko pravite neku deljenu komponentu, poput text-box-a, na isti način kao i sekciju samo na putanji `./src/components/-shared/` i export-ujete na isti fazon kao i sekciju.

Svaku sekciju koju radite na stranici uokvirite sa `<Section>` komponentom i ukoliko vaša sekcija ima naslov prosledite joj parametar `heading="ime naslova"`. Primer:
```tsx
import { Section } from '../components'
const YourSection = () => {
    //... Vaš kod
    return (
        <Section heading="naslov">
            <div>
                {/* Vaši elementi i komponente*/}
            <div>
            <div>...</div>
        </Section>
    )
}
```
Imate primer na putanji `./src/components/Example` 

## SLIKE
Kada ne znate šta da stavite za alt tag, stavite prazan string.

Sve slike idu u jedan od ova dva foldera:
### Public folder
***
U okiviru public foldera idu svi asseti čije ime mora da ostane takvo kakvo jeste -> PetarPetrovic.jpg, slike za akreditaciju itd. Takođe ovde idu i svi ne navedeni i neiskorišćeni fajlovi.

### Assets folder
***
Svi fajlovi koji su stavljeni u okviru `"./src"` direktorijuma dobiće hash-ovan naziv. Ovde stavljate sve nepotrebne ikonice i ostale stvari koje nisu potrebne nikome. Ako je potrebno da neku logiku primenite sa nazivom fajla itd. smestite ih u public folder (alternativna opcija za rukovođenje fajlovima i njihovim nazivima u nastavku).
```js
import __img0png from './dir/img0.png'
import __img1png from './dir/img1.png'

function getImageUrl(name) {
  const modules = {
    './dir/img0.png': __img0png,
    './dir/img1.png': __img1png,
  }
  return new URL(modules[`./dir/${name}.png`], import.meta.url).href
  // return modules[`./dir/${name}.png`] // Alternativni način
} 

function getImageUrl(name) {
  const modules = {
    macka: __img0png,
    pas: __img0png
  }

  return modules[name];
}
```

***

Fajlovi koji se nalaze na putanji `./src/**/*` moraju da se importuju da bi radili, dok fajlovi iz public foldera mogu da se navedu
```jsx
import __img0png from './dir/img0.png'

const Component = () => {
  return (
    <>
      <img src={__img0png} alt=""/>
      <img src="/slika-iz-public-foldera.png" alt=""/>
    </>
  )
}
```
