# Programowanie Full-Stack w Chmurze Obliczeniowej

      Marek Prokopiuk
      grupa dziekańska: 2.3
      numer albumu: 097710
## Laboratorium 6<br>Aktualizacja parametrów wdrożenia aplikacji. Strategie i historia aktualizacji. Przywracanie poprzednich wersji aplikacji
<p align="justify">Przedstawione zostało rozwiązanie zadania do laboratorium 6 dotyczącego aktualizacji parametrów wdrożenia aplikacji, strategii oraz historii aktualizacji, a także przywracania poprzednich wersji aplikacji. Celem zadania było przygotowanie i przeanalizowanie procesu aktualizacji wdrożenia aplikacji w środowisku Kubernetes. Zadanie polegało na utworzeniu pliku YAML stanowiącego manifest obiektu <i>Deployment</i>, w którym należało zdefiniować wykorzystanie obrazu <i>nginx</i> w wersji 1.9 oraz uruchomienie pięciu replik serwera. Dodatkowo plik YAML musiał zawierać odpowiednią etykietę, a także konfigurację strategii aktualizacji <i>RollingUpdate</i>, tak aby w trakcie procesu wdrażania nowej wersji nie było więcej niż dwa niedostępne Pod-y jednocześnie. W manifeście należało również umieścić adnotację opisującą aktualną wersję aplikacji, co umożliwia późniejsze śledzenie historii wdrożeń oraz analizę zmian wprowadzanych w kolejnych etapach aktualizacji.</p>

---

### Utworzenie wstępnego pliku YAML i uruchomienie <i>Deployment</i>
<p align="justify">Na początku wykorzystano poniższe polecenie</p>

```diff
kubectl create deploy zadanie-nginx --image=nginx:1.17 --replicas=5 --dry-run=client -o yaml > zadanie-nginx.yaml
```

<p align="justify">w celu wygenerowania pliku YAML, opisującego <i>Deployment</i> o nazwie zadanie-nginx, korzystający z obrazu <i>nginx:1.17</i> i uruchamiający 5 replik (Pod-ów). W treści zadania wskazano użycie obrazu <i>nginx:1.9</i>, jednak w środowisku Minikube taka wersja okazała się niedostępna do pobrania z rejestru Docker Hub. W związku z tym w zadaniu wykorzystano obraz <i>nginx:1.17</i>. Następnie został utworzony i uruchomiony <i>Deployment</i> na podstawie wygenerowanego pliku YAML, przy pomocy polecenia</p>

```diff
kubectl apply -f zadanie-nginx.yaml
```

```diff
kubectl get all -l app=zadanie-nginx
```

<p align="justify">Drugie polecenie pokazuje wszystkie utworzone zasoby posiadające etykietę app=zadanie-nginx. Widać, że został utworzony <i>Deployment</i> z 5 replikami, odpowiadający mu <i>ReplicaSet</i> oraz pięć Pod-ów ze statusem Running. Oznacza to, że aplikacja nginx została poprawnie uruchomiona. Zostało to pokazane na poniższym zrzucie ekranu.</p>
<p align="center">
  <img src="https://github.com/MarekP21/PFSwChO_Lab6/blob/main/screeny/1.png" style="width: 80%; height: 80%" /></p>
<p align="center">
  <i>Rys. 1. Wygenerowanie pliku YAML i utworzenie Deployment na jego podstawie</i>
</p>

---

### Modyfikacja pliku YAML i sprawdzanie historii aktualizacji
<p align="justify">Kolejnym krokiem było odpowiednie zmodyfikowanie stworzonego wcześniej pliku YAML, a następnie utworzenie i uruchomienie na jego podstawie kolejnej wersji aplikacji. Zgodnie z treścią polecenia, w pliku dodano etykietę <i>typ=proxy</i>, skonfigurowano parametry strategii aktualizacji, aby w trakcie 
realizacji tej aktualizacji nie było więcej niż 2 Pod-y niedostępne w tym samym czasie, a także dodano właściwą adnotację opisującą tę wersję aplikacji.</p>
<p align="center">
  <img src="https://github.com/MarekP21/PFSwChO_Lab6/blob/main/screeny/2.png" style="width: 65%; height: 65%" /></p>
<p align="center">
  <i>Rys. 2. Zawartość zmodyfikowanego pliku YAML</i>
</p>

<p align="justify">Na podstawie tego pliku został zaktualizowany wcześniej utworzony <i>Deployment</i>, a także zweryfikowana została poprawność jego działania, z wykorzystaniem poleceń</p>

```diff
kubectl get all -l app=zadanie-nginx
kubectl get all -l typ=proxy
```

<p align="justify">Drugie polecenie pokazuje nową wersję <i>Deployment</i> z dodaną etykietą, a pierwszy wynik pozwala zobaczyć oba <i>ReplicaSet</i> i mechanizm aktualizacji.</p>
<p align="center">
  <img src="https://github.com/MarekP21/PFSwChO_Lab6/blob/main/screeny/3.png" style="width: 80%; height: 80%" /></p>
<p align="center">
  <i>Rys. 3. Zaktualizowanie obiektu Deployment na podstawie zmodyfikowanego pliku YAML</i>
</p>

<p align="justify">Kolejnym krokiem było sprawdzenie historii aktualizacji. W tym celu wykorzystano polecenia</p>

```diff
kubectl rollout history deploy zadanie-nginx
kubectl rollout history deploy zadanie-nginx --revision=2
```

<p align="justify">Pierwsze polecenie wyświetla listę wszystkich rewizji <i>Deployment</i> wraz z krótkim opisem zmian, jeżeli taki został dodany (w tym przypadku widać dodaną adnotację do drugiej rewizji). Drugie polecenie pozwala zobaczyć szczegóły wybranej rewizji, w tym dodane etykiety i adnotacje. Dzięki temu można śledzić historię wdrożeń i dokładnie zidentyfikować wprowadzone modyfikacje w poszczególnych wersjach aplikacji.</p>
<p align="center">
  <img src="https://github.com/MarekP21/PFSwChO_Lab6/blob/main/screeny/4.png" style="width: 80%; height: 80%" /></p>
<p align="center">
  <i>Rys. 4. Wyświetlenie historii aktualizacji</i>
</p>

<p align="justify">Na zakończenie wykonano szczegółową weryfikację obiektu <i>Deployment</i> za pomocą polecenia</p>

```diff
kubectl describe deploy zadanie-nginx
```

<p align="justify">Polecenie to pozwala sprawdzić wszystkie istotne parametry wdrożenia, w tym etykiety, adnotacje, liczbę replik oraz strategię aktualizacji. Widać, że <i>Deployment</i> posiada dodaną odpowiednią etykietę oraz adnotację opisującą wprowadzone zmiany. Uruchomiony został z pięcioma replikami Pod-ów, wszystkie są dostępne i w stanie Running, a strategia aktualizacji <i>RollingUpdate</i> została poprawnie zastosowana z limitem maksymalnie dwóch niedostępnych Pod-ów w trakcie aktualizacji. Widać również dwa <i>ReplicaSet</i>, przy czym starszy nie posiada już aktywnych Pod-ów, natomiast nowy odpowiada aktualnej wersji <i>Deployment</i> i posiada wszystkie 5 Pod-ów w stanie Running. Wynik ten potwierdza poprawność całego procesu: utworzenie i modyfikację pliku YAML, wdrożenie <i>Deployment</i>, działanie mechanizmu RollingUpdate oraz skuteczne zastosowanie nowych etykiet i adnotacji.</p>
<p align="center">
  <img src="https://github.com/MarekP21/PFSwChO_Lab6/blob/main/screeny/5.png" style="width: 80%; height: 80%" /></p>
<p align="center">
  <i>Rys. 5. Potwierdzenie poprawności uruchomienia utworzonego Deployment z wymaganymi parametrami</i>
</p>
