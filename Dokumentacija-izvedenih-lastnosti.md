****Za lažje razumevanje priporočen pregled izvorne kode! Tam so tudi vidni _NAČINI UPORABE_****

# Dokumentacija izvedenih lastnosti (Datoteke, ki so uporabljene pri končnem izdelku)



## vozlisce

* ### Imports
   Za delovanje je potrebno, da so naloženi vsi moduli, ki se ob zagonu naložijo

* ### Globalne spremenljivke
   Z spremenljivkami VIEW_WIDTH in VIEW_HEIGHT nastavimo resolucijo odjemalca, VIEW_FOV pa lahko spremenimo, če želimo spremeniti vidno polje kamere.

* ### BasicSynchronousClient
   zaradi uporabe modula Pygame za vnos tipkovnice ter risanja slik in vmesnikov ter zaradi lažjega pregleda celotne kode je uporabljen razred, v katerem je vse "enkapsulirano" po potrebi

   * #### init
      Definirane pomembne spremenljivke, ki so uporabljene skozi celoten razred
   * #### camera_blueprint
      Vrne CARLA blueprint za kamero, preko katere dobivamo sliko.
   * #### set_synchronous_mode
      Nastavi način delovanja na sinhroniziran način, kar pomeni, da lahko simulacijo poženemo na manj zmogljivem računalniku ter to posnamemo, posnetek pa predvajamo nazaj pohitren, da vidimo delvanje v realnem času.
   * #### setup_car
      Ustvari vozilo, katerega lahko uporabnik ali logika avtonomne vožnje upravlja
   * #### setup_camera
      Ustvari kamera, iz katere program dobiva sliko (uporabi globalno spremenljivko za FOV)
   * #### calculate_speed
      Izračun hitrosti v vrednost iz Carla.Vector3D
   * #### control
      Funkcija, ki krmili vozilo glede na vnos tipkovnice oz. izvaja avtonomno vožnjo glede na parametre, ki so nastavljeni po obdelavi pridobljenih podatkov
   * #### set_image
      Sinhrono pridobivanje slike iz kamere simulatorja
   * #### render_detected
      Izris zaznanih semaforjev ter vozil na sliki
   * #### render_text
      Izpis besedila na zaslon na poljubnem mestu (x,y)
   * #### render_gui
      Izris in izpis uporabniškega vmesnika, da je uporabniku znano trenutno stanje spremenljivk
   * #### render
      Obdelava slike (klic eksternih funkcij za zaznavanje semaforjev, cestišča ter vozil) ter klicanje pod-funkcij za izris specifičnih reči.
   * #### game_loop
      Glavna zanka, preko katere se za vsak "frame" oz. moment simulacije kličejo zgoraj ostale funkcije razreda.

* ### main
   Vstopna funkcija, preko katere se požene celoten program




## detect_drivable

* ### detect_drivable_area
   Iz slike funkcija zazna vozno površino ter to vrne v formatu numpy.transpose

* ### detect_lane_position (trenutno še impementirano direktno v vozlišču)
   Funkcija iz trenutnega stanja zazna, ali je potrebno zaviti levo / desno za ohranjanje vozila v pasu, ter to informacijo vrne




## detect_vehicles


* ### find_items
   Iz vseh prepoznanih objektov sortira samo vozila, ki pridejo v poštev za simulator.

* ### get_vehicles
   Funkcija pokliče vse druge funkcije, trenutno find_items

* ### get_distance_ahead (planirano)
   Vrne razdaljo avtomobila pred nami

* ### check_vehicle_ahead (planirano)
   Preveri, ali je katero izmed zaznanih vozil dejansko pred nami, v primeru da je, kliče get_distance_ahead



## detect_trafficLights

* ### detectDominantLight
   Na vhodni sliki (obrez semaforja) se naredi histogram, funkcija pa na podlagi tega vrne zaznano barvo semaforja v obliki RGB

* ### extractTrafficLights
   Iz seznama razpoznanih objektov prednaučenega modela izvlečemo samo semaforje ter jih shranimo v bolj človeku prijazen format za nadalnjo obdelavo.

* ### getTrafficLightStates
   Za vsak zaznan semafor iz originalne slike izrežemo samo tisti del, na katerem je ta semafor, ter za vsak izrezek kljičemo detectDominantLight, vrnemo seznam vseh luči ter njihovih stanj

* ### get_focus_light
   Iz seznama luči z njihovimi stanji si po neki logiki odločanja izberemo semafor, katerega označimo kot "glavni semafor", kar pomeni, da se bo logika avtonomne vožnje sklicovala po njegovem stanju

* ### get_trafficLights
   Funkcija kliče vse druge funkcije, iz originalne slike kot vhod vrne končen seznam vseh semaforjev, njihovih stanj ter izbran glavni semafor.




# Pregled preostalih datotek, vključenih v Anticrash repository
* simple_controls.py - Program, kjer je bilo originalno razvito upravljanje avtomobila s tipkovnico.
* requirements.txt - seznam zahtevanih Python modulov, ki jih je potrebno namestiti v virtualno okolje za pravilno delovanje projekta
* project.zip - pakirana verzija projekta z primeri slik delovanja
* prepare_server.py - skripta ki optimizira delovanje serverja, predenj je to bilo vgrajeno v vozlisce.
* node.py - prva verzija vozlisca, ki ni delovala
* object_detection.py - zaznavane vozil, samostojno
* manual_control.py - primer priloženega carla programa, ki ima implementirano ogromno stvari
* main.py - prvo testiranje pridobivanja slike iz simulatorja
* lane_detection.py - zaznavanje vozišča / pasov, samostojno
* init_script.py - skirpta za pripravo strežnika, predenj je nastalo vozlišče
* drivable_detect.py - nadgradnja lane_detection.py
* carlatest.py - osnoven program za delovanje simulatorja carla.
* vozlosce/ - mapa, ki vsebuje trenutno "release" verzijo produkta
* trafficLight/detect_trafficLights_standalone.py - zaznavanje semaforjev, samostojno
* projektne_vaje/ - kratek demo dela projekta za zahtevano vajo predmeta URG
