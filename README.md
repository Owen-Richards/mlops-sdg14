# Marine Data Ingestion

Python clients that collect ocean and species data from public scientific sources, as a first step toward predicting where marine species occur. The project relates to [UN Sustainable Development Goal 14: Life Below Water](https://sdgs.un.org/goals/goal14).

## Status

Only the ingestion layer is built. Feature engineering, model training, and serving were planned but not started, so there is no trained model here.

## Data sources

| Source | Data |
|--------|------|
| [OBIS](https://obis.org) | Species occurrence records |
| [GBIF](https://www.gbif.org) | Species occurrence records |
| [NOAA NDBC](https://www.ndbc.noaa.gov) | Buoy measurements |
| ERDDAP | Dataset search |

`src/data/ingestion_simple.py` covers these four sources. `src/data/ingestion.py` is a larger, more experimental version that adds Argo floats, satellite products, EMODnet, and others. Not all of those have been checked against the live services.

## Usage

```bash
git clone https://github.com/Owen-Richards/mlops-sdg14.git
cd mlops-sdg14
pip install requests pandas xarray netCDF4
```

```python
from src.data.ingestion_simple import NOAABuoyIngester

# Recent observations from buoy 46042 in Monterey Bay
df = NOAABuoyIngester().get_buoy_data("46042")
print(df.head())
```

`notebooks/01_data_ingestion.ipynb` walks through the sources.

## Tests

```bash
pip install pytest pytest-cov requests-mock
pytest tests
```

## License

[MIT](LICENSE)
