# My Updater by Bzyk83

Wtyczka dla systemu Enigma2 do pobierania list kanałów autorstwa bzyk83. Działa na starych i nowych obrazach, z Pythonem 2.6, 2.7 i 3.x. Zalecana dla nboxa.

Do wersji 1.2.1 wtyczka nazywała się **Bzyk83_Listy**. To ta sama wtyczka, a ustawienia, kopie i pobrana lista zostają po aktualizacji. Po aktualizacji z poziomu wtyczki jej katalog zmieni nazwę z `Bzyk83_Listy` na `MyUpdater_Bzyk83` przy następnym restarcie GUI.

[![Okno wtyczki My Updater by Bzyk83](screeny/01.jpg)](screeny/01.jpg)

## Co robi

- Pobiera listy kanałów: HB 13E, 2x1, 3x1, 4x1, 5x1, 6x1 i 8x1. Przy każdej pokazuje datę wersji. Gdy jest nowsza wersja Twojej listy, jej wiersz jest zielony.
- Przed podmianą zapisuje kopię obecnej listy. Żółty przycisk ją przywraca, a w tunerze zostają 3 ostatnie kopie.
- Niebieski przycisk włącza autoaktualizację: wtyczka co 12 godzin sprawdza, czy jest nowsza wersja Twojej listy.
- Gdy pojawi się nowa wersja wtyczki, zapyta, czy ją zainstalować.

Lista zastępuje obecne bukiety i plik `satellites.xml` w `/etc/enigma2`. Kopia obejmuje bukiety i kanały, ale nie `satellites.xml`.

## Instalacja komendą

Zaloguj się na tuner przez SSH lub Telnet (użytkownik `root`), wklej komendę i naciśnij Enter. Pobierze ona najnowszą wersję, sprawdzi sumę kontrolną, zainstaluje wtyczkę i zrestartuje GUI (obraz zniknie na chwilę).

```sh
U=https://raw.githubusercontent.com/bzyk83/My-Updater-by-Bzyk83/main; cd /tmp && V=$(wget -qO- $U/plugin.update.json | sed -n 's/.*"version": *"\([^"]*\)".*/\1/p') && [ -n "$V" ] && F=enigma2-plugin-extensions-myupdater-bzyk83_${V}_all.ipk && wget -O "$F" "$U/$F" && wget -O "$F.sha256" "$U/$F.sha256" && sha256sum -c "$F.sha256" && opkg install "/tmp/$F" && rm -f "$F" "$F.sha256" && init 4 && sleep 3 && init 3
```

Wtyczkę znajdziesz potem w menu wtyczek jako **My Updater by Bzyk83**.

## Instalacja ręczna (stare obrazy, np. nbox)

Na starych obrazach `wget` często nie obsługuje https i komenda nie zadziała. Wtedy:

1. Pobierz na komputer plik `My_Updater_by_Bzyk83_….zip` z tego repozytorium i go rozpakuj. Plik `aktualizacja_….zip` jest tylko dla samej wtyczki.
2. Wgraj cały katalog `MyUpdater_Bzyk83` przez FTP do `/usr/lib/enigma2/python/Plugins/Extensions/`. Jeśli jest tam katalog `Bzyk83_Listy` z dawną wersją, usuń go.
3. Zrestartuj GUI.

Sama wtyczka ma własną obsługę https, więc listy i aktualizacje pobierze także na takim obrazie. Na starym tunerze może to potrwać kilka minut.

## Gdy coś nie działa

- **Błąd certyfikatu lub SSL przy instalacji komendą:** sprawdź komendą `date`, czy tuner ma poprawną datę. Potem wpisz `opkg update; opkg install wget ca-certificates` i spróbuj ponownie albo zainstaluj ręcznie.
- **Wtyczki nie ma w menu:** zrestartuj cały tuner komendą `reboot`.
- **Lista się nie pobiera:** szczegóły są w pliku `/tmp/bzyk83_listy.log`.
