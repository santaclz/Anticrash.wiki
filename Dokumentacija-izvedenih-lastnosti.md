****Za lažje razumevanje priporočen pregled izvorne kode! Tam so tudi vidni _NAČINI UPORABE_****

# Dokumentacija izvedenih lastnosti (Datoteke, ki so uporabljene pri končnem izdelku)



## vozlisce

* ### Imports
   Za delovanje je potrebno, da so naloženi vsi moduli, ki se ob zagonu naložijo (ti, ki so priloženi v requirerments.txt)

* ### Globalne spremenljivke
  - VIEW_WIDTH (pixels)
  - VIEW_HEIGHT (pixels)
  - VIEW_FOV (degrees)
   
   Z spremenljivkami VIEW_WIDTH in VIEW_HEIGHT nastavimo resolucijo odjemalca, VIEW_FOV pa lahko spremenimo, če želimo spremeniti vidno polje kamere.

* ### class BasicSynchronousClient(object)
   zaradi uporabe modula Pygame za vnos tipkovnice ter risanja slik in vmesnikov ter zaradi lažjega pregleda celotne kode je uporabljen razred, v katerem je vse "enkapsulirano" po potrebi. Kliče se brez vhodnih parametrov, shranjeno v spremenljivko.

   * #### def init(self)
      Definirane pomembne spremenljivke, ki so uporabljene skozi celoten razred. Ne potrebuje vhodnih parametrov ter ne vrača izhodnih parametrov
   * #### def camera_blueprint(self)
      Ne zahteva vhodnih parametrov, vrne **CARLA blueprint** za kamero, preko katere dobivamo sliko, ki je resolucije globalnih spremenljivk VIEW_WIDTH in VIEW_HEIGHT z vidnim kotom VIEW_FOV.
   * #### def set_synchronous_mode(self, synchronous_mode)
      Nastavi način delovanja na sinhroniziran način (ali pa ga izklopi), kar pomeni, da lahko simulacijo poženemo na manj zmogljivem računalniku ter to posnamemo, posnetek pa predvajamo nazaj pohitren, da vidimo delvanje v realnem času. Vhodni parameter _synchronouse_mode_ je True/False, funkcija pa ne vrača ničesar.
   * #### def setup_car(self)
      Ustvari vozilo, katerega lahko uporabnik ali logika avtonomne vožnje upravlja. Ne sprejma vhodnih parametrov in ne vrača ničesar.
   * #### def setup_camera(self)
      Uporabi _camera_blueprint_ da ustvari kamero v simulaciji ter jo pozicionira na pravilno mesto avta. Nima vhodnih ali izhodnih parametrov.
   * #### calcualte_speed(self, car)
      Prejme objekt avto (_car_), za katerega izračuna hitrost ter jo vrne kot izhodni parameter.
   * #### def control(self, car)
      Funkcija, ki krmili vozilo glede na vnos tipkovnice oz. izvaja avtonomno vožnjo glede na parametre, ki so nastavljeni po obdelavi pridobljenih podatkov. Vhodni parameter je avto, ki ga želimo nadzirati. Funkcija vedno vrne boolean _False_, razen, če je bila pritisnjena tipka ESC, v katerem primeru vrne boolean _True_.
   * #### def set_image(weak_self, img)
      Sinhrono nastavljanje slike pridobljene iz simulatorja. Funkcija prejme šibko referenco _weak_self_ na razred (ker včasih ne dobimo slike), ter sliko _img_, katero nastavimo kot trenutno sliko. Funkcija ne vrača ničesar.
   * #### def render_detected(self, display, boxes)
      Izris zaznanih semaforjev ter vozil na sliki. Funkcija prejme _display_ (trenuten frame) in _boxes_ (seznam semaforjev in vozil). Izriše bounding box vsakega elementa seznama pod pogojem, da ima ta "ugib" dovolj veliko vrjetnost (možno dinamično nastavljati). Funkcija ne vrača ničesar.
   * #### def render_text(self, display, text, position, color=(255,255,255))
      Funkcija za izpisovanje besedila na zaslon. Prejme trenutni frame (_display_), besedilo (_text_), koordinate za izpis oblike (x,y) (_position_) ter barvo v rgb (_color_), ki pa je privzeto bela. Funkcija ne vrača ničesar.
   * #### def render_gui(self, display)
      Izris in izpis uporabniškega vmesnika, da je uporabniku znano trenutno stanje spremenljivk. Funkcija prejme trenuten zaslon (frame), na katerega nariše GUI. Funkcija ne vrača ničesar.
   * #### def render(self, display)
      Obdelava slike (klic eksternih funkcij za zaznavanje semaforjev, cestišča ter vozil) ter klicanje pod-funkcij za izris specifičnih reči. Funkcija sprva pretvori pridobljeno sliko (_display_) v RGB numpy array, nad katerim dalje operira. Z pretvorjenim numpy array se kličeta dva naučena modela, ki sta naložena v VRAM (en za semaforje ter vozila, drugi za cestišče). Nad rezultati modelov se kličejo razne funkcije za obdelavo podakov ter nastavljanje parametrov za avtonomno vožnjo / risanje. Funkcija ne vrača ničesar.
   * #### def game_loop(self):
      Funkcija, ki nastavi začetno okolje ter začne izvajanje simulacije. Ne prejme vhodnih spremenljivk ter ne vrača ničesar. Sprva se definirajo fonti, odjemalec za povezavo na server (simulator), razne nastavitve simulacije (npr vreme) ter model avta ter kamera. Nato se izvaja simulacija v neskončni zanki, katere izhodni pogoj je, da uporabnik pritisne tipko ESC. Ob izhodu iz zanke se počistijo ustvarjeni modeli / senzorji.

* ### def main()
   Vstopna funkcija, preko katere se požene celoten program. Ni vhodnih ali izhodnih parametrov.




## detect_drivable

* ### def detect_drivable_area(input_img, model)
   Iz slike funkcija zazna vozno površino ter to vrne v formatu _numpy.transpose_. Funkcija prejme kot vhod sliko (numpy array) ter rezultate, ki jih je vrnila naučena nevronska mreža za cestišče. Funkcija interpretira pridobljene rezultate, da je z njimi lažje delati.

* ### def detect_lane_position() (trenutno še ni impementirano)
   Funkcija iz trenutnega stanja zazna, ali je potrebno zaviti levo / desno za ohranjanje vozila v pasu, ter to informacijo vrne




## detect_vehicles


* ### def find_items(results, class_list)
   Iz vseh prepoznanih objektov sortira samo vozila, ki pridejo v poštev za simulator. Funkcija prejme rezultate prepoznavanja nevronske mreže (_results_) ter seznam elementov (_class_list_), katere naj izloči iz vseh rezultatov.

* ### def get_vehicles(results, out_queue)
   Funkcija pokliče vse druge funkcije, trenutno find_items. Vhodni parameter so rezultati nevrnoske mreže ter izhodna vrsta, v katero naj pošlje svoje rezultate. Rezultati so seznam vozil, izločenih iz rezultatov nevronske mreže.

* ### def get_distance_ahead() (ni še implementirano)
   Vrne razdaljo avtomobila pred nami.

* ### def check_vehicle_ahead() (ni še implementirano)
   Preveri, ali je katero izmed zaznanih vozil dejansko pred nami, v primeru da je, kliče get_distance_ahead



## detect_trafficLights

* ### def detectDominantLight(image)
   Na vhodni sliki (obrez semaforja) se naredi histogram, funkcija pa na podlagi tega vrne zaznano barvo semaforja v obliki RGB. Vhodni parameter je rgb slika _image_, izhodni pa bara v formatu RGB (x,y,z).

* ### def extractTrafficLights(results)
   Iz seznama razpoznanih objektov prednaučenega modela izvlečemo samo semaforje ter jih shranimo v bolj človeku prijazen format za nadalnjo obdelavo. Vhodni podatek _results_ je rezultat zaznavanja nevrnoske mreže, izhodni pa Python seznam (List). 

* ### def getTrafficLightStates(trafficLights, image)
   Za vsak zaznan semafor iz originalne slike se izreže samo tisti del, na katerem je ta semafor, ter za vsak izrezek klicana funkcija detectDominantLight, vrnjen seznam vseh luči ter njihovih stanj. Vhodni parameter je celotna slika oblike numpy array (_image_) ter seznam vseh semaforjev (_trrafficLights_). Izhodni parameter je dopolnjen seznam _trafficLightStates_, ki vsebuje prepoznane barve za vsak prepoznan semafor. Barvse so sledeče:

* ### def get_focus_light(img_x, lights)
   Iz seznama luči z njihovimi stanji je po neki logiki odločanja izbran semafor, označen kot "glavni semafor", kar pomeni, da se bo logika avtonomne vožnje sklicovala po njegovem stanju. Vhodni parameter je seznam semaforjev z njihovimi prepoznanimi stanji, izhodni parameter pa enak seznam, kjer je glavni semafor označen z posebnim stanjem. V izhodnem seznamu so tudi izločeni semaforji glede na pogoje funkcije (npr pozicija ali verjetnost).

* ### def get_trafficlights(img, recognized, out_queue)
   Funkcija kliče vse druge funkcije, iz originalne slike kot vhod vrne končen seznam vseh semaforjev, njihovih stanj ter izbran glavni semafor. Vhodni parametri so bgr numpy array slika _img_, rezultati nevronske mrerže _recognized_ ter izhodna vrsta _out_queue_, v funkcija vrne svoj izhodni parameter, seznam semaforjev ter njihovih stanj. Tipi semaforjev so sledeča:

      RED - navaden rdeč semafor
      GREEN - navaden zelen semafor
      BLUE - semafor, za katerega ne vemo trenutnega stanja
      VIOLET - glavni semafor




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
