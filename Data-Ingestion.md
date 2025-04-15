# 📥 Data Ingestion: Expedia Hotel Recommendations

This project uses the [Expedia Hotel Recommendations dataset](https://www.kaggle.com/competitions/expedia-hotel-recommendations) from Kaggle.

## 🔗 Dataset Source
- Source: Kaggle Competition (2016)
- Size: ~300MB compressed
- Files used: `train.csv`, `destinations.csv`

## 🔧 How to Download
1. Install the Kaggle CLI: `pip install kaggle`
2. Set up your credentials:
   - Go to https://www.kaggle.com/settings
   - Create an API token and place `kaggle.json` in `~/.kaggle/`
3. Run:
   ```bash
   make download-expedia-data
   ```

This downloads the competition data to the `/data/raw/expedia` folder.

> If you encounter `403 Client Error: Forbidden for url: https://www.kaggle.com/api/v1/competitions/data/download-all/expedia-hotel-recommendations`, accept the competition's terms and conditions first.