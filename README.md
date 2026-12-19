# Genetik Algoritma ile Fonksiyon Optimizasyonu

İki değişkenli bir fonksiyonun global minimumunu **genetik algoritma** ile arayan, C# Windows Forms ile geliştirilmiş bir uygulama. Parametreler arayüzden girilir. Bulunan en iyi çözüm ve nesiller boyunca yakınsama grafikle gösterilir.

## Çözülen problem

Test fonksiyonu olarak **Beale fonksiyonu** kullanılır:

```
f(x, y) = (1.5 − x + xy)² + (2.25 − x + xy²)² + (2.625 − x + xy³)²
−4.5 ≤ x, y ≤ 4.5
```

Global minimumu `f(3, 0.5) = 0` noktasındadır. Problem bir minimizasyon problemi olduğundan uygunluk (fitness) değeri ne kadar küçükse çözüm o kadar iyidir.

## Algoritma bileşenleri

| Bileşen | Yöntem |
|---|---|
| Birey | İki gerçek sayı gen (`x`, `y`) |
| Başlangıç | Sınırlar içinde rastgele popülasyon |
| Seçim | Turnuva seçimi (turnuva boyutu 3) |
| Çaprazlama | Aritmetik (karışım) çaprazlama: `çocuk = α·ebeveyn1 + (1−α)·ebeveyn2` |
| Mutasyon | Mutasyon oranına göre genlerde küçük rastgele değişiklik |
| Elitizm | En iyi bireyler doğrudan sonraki nesle aktarılır |

## Arayüz

Arayüzden şu değerler girilir:

- Popülasyon boyutu
- Çaprazlama oranı (0–1)
- Mutasyon oranı (0–1)
- Seçkinlik (oran veya adet)
- Jenerasyon sayısı

**Algoritmayı Başlat** düğmesine basıldığında bulunan en iyi `x`, `y` ve `f(x, y)` değerleri gösterilir. Her neslin en iyi uygunluk değeri de yakınsama grafiğine çizilir.

## Proje yapısı

```
GenetikAlgoritmaCozumu/
├── Classes/
│   ├── GeneticAlgorithm.cs   # Seçim, çaprazlama, mutasyon, elitizm, nesil döngüsü
│   ├── Population.cs         # Popülasyon ve en iyi bireyin bulunması
│   ├── Individual.cs         # Birey (genler + fitness)
│   └── Problem.cs            # Amaç fonksiyonu
└── Form1.cs                  # Arayüz ve yakınsama grafiği
```

## Çalıştırma

- Gereksinimler: Visual Studio ve .NET Framework 4.7.2
- `GenetikAlgoritmaCozumu.sln` dosyasını açıp **F5** ile çalıştırın.
