Welcome to the Vef2-H-pverkefni1 wiki!

Kröfur lagðar hér: [vef2-2026-h1 Kröfulýsing](https://github.com/vefforritun/vef2-2026-h1?tab=readme-ov-file#kr%C3%B6ful%C3%BDsing)

Okkar verkefni mun vera byggð á viðburðaplan frá: [vef1-2022-h2](https://github.com/vefforritun/vef1-2022-h2)


🔲 Óklárað.

🛠️ er unnið á.

✅ Klárað.

### Gagnagrunnur og gögn 🛠️ 
 * Nota skal postgres gagnagrunn og setja upp a.m.k. sex töflur sem tengjast á einhvern máta.✅
 * Nota skal viðeigandi virkni til að merkja dálka, t.d.
   * Setja sem auðkenni (primary key).
   * Merkja tengingar (foreign key).
   * Merkja sem einstakt (unique).
   * Merkja reiti sem viðeigandi gagnatag (strengir, tölur, dagsetningar, texti).
   * Setja viðeigandi lengd á reiti.
 * Í gagnagrunninn skal hlaða inn viðeigandi gögnum fyrir verkefnið, a.m.k. 50 færslum í heildina.
 * Nota má beinar SQL fyrirspurnir eða tól eins og [prisma](https://www.prisma.io/).
 * Hægt er að útbúa testgögn eða nota þjónustu eins og [faker](https://github.com/faker-js/faker).
 * Ef verkefni 2 eða 3 var hýst á Render getur verið að ekki sé hægt að útbúa annan gagnagrunn, þá er hægt að nota aðra hýsingu eða sérstaka gagnagrunnshýsingu, t.d. [Neon](https://neon.tech/).
### Vefþjónustur 🔲 
 * Útfæra skal REST vefþjónustur til að útfæra alla virkni í verkefninu.
 * Huga skal að hönnun og uppsetningu á vefþjónustum:
   * Staðfesta (validation) þarf og hreinsa öll gögn (sanitization) sem send eru inn af notendum, bæði óauðkenndum og stjórnendum.
   * Nota skal JSON í öllum samskiptum.
   * GET á / skal skila lista af öllum slóðum í mögulegar aðgerðir.
   * Ef beðið er um eitthvað sem ekki er til skal skila 404.
   * Ef beðið er um einingu eða reynt að framkvæma aðgerð sem ekki er leyfi fyrir skal skila 401.
   * Allar niðurstöður sem geta skilað mörgum færslum (fleiri en 10) skulu skila síðum.
   * Ef villur koma upp skal skila 400 með viðeigandi villuskilaboðum.
   * Huga að samræmi á heitum, slóðum og villuskilaboðum.
### Notendaumsjón 🛠️ 
* Setja skal upp notendaumsjón sem skiptist a.m.k. í tvennt: óauðkenndan notanda og stjórnanda. Geyma skal a.m.k. fyrir hvern notanda:
  * Auðkenni, t.d. netfang eða notendanafn.
  * Lykilorð, geymt á öruggan máta.
  * Staða, hvort sem almennur notandi eða stjórnandi.
  * Óauðkenndur notandi getur skoðað einhver gögn og framkvæmt a.m.k. eina aðgerð.
  * Stjórnendur geta breytt, bætt við, og eytt efni (CRUD aðgerðir.)
  * Nota skal JWT token og geyma notendur í gagnagrunni. Útfæra þarf auðkenningu, nýskráningu notanda og middleware sem passar upp á heimildir stjórnenda.
  * Útbúa skal í byrjun einn stjórnanda með notandanafn admin og þekkt lykilorð, skrá skal lykilorð í README verkefnis. ✅
  * Notið pakka til að setja upp auðkenningu, t.d. [passport fyrir express](https://www.passportjs.org/) eða [Better Auth með Hono](https://hono.dev/examples/better-auth).

Ekki þarf að útfæra:
1. Staðfesting á netfangi.
2. „Týnt lykilorð“ virkni.

### Myndastuðningur 🛠️ 
Allar myndir skal geyma í [Cloudinary](https://cloudinary.com/) eða [imgix](https://imgix.com/), bæði þær sem settar eru upp í byrjun og þær sem sendar eru inn gegnum vefþjónustu.

Aðeins ætti að leyfa myndir af eftirfarandi tegundum (mime type):
   * jpg, image/jpeg
   * png, image/png

Aukalega eða í staðinn fyrir myndastuðning er líka hægt að setja upp vídeóstuðning með [Mux](https://www.mux.com/).

### Tæki, tól og test 🔲 
Nota má Express, Hono eða önnur framework fyrir vefþjónustur, berið önnur framework undir Óla áður en lagt er af stað.

Setja skal upp eslint fyrir JavaScript. Engar villur skulu koma fram ef npm run lint er keyrt. Leyfilegt er að skilgreina hvaða reglusett er notað, ekki er krafa um að nota það sem hefur verið notað í öðrum verkefnum.

krifa skal próf (test) fyrir a.m.k.:
* fjóra endapunkta, þar sem
* a.m.k. einn krefst auðkenningar
* a.m.k. einn tekur við gögnum

Í README skal tiltaka hvernig test eru keyrð. ✅

### Öryggi 🛠️  
Almennt skal huga að öryggi m.t.t. OWASP top 10. Þetta á sérstaklega við notendaumsjón og þegar tekið er við gögnum.

### Hýsing 🛠️  
Setja skal upp vefinn í hýsingu (t.d. Render eða Railway) sem er tengd við GitHub með postgres settu upp.