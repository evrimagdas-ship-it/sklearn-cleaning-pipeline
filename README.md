# scikit-learn Data Cleaning Pipeline

Bu depo, Titanic veri seti (`titanic_raw.csv`) üzerinde uçtan uca veri temizleme ve ön işleme adımlarını uygulayan `scikit-learn` tabanlı pipeline projesini içerir.

## Proje Yapısı

- `data/` — Ham veri seti (`titanic_raw.csv`)
- `docs/` — Pipeline akış şeması (`pipeline_flow.png`)
- `outputs/` — Temizlenmiş veri çıktıları, işlem öncesi/sonrası raporlar ve dağılım grafikleri
- `requirements.txt` — Gerekli Python paketleri
- `veri_temizleme_pipline.ipynb` — Google Colab / Jupyter Notebook çalışma akışı

## Pipeline Adımları

1. Ham verinin yüklenmesi ve temel yapı kontrolü
2. Eksik değer doldurma (imputation) ve aykırı değer yönetimi (ör. IQR kırpma)
3. Kategorik kodlama (encoding) ve sayısal ölçekleme (scaling)
4. Görülmemiş (unseen) veri üzerinde pipeline doğrulaması
5. Temizlenmiş CSV, rapor ve grafiklerin `outputs/` klasörüne aktarımı

## Kurulum ve Çalıştırma

```bash
pip install -r requirements.txt
