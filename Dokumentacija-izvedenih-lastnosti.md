**Za lažje razumevanje priporočen pregled izvorne kode!**

# Dokumentacija izvedenih lastnosti



## vozlisce

### Imports
Za delovanje je potrebno, da so naloženi vsi moduli, ki se ob zagonu naložijo

### Globalne spremenljivke
Z spremenljivkami VIEW_WIDTH in VIEW_HEIGHT nastavimo resolucijo odjemalca, VIEW_FOV pa lahko spremenimo, če želimo spremeniti vidno polje kamere.

### BasicSynchronousClient
zaradi uporabe modula Pygame za vnos tipkovnice ter risanja slik in vmesnikov ter zaradi lažjega pregleda celotne kode je uporabljen razred, v katerem je vse "enkapsulirano" po potrebi

#### init
Definirane pomembne spremenljivke, ki so uporabljene skozi celoten razred
#### camera_blueprint
Vrne CARLA blueprint za kamero, preko katere dobivamo sliko.
#### set_synchronous_mode
Nastavi način delovanja na sinhroniziran način, kar pomeni, da lahko simulacijo poženemo na manj zmogljivem računalniku ter to posnamemo, posnetek pa predvajamo nazaj pohitren, da vidimo delvanje v realnem času.
#### setup_car
Ustvari vozilo, katerega lahko uporabnik ali logika avtonomne vožnje upravlja
#### setup_camera
Ustvari kamera, iz katere program dobiva sliko (uporabi globalno spremenljivko za FOV)
#### calculate_speed
Izračun hitrosti v vrednost iz Carla.Vector3D
#### control
Funkcija, ki krmili vozilo glede na vnos tipkovnice oz. izvaja avtonomno vožnjo glede na parametre, ki so nastavljeni po obdelavi pridobljenih podatkov
#### set_image
Sinhrono pridobivanje slike iz kamere simulatorja
#### render_detected
Izris zaznanih semaforjev ter vozil na sliki
#### render_text
Izpis besedila na zaslon
#### render_gui
Izris in izpis uporabniškega vmesnika, da je uporabniku znano trenutno stanje spremenljivk
#### render
Obdelava slike (klic eksternih funkcij za zaznavanje semaforjev, cestišča ter vozil) ter klicanje pod-funkcij za izris specifičnih reči.
#### game_loop
glavna zanka, preko katere se za vsak "frame" oz. moment simulacije kličejo 

### main
Vstopna funkcija, preko katere se požene celoten program




## detect_drivable




## detect_vehicles




## detect_trafficLights