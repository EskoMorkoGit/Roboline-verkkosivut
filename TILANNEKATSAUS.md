# Roboline – Tilannekooste ja muistio

Päivitetty: 1.12.2026

## 1. Seuraavat askeleet: Kurssit & Kaatomaalaus (odotetaan materiaalia Mikaelilta)

Tässä on kaksi erillistä kokonaisuutta, joihin palataan heti kun Mikael toimittaa kuvat, videot ja perustiedot (tavoite ennen joulua):
1. **Activate-kurssi / työnimi `ROBOLINE YOUNGSTERS`**:
   - Kurssin nimi päätetään nimikilpailulla seuraavalla kurssilla.
   - Kotisivuille toteutetaan helppo ilmoittautumislomake suoraan Mikaelin sähköpostiin (voidaan käyttää olemassa olevaa Formspree-pohjaa).
2. **Kaatomaalaus**:
   - Kotisivuille tehdään pieni mainos/nosto.
   - Käydään läpi Mikaelin toimittamat kuvat ja videot (saatu alun perin lasten mummolta) ja rajataan/leikataan ne niin, että näkyvissä ovat vain kädet, värit ja valmiit teokset — **lasten kasvoja ei saa näkyä lainkaan**.

### Mikaelille lähetetty viesti (1.12.2026)

> Moikka Mikael!
> Juuri nyt on ollut kiirettä monella rintamalla ja jäänyt siksi tähän aiemmin paneutumatta. Ainakin saadaan sivuille onnistumaan:
> 1. Nimi: Pidetään ehdottomasti nimikilpailu seuraavalla kurssilla. Käytetään siihen asti selkeää työnimeä, en ehkä ottaisi noin pitkää nimeä, olisiko ROBOLINE YOUNGSTERS hyvä työnimi? Laita tästä materiaalia.
> 2. Ilmoittautuminen: Saadaan sivuille ilmoittautumislomake suoraan sähköpostiisi.
> 3. Kaatomaalaus: Laitetaan sivuille pieni mainos. Riippuu tietysti kuvista, mutta rajataan ja leikataan ne niin, että näkyvissä ovat vain kädet, värit yms, eikä lasten kasvoja näy lainkaan.
>
> Laita kuvat tulemaan sekä kurssin perustiedot ja tekstit (ainakin ikäryhmä, aika, paikka, hinta ja paikkamäärä yms), niin saan jossain kohtaa (ennen joulua) tehtyä sivuille. 😊
>
> Aurinkoisin terveisin
> Esko

---

## 2. Arkisto: Poistetut osakeanti-osiot (helppo palauttaa tarvittaessa)

Poistettu sivuilta 1.12.2026 asiakkaan/käyttäjän pyynnöstä. Alla tarkat HTML-lohkot palauttamista varten.

### A) `index.html` – Sijoittajauutisia-nosto
*Sijainti:* Ajankohtaista / Tiedotteet -osiossa heti `#auction-trigger`-kortin jälkeen, ennen `<!-- Ymmärryksen tie tiedote -->` -lohkoa.

```html
          <!-- Sijoittajauutisia-nosto -->
          <div
            class="bg-gradient-to-r from-brand-primary to-[#005a8f] p-6 sm:p-10 rounded-custom shadow-lg flex flex-col md:flex-row gap-8 items-center text-white transition-transform hover:-translate-y-1">
            <div class="flex-1">
              <div
                class="inline-flex items-center px-4 py-1.5 rounded-full bg-white/20 text-white text-[10px] sm:text-xs font-bold uppercase tracking-widest mb-4">
                Sijoittajille</div>
              <h3 class="font-bold text-2xl sm:text-3xl mb-4 font-display">Sijoittajauutisia: Syksyn uusi osakeanti käynnissä</h3>
              <p class="text-white/90 text-base sm:text-lg mb-6 leading-relaxed">
                Yhtiömme on julkistanut uuden lyhyen 1 kuukauden mittaisen osakeannin tukemaan kasvu- ja kansainvälistymisponnisteluita sekä YMMÄRRYKSEN TIE™ -digisovelluksen jatkokehitystä. Anti on avoinna 1.8.–31.8.2026.
              </p>
              <a href="ymmarryksentie.html#sijoittajille"
                class="inline-flex items-center bg-white text-brand-primary font-bold px-6 sm:px-8 py-3 sm:py-3.5 rounded-full hover:bg-gray-50 transition-all uppercase tracking-wide transform hover:scale-105 text-sm sm:text-base">
                Lue koko katsaus →
              </a>
            </div>
          </div>
```

### B) `ymmarryksentie.html` – Sijoittajille Box (Osakeanti)
*Sijainti:* `<section class="py-20 px-4 bg-gray-50 border-y border-gray-100" id="sijoittajille">` sisällä heti *"Tavoitteemme: Turvallisempi arki kaikille"* -otsikkolohkon jälkeen (palautettaessa muuta myös otsikkolohkon `mb-0` takaisin `mb-16`:ksi ja lisää `id="sijoittajille"` takaisin `<section>`-tagiin).

```html
      <!-- Sijoittajille Box -->
      <div class="max-w-4xl mx-auto bg-white rounded-[2rem] shadow-2xl border border-gray-100 overflow-hidden text-left relative">
        <div class="absolute top-0 left-0 w-full h-2 bg-gradient-to-r from-[#0f0a29] to-cyan-500"></div>
        <div class="p-8 md:p-12 lg:p-16">
          <div class="inline-flex items-center px-4 py-1.5 rounded-full bg-brand-primary/10 text-brand-primary text-xs font-bold uppercase tracking-widest mb-6">Sijoittajauutisia</div>
          <h3 class="text-3xl md:text-4xl font-black text-brand-dark mb-6 leading-tight font-display tracking-tight">Syksyn uusi osakeanti (1.8. – 31.8.2026)</h3>
          
          <div class="bg-gray-50 p-6 md:p-8 rounded-2xl border border-gray-100 mb-10 text-gray-600 text-lg md:text-xl leading-relaxed space-y-6">
            <p>
              Yhtiömme on päättänyt julkistaa uuden lyhyen 1 kuukauden mittaisen osakeannin tukemaan kasvu- ja kansainvälistymisponnisteluita sekä kärkihankkeemme YMMÄRRYKSEN TIE™ digisovelluksen jatkokehitystä.
            </p>
            <p>
              Osakeanti alkaa 1.8.2026 ja jatkuu yhden kuukauden, 31.8.2026 saakka. Annissa on tarjolla aiemman Kaupparekisteriin ilmoitetun päätöksen mukaisesti:
            </p>
            
            <ul class="space-y-3 font-medium bg-white p-6 rounded-xl border border-gray-200 shadow-sm">
              <li class="flex items-start gap-3">
                <span class="text-brand-primary text-xl mt-0.5">🔸</span>
                <span><strong>Uusia A-osakkeita</strong>, &lt; 5 500 kpl</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="text-brand-primary text-xl mt-0.5">🔸</span>
                <span><strong>Uusia B-osakkeita</strong>, &lt; 5 000 000 kpl</span>
              </li>
              <li class="text-base text-gray-500 mt-2 ml-8 italic">
                B-osakkeilla on päätöksen mukainen etuoikeus osinkoon, mutta ei äänivaltaa.
              </li>
            </ul>

            <div class="bg-brand-primary/10 border-l-4 border-brand-primary p-4 rounded-r-xl">
              <p class="text-brand-dark font-bold text-base md:text-lg">
                Osakkeet on maksettava yhtiön tilille niiden merkitsemisen yhteydessä.
              </p>
            </div>
          </div>

          <div class="flex flex-col md:flex-row items-center justify-between gap-6 pt-6 border-t border-gray-100">
            <div>
              <p class="text-sm text-gray-400 uppercase tracking-widest font-bold mb-2">Kysy lisätietoja ja merkintäohjeet</p>
              <p class="text-xl font-black text-brand-dark">Mikael Järvenkylä</p>
              <p class="text-[#0f0a29] font-bold">+358 50 3000 111</p>
              <p class="text-sm text-gray-500 mt-1">Professional Inventor & Product Developer TEAT, YJEAT<br/>ROBOLINE GROUP Oy - Founder shareholder, Chairman of the Board</p>
            </div>
            <a href="index.html#ota-yhteytta" class="w-full md:w-auto text-center inline-flex items-center justify-center bg-[#0f0a29] text-white font-black px-10 py-5 rounded-full hover:bg-cyan-500 hover:text-[#0f0a29] transition-all transform hover:scale-105 shadow-xl text-lg uppercase tracking-widest whitespace-nowrap">
              OTA YHTEYTTÄ
            </a>
          </div>

        </div>
      </div>
```
