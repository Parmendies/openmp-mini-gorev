# OpenMP Mini Görev

"C ve OpenMP ile Paralel Programlamaya Giriş" deneyi, Adım 8: bir dizinin ortalamasını ve en büyük elemanını hesaplayan seri döngünün paralelleştirilmesi.

## Çözüm

```c
#pragma omp parallel for reduction(+:toplam) reduction(max:enb)
for (long i = 0; i < N; i++) {
    toplam += a[i];
    if (a[i] > enb) enb = a[i];
}
```

- `toplam` için `+`: her thread kendi ara toplamını tutar, sonda toplanır.
- `enb` için `max`: her thread kendi en büyüğünü bulur, sonda en büyüğü alınır.

## Derleme ve çalıştırma

```bash
gcc -O2 -fopenmp 10_mini_gorev.c -o mini_gorev
for p in 1 2 4 8; do OMP_NUM_THREADS=$p ./mini_gorev; done
```

## Sonuçlar

Apple M2 (4P + 4E, 8 mantıksal işlemci), macOS, GCC 16.2.0. Her thread sayısı için 3 çalıştırmanın en iyisi. Ölçüm pilde ve Düşük Güç Modu açıkken alındı.

| Thread | Süre (s) | Hızlanma | Ortalama | En büyük |
|---|---|---|---|---|
| 1 | 0,1128 | 1,00 | 49,950000 | 99,9 |
| 2 | 0,0556 | 2,03 | 49,950000 | 99,9 |
| 4 | 0,0276 | 4,09 | 49,950000 | 99,9 |
| 8 | 0,0140 | 8,06 | 49,950000 | 99,9 |

Sonuç her thread sayısında seri sürümle aynıdır.
