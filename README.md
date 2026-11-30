# Porównanie sieci CNN (LeNet-5) i MLP na zbiorze MNIST

Projekt w PyTorchu porównujący klasyczną sieć w pełni połączoną (MLP) z konwolucyjną siecią neuronową (LeNet-5) w zadaniu klasyfikacji odręcznie pisanych cyfr ze zbioru MNIST. Oprócz samej skuteczności sprawdziłem też liczbę parametrów, czas treningu oraz to, jak oba modele radzą sobie z przesunięciami, obrotami i skalowaniem obrazków.

## Co zostało zrobione

- Zaimplementowałem w PyTorchu architekturę LeNet-5 (dwie warstwy konwolucyjne z MaxPoolingiem i trzy warstwy liniowe) oraz głęboką sieć MLP (5 warstw ukrytych: 2500 -> 2000 -> 1500 -> 1000 -> 500 neuronów).
- Dane MNIST (60 tys. treningowych, 10 tys. testowych) znormalizowałem na podstawie wyliczonej średniej (0.1307) i odchylenia standardowego (0.3081).
- Do doboru hiperparametrów (optymalizator, learning rate, batch size) użyłem biblioteki Optuna z podziałem zbioru treningowego w proporcji 80/20 i wczesnym zatrzymywaniem.
- Oba modele wytrenowałem na pełnym zbiorze treningowym przez 10 epok, porównałem krzywe uczenia oraz macierze pomyłek.
- Przetestowałem odporność wytrenowanych sieci na transformacje geometryczne zbioru testowego: przesunięcia (2, 4, 6 px), obroty (15°, 30°, 45°) i skalowanie (0.8x, 1.2x), a także wyświetliłem przykłady błędnych predykcji przy obrocie o 30°.

## Wyniki

| Metryka | LeNet-5 (CNN) | MLP |
| --- | --- | --- |
| Liczba parametrów | 61 706 | 11 972 510 |
| Najlepsze hiperparametry (Optuna) | SGD, lr ~ 0.045, batch 256 | Adam, lr ~ 0.008, batch 128 |
| Czas treningu (10 epok) | ~310 s (~5 min) | ~1947 s (~32.5 min) |
| Dokładność bazowa (test) | 98.62% | 95.70% |

Porównanie dokładności po transformacjach geometrycznych:

- Przesunięcie o 2 px: LeNet-5 77.4% vs MLP 50.9% (przy przesunięciach o 4 i 6 px oba modele bez augmentacji danych tracą skuteczność i spadają poniżej 10%).
- Obrót o 15° / 30° / 45°: LeNet-5 osiąga kolejno 94.9%, 74.4% i 43.0%, podczas gdy MLP spada do 88.6%, 60.0% i 29.3%.
- Skalowanie 0.8x / 1.2x: LeNet-5 utrzymuje 94.7% i 96.8%, a MLP 78.1% i 84.9%.

## Wnioski

- LeNet-5 ma ponad 194 razy mniej parametrów niż zastosowany MLP, trenuje się ponad 6 razy szybciej i jednocześnie osiąga wyższą dokładność na zbiorze testowym (98.62% wobec 95.70%).
- Sieć konwolucyjna znacznie lepiej znosi obroty, skalowanie oraz niewielkie przesunięcia obrazu. Przy większych przesunięciach (4–6 px) same warstwy poolingowe nie wystarczają i oba modele wymagałyby augmentacji danych w trakcie treningu.

## Pliki w repozytorium

- `cnn_vs_mlp.ipynb` - notebook (Google Colab / Jupyter) z całym kodem, wykresami i wynikami
- `raport_cnn_vs_mlp.pdf` - krótkie sprawozdanie z opisem architektur i analizą wyników

## Technologie i uruchomienie

Projekt powstał w Pythonie (Google Colab) z użyciem bibliotek: `torch`, `torchvision`, `optuna`, `scikit-learn`, `numpy`, `pandas`, `matplotlib`, `tqdm`.

Notebook można otworzyć bezpośrednio w Google Colab albo lokalnie w Jupyterze po zainstalowaniu powyższych pakietów - zbiór MNIST pobiera się automatycznie przy pierwszym uruchomieniu.
