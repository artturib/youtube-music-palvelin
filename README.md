# Kevyt musiikkisoitin

Yksi staattinen sivu (`index.html`), joka soittaa musiikkia YouTuben virallisella upotussoittimella.
Sivu pitää avata http(s)-osoitteesta. Suoraan tiedostona avattuna YouTube-soitin ei toimi.

## Paikallinen kokeilu

    python3 -m http.server 8080

## Haku ja soittolistat

Kappaleen linkin voi liittää hakukenttään heti. Haku ja soittolistalinkit vaativat ilmaisen API-avaimen:

1. Luo projekti: https://console.cloud.google.com/
2. Ota käyttöön "YouTube Data API v3".
3. Luo API-avain kohdassa Credentials. Rajaa se tähän rajapintaan ja sivusi osoitteeseen (HTTP referrer).
4. Liitä avain sivun Asetuksiin. Älä kirjoita sitä `index.html`-tiedostoon.

Soittolistan pitää olla julkinen tai piilotettu (unlisted), ei yksityinen.

## Omat soittolistat

1. Luo Google Cloudissa OAuth Client ID, tyyppi "Web application".
2. Lisää "Authorized redirect URIs" -kohtaan sivun koko osoite loppukauttaviivoineen, esim. `https://kayttaja.github.io/repo/`.
3. Lisää oma Google-tilisi testikäyttäjäksi (Audience, Test users).
4. Liitä Client ID sivun Asetuksiin ja paina "Kirjaudu Googlella".

Sivu pyytää oikeuden hallita YouTube-tiliä, koska listojen muokkaus vaatii sen. Se muuttaa listoja vain napeista. Googlen tunniste vanhenee tunnissa, mutta sivu uusii sen itse: avattaessa siirtymällä ja käytön aikana pienessä ikkunassa (salli ponnahdusikkunat).
Testitilassa Google vaatii uuden hyväksynnän noin viikon välein. "Publish app" (Audience) poistaa sen.

Listat soivat oletuksena sekoitettuna. "Hae omista listoista" etsii listojen nimistä ja kappaleista.
Ensimmäinen haku lukee kaikki listat (enintään noin 1000 kappaletta listaa kohden). Lataa sivu uudelleen, jos muutat listoja.
