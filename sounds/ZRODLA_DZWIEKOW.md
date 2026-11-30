# Dźwięki do dem Big Bad Tank

Pliki .mp3 (mono, 96 kb/s, znormalizowane do -1 dB). `snd.js` to te same pliki jako base64 (`window.SND`) do wklejenia w artefakt.

Źródła (pobrane z repozytorium OpenHV, mods/hv/bits/audio):
- explosion01-08, heavycannonfire01, howitzerfire01-02, tankfire01-03, machinegunburst01-02, heavymgburst01-02, rocketlaunch01-03: paczka "military sounds" qubodup (freesound pack 4366), nagrania wojska USA, domena publiczna.
- machinegun_SuperPhat, machine_gun_pgi, explosion_juverisetila, mine_explosion (qubodup), klink: CC0.

## generated/ (dodane w wątku pociągów pancernych)
Ogony i dźwięki bez nagrań, wygenerowane skryptem `gen.py` (numpy/scipy) + metalowe uderzenia Kenney "Impact Sounds" (CC0): g_gun_a/how/small (echo terenu do wystrzałów), g_exp_* (dudnienie i grudki ziemi), g_hit_* (trafienie w pancerz z dzwonieniem metalu), g_plane (pętla silnika), g_whistle/g_bomb (świst), g_ric_* (rykoszet), g_amb (pętla tła bitwy).
W demie są nakładane na nagrania z tego folderu + pogłos, tłumienie z odległością, stereo i opóźnienie dźwięku.

## ai/ (wersja 12)
Wygenerowane lokalnie modelem Stable Audio 3 Medium w ComfyUI (skrypt 	ools/gen_sounds.py, potem ffmpeg: przycięcie ciszy i normalizacja). Nie są to cudze nagrania; przed komercyjnym wydaniem gry trzeba sprawdzić licencję samego modelu Stable Audio 3. Gra ładuje je przed generated/; ?stare-dzwieki w adresie przywraca stary zestaw. odsluch.html pozwala porównać nowe ze starymi.

## Prawdziwe nagrania z domeny publicznej (wersja 12)
- `nps_cannon.mp3` – wystrzał armaty, National Park Service, Natural Sounds and Night Skies Division (https://www.nps.gov/subjects/sound/sounds-cannon.htm). Galeria NPS: pliki w domenie publicznej, prośba o podanie źródła. W grze to dodatkowa warstwa przy działach od 200 mm.
- `dvids_tank.mp3` – wystrzał czołgu z filmu DVIDS „Tank Gunnery” (https://www.dvidshub.net/video/640416/tank-gunnery), oznaczony jako domena publiczna. Warstwa przy mniejszych działach głównych.
Inne filmy DVIDS, które sprawdziłem (956794, 984338), mają podkład muzyczny pod strzałami, więc ich nie użyłem. `tools/find_shots.py` wyszukuje i wycina strzały z nagrań.

## dvids/ (biblioteka z nagrań wojska USA)
40 wystrzałów i 16 fragmentów pracy silników wyciętych automatycznie z 79 filmów B-roll serwisu DVIDS oznaczonych jako domena publiczna (lista: `lista_filmow.tsv`, źródło każdego klipu z minutą w `zrodla.json` i `odsluch.html`). Skrypty: `tools/harvest_dvids.py` (pobiera i tnie), `tools/pick_library.py` (wybiera najmocniejsze, odrzuca mowę i muzykę). W grze strzal_00–03 grają przy działach głównych poniżej 200 mm.
