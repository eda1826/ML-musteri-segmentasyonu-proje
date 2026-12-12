# E-Ticaret Teslimat Gecikmesi Tahmini (ML Dönem Projesi)

**Grup Üyeleri:** 

| Üye | No | Sorumlu olduğu bölümler |

| [300125001 - Hilal YILDIZ] | | Veri seti seçimi, problem tanımı, EDA, sızıntı kontrolü, veri bölme |
| [300125018 - Tuğsem SERT] | | Ön işleme, baseline modeller, hiperparametre denemeleri, cross-validation |
| [300125031 - Duygu Edanur ÖZTÜRK] | | Test değerlendirmesi, McNemar testi, hata analizi, rapor, README |

**Veri:** https://www.kaggle.com/datasets/prachi13/customer-analytics (dosya: `data/Train.csv`)

## Çalıştırma (Python 3.12)
1. `pip install -r requirements.txt`
2. `jupyter notebook ML_Proje.ipynb`
3. **Kernel > Restart & Run All**

Notebook `figures/` klasörünü kendisi oluşturur. `random_state=42` kullanılmıştır.

## Kütüphaneler
numpy, pandas, matplotlib, seaborn, scikit-learn, scipy, statsmodels (sürümler requirements.txt içinde).

## İçerik
- `ML_Proje.ipynb`: kod, grafikler, tablolar, yorumlar
- `ML_Proje.py`: aynı kodun düz Python dosyası (`python ML_Proje.py`)
- `Rapor.pdf`: 5 sayfalık rapor
