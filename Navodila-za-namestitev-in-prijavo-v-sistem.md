1. Prenos kode z Github strani:

1. Namestitev Python: `sudo apt-get install python3.8`
2. Namestitev pipenv: `pip install virtualenv`
3. Prenos Kode z Github strani: `git clone https://github.com/santaclz/Anticrash.git`
4. Pomik v prenešeno mapo `cd Anticrash/`
5. Namestitev Python okolja:

`python3 -m venv carla_environment`

`source carla_environment/bin/activate`

`pip install -r requirements.txt`

6. Namestitev CARLA verzije 0.9.13: https://carla.readthedocs.io/en/latest/start_quickstart/
   * Priporočena izbira A (Debian CARLA installation)
   * Priporočena izbira C (Downloadable Python package)
7. Namestitev Pytorch: https://pytorch.org/get-started/locally/
   * Če GPU podpira, priporočena izbira CUDA za hitrejše delovanje, drugače CPU
   ![image](https://user-images.githubusercontent.com/81443732/175815927-8aade547-e594-4b2c-adad-28e78a454096.png)
8. Zagon CARLA serverja iz root imenika, kamor je simulator nameščen:
   `./CarlaUE4.sh -quality-level=Low`
   * Če računalnik zmore, priporočena izbira "Epic" namesto "Low"
9. Pomik v imenik vozlisce prenesene kode z Githuba: `cd <pot-do-imenika-Anticrash>/vozlisce`
10. Zagon naše rešitve (ko je konzola v virtualnem okolju carla_environment): `python3 vozlisce.py`

## Uporabne informacije
- Ob prvotnem zagonu vozlišča se bodo prenesli modeli, uporabljeni za zaznavanje
- Ko je vklopljena avtonomna vožnja, je ročno krmiljenje vozila onemogočeno
- Tipke za izklop je včasih potrebno pritisniti za malenkost dlje kot navaden klik, da so registrirane (zaradi obremenjenosti)
- Tipka za vkop / izklop avtonomne vožnje je extremno reaktivna, če ni vklopljeno nobeno zaznavanje, kar pomeni da se lahko več krat aktivira že ob hitrem enojnem kliku (zaradi tega v zgornjem levem kotu program prikazuje stanje trenutno vklopljenih stvari)
- Vsa proizvodnja in testiranje je bilo izvedeno  ***samo*** v okolju Linux