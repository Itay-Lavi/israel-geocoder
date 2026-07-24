# 🗺️ Israel Geocoder API Service

Self-contained OpenStreetMap (OSM) Geocoding API service for Israel, pre-indexed with high-performance search support for Hebrew and English queries.

## 📋 Overview

This service runs a **Photon geocoding engine** pre-loaded with a complete Israel & Palestine OSM dataset. It provides fast, offline geocoding (forward geocoding — searching for places by name/address) for Israeli locations without relying on external APIs such as Google Maps.

### Key Features

- **🌍 Pre-indexed OSM data** — Israel & Palestine map data bundled directly in the Docker image; no initial download or setup required.
- **🔤 Bilingual search** — Optimized for both **Hebrew** and **English** queries with full Unicode support.
- **⚡ High performance** — Powered by Elasticsearch under the hood via Photon, with data already indexed and ready to serve.
- **🎯 Autocomplete / typeahead** — Built-in vector-style autocomplete for instant search-as-you-type suggestions, perfect for address forms and UX-focused applications.
- **🔒 Secure by default** — The Photon engine runs on an isolated internal Docker network, exposed only through an NGINX firewall container.
- **🐳 Ready-to-run Docker image** — Published on Docker Hub for instant use with a single command.

---

## 🚀 How to Run the Service


###  Run directly from Docker Hub
Runs the container directly from Docker Hub without needing any local dataset or repository files:

```bash
docker run -d -p 2322:2322 --name geocoder itailavi/israel-geocoder:latest
```
---

## 🔍 API Usage & Examples

Once running, the API service is accessible at `http://localhost:2322/api`.

### **HTTP REST API (`curl` or Browser)**
Query endpoint params:
- `q`: Search query string (e.g. `שדרות רוטשילד 10 תל אביב`)
- `lang`: Language code (`he` or `en`, default: `he`)
- `limit`: Number of candidate features to return (default: `5`)
- `lat` / `lon`: Optional center coordinates to bias results towards (default: Tel Aviv `32.0853, 34.7818`)

```bash
curl "http://localhost:2322/api?q=תל+אביב&lang=he&limit=5"
```

---


## ⏹️ Stopping the Service

```bash
docker stop geocoder
```

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

The underlying OpenStreetMap data is licensed under the [ODbL](https://opendatacommons.org/licenses/odbl/) (Open Database License).

