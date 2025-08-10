# Long/Short Radar (Streamlit)

## Local
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Render (EU/US Region)
1. Yeni bir GitHub repo oluştur, bu klasörü yükle (app.py + requirements.txt).
2. https://render.com → New + → Web Service → repo'nu seç.
3. Region: **EU (Frankfurt)** veya **US (N. Virginia/Oregon)**.
4. Environment: **Python**.
5. Build Command: `pip install -r requirements.txt`
6. Start Command: `streamlit run app.py --server.port $PORT --server.address 0.0.0.0`
7. Deploy.

## Fly.io (Region seçilebilir)
```bash
brew install flyctl   # macOS (Windows için: iwr https://fly.io/install.ps1 -useb | iex)
fly auth signup
fly launch --now      # region olarak ams/fra/lhr/iad/ord vb. seç
# kod değişirse:
fly deploy
```
