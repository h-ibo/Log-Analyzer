**Yerel Log Hafiyesi (Log Analyzer)**

Log dosyalarını tarayıp çökmeleri (errors/exceptions) bulan, terminalde kırmızıyla vurgulayan
ve isteğe bağlı olarak hatanın çözümünü bir yapay zeka API'sine soran hafif CLI aracı.

**Amaç**: Büyük projelerde hata tespiti ve hızlı analiz için basit, öğretici ve genişletilebilir bir araç sağlamak.

**Özellikler**
- **Klasör tarama**: Belirtilen klasördeki tüm log dosyalarını işler.
- **Regex temelli tespit**: Hataları ve yığın izlerini yakalamak için özelleştirilebilir düzenli ifadeler (Regex).
- **Stream processing**: Büyük dosyaları RAM'i şişirmeden satır satır okur.
- **Terminal vurgulama**: Bulunan hataları terminalde kırmızı (veya renkli) olarak gösterir.
- **AI destekli açıklama (opsiyonel)**: Hata metnini dış bir yapay zeka API'sine gönderip çözüm önerisini terminale basabilir.

**Neden öğrenmek için iyi?**
- Düzenli ifadelerle metin parçalama ve örüntü tanıma.
- Dosya I/O ve bellek dostu akış (stream) işlemleri.
- Basit CLI tasarımı ve kullanıcı girdisi yönetimi.
- Harici API entegrasyonu ve güvenli anahtar yönetimi.

**Hızlı Başlangıç**

1. Python 3.8+ kurun.
2. (Tercih) Sanal ortam oluşturun:

```
python -m venv .venv
source .venv/bin/activate    # Windows PowerShell: .\.venv\Scripts\Activate.ps1
```

3. Gereksinimleri yükleyin (varsa):

```
pip install -r requirements.txt
```

4. Basit kullanım örneği:

```
python -m app.main scan /path/to/log/folder --highlight --ai
```

Not: Proje dosyaları örneğin `app/main.py`, `app/parser.py`, `app/analyzer.py`, `app/ai_client.py` içinde yer alır.

**Örnek Regex'ler**
- Python traceback başlangıcı: `Traceback \(most recent call last\):`
- Java/Android exception satırı: `^[A-Za-z0-9_.]+Exception:`
- Timestamp + level (örnek): `^\d{4}-\d{2}-\d{2} .*\b(ERROR|EXCEPTION|CRITICAL)\b`

Bu regex'leri `parser` veya `analyzer` ayarlarında özelleştirip genişletebilirsiniz.

**Büyük Dosyalar İçin Yaklaşım (Özet)**
- Dosyaları satır satır okuyun: `with open(path, 'r', encoding='utf-8', errors='ignore') as f: for line in f:`
- Hataları tespit ettiğinizde, ilgili blokları (ör. traceback) küçük bir tamponda tutup işleyin.
- Paralel işleme için dosya başına ayrı süreç/iş parçacığı kullanın; yine de bellek sınırlarına dikkat edin.

Küçük bir örnek (pseudo):

```
def stream_scan(path):
	with open(path, 'r', encoding='utf-8', errors='ignore') as fh:
		buffer = []
		for line in fh:
			if is_error_start(line):
				buffer = [line]
			elif buffer:
				buffer.append(line)
				if is_error_end(line):
					handle_error_block(buffer)
					buffer = []
			else:
				continue
```

**AI Entegrasyonu (Opsiyonel)**
- Çalıştırmadan önce AI anahtarınızı güvenli bir şekilde ayarlayın, örn:

```
export AI_API_KEY="sk-..."    # Windows: setx AI_API_KEY "sk-..."
```

- `app/ai_client.py` şu işleri yapar:
  - Hata metnini paketler (ör. 1–2.5k token sınırına dikkat) ve API'ye gönderir.
  - Gelen yanıtı terminale basar veya loga kaydeder.

Gizlilik notu: Hatalarınızda hassas veri (PII, anahtar, IP, kullanıcı verileri) varsa göndermeyin veya önce anonimleştirin.

**Öğretici İçerik / Öğretecekleri**
- Regex temelleri: gruplama, kaçış, karekter sınıfları, greedy vs lazy.
- Stream processing: neden belleğe almadan okumalıyız, backpressure, buffering.
- API entegrasyonu: istek/yanıt, zaman aşımı, retry politikaeri, güvenlik (env vars).

**Geliştirme & Katkı**
- Yeni tespit kuralları (regex) ekleyin.
- Farklı log formatları için `parsers` ekleyin.
- `app/ai_client.py`'yi farklı API sağlayıcılarıyla uyumlu yapın.

**Lisans**
- MIT — özgürce kullanın, değiştirin ve paylaşın. (Detay ekleyin)

**İleri Adımlar (öneri)**
- Örnek log dosyaları ve testler ekleyin (`tests/`), otomatik testler yazın.
- `requirements.txt` veya `pyproject.toml` oluşturun.
- Basit bir `--dry-run` ve `--filter` bayrakları ekleyin.

***
Bu README başlangıç seviyesidir; isterseniz örnek komutlar, gerçek kod parçacıkları ve proje yapısına uygun daha ayrıntılı kullanım kılavuzu ekleyeyim.

