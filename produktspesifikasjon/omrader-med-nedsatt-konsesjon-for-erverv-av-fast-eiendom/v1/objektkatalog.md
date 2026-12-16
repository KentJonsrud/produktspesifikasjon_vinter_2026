### Datamodell

**Kilde:** [OGC API - Features](https://inndelinger.api.kartverket.no/v1)





<a href="v1_feature_catalogue.png" title="Klikk for stor visning"><img src="v1_feature_catalogue.png" alt="Datamodell V1" style="max-width: 100%; height: auto;" /></a>

#### Bopliktområde

Områder med nedsatt konsesjonsgrense (boplikt) etter konsesjonsloven § 7, med tilhørende forskriftsreferanse og materielle vilkår.

Geometri:<br />Elementtype: feature<br />Type: geometry-any<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25833"><http://www.opengis.net/def/crs/EPSG/0/25833></a><br />Koordinatreferansesystem (crs):<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/25833"><http://www.opengis.net/def/crs/EPSG/0/25833></a><br />• <a href="http://www.opengis.net/def/crs/OGC/1.3/CRS84"><http://www.opengis.net/def/crs/OGC/1.3/CRS84></a>

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry-any</td>
      <td></td>
    </tr>
    <tr>
      <td>lokal<wbr />Id</td>
      <td>Unik identifikator (UUID) for bopliktområdet.<br />OGC-rolle: id</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenavn</td>
      <td>Offisielt navn på kommunen bopliktområdet tilhører, med språk og rekkefølge.</td>
      <td>object</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td>Firesifret kommunenummer for kommunen bopliktområdet tilhører.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>forskriftsreferanse</td>
      <td>URL til forskrift (Lovdata).</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>ikrafttredelse</td>
      <td>Tidspunkt for forskriftens ikrafttredelse.</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphevelse</td>
      <td>Tidspunkt for forskriftens opphevelse, dersom fastsatt.</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>Tidspunkt for siste endring på objektet.</td>
      <td>date-time (string)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>malemetode</td>
      <td>Metode som ligger til grunn for registrering av bopliktområdene.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gjelder<wbr />Kun<wbr />Del<wbr />Av<wbr />Kommunen</td>
      <td>Angir om bopliktområdet kun gjelder deler av kommunen (true) eller hele kommunen (false).</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gjelder<wbr />For<wbr />Brukt<wbr />Som<wbr />Helarsbolig</td>
      <td>Angir om nedsatt konsesjonsgrense med boplikt gjelder for bebygd eiendom som er eller har vært brukt som helårsbolig.</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gjelder<wbr />For<wbr />Bolig<wbr />Ikke<wbr />Tatt<wbr />IBruk</td>
      <td>Angir om nedsatt konsesjonsgrense med boplikt gjelder for bolig under oppføring eller bolig som ikke er tatt i bruk som helårsbolig.</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gjelder<wbr />For<wbr />Ubebygd<wbr />Boligtomt</td>
      <td>Angir om nedsatt konsesjonsgrense med boplikt gjelder for ubebygd tomt regulert til boligformål.</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>har<wbr />Unntak<wbr />Fra<wbr />Slektskapsunntak</td>
      <td>Angir om kommunen har innført unntak fra slektskapsunntaket.</td>
      <td>boolean</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>andre<wbr />Lokale<wbr />Avgrensninger</td>
      <td>Andre lokale begrensninger eller vilkår som ikke dekkes av de andre feltene.</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>
