<template>
  <div>
    <h2 class="title">Sebaran Jumlah Koperasi Berdasarkan Kecamatan - Kab. Semarang</h2>
    <div id="map" style="height: 500px;"></div>
  </div>
</template>

<script>
import L from "leaflet";
import "leaflet/dist/leaflet.css";

export default {
  name: "PetaKoperasi",
  data() {
    return {
      map: null,
      geojsonLayer: null, // simpan layer geojson
      dataKoperasi: [],
      // Ganti sesuai milik Anda
      sheetId: "1TnnAv2XCh2cojDE9kBgLtNgwxoDPTpA4WaxQ-A_WqQk",
      apiKey: "AIzaSyAGADhCMEDNncVnM6HQn5BN0P-wJci6XpE",
      geojsonUrl: "/geojson/3322_kecamatan.geojson",
      //refreshInterval: 1000000 // 100 detik
      refreshInterval: 120000 //
    };
  },
  async mounted() {
    await this.getData();
    this.initMap();

    // Auto refresh data tiap 30 detik
    setInterval(async () => {
      await this.getData();
      this.updateMap();
    }, this.refreshInterval);
  },
  methods: {
    async getData() {
      const name = "Data";
      const range = "A:H"; // Nama sheet dan range kolom
      const url = `https://sheets.googleapis.com/v4/spreadsheets/${this.sheetId}/values/${name}!${range}?key=${this.apiKey}`;
      const res = await fetch(url);
      const json = await res.json();

      if (!json.values) {
        console.error("Gagal mengambil data dari Google Sheets", json);
        return;
      }

      const rows = json.values;
      const headers = rows[0];
      this.dataKoperasi = rows.slice(1).map((row) => {
        let obj = {};
        headers.forEach((h, i) => {
          obj[h] = row[i] || "0";
        });
        return obj;
      });
    },

    initMap() {
      this.map = L.map("map").setView([-7.197, 110.434], 10);

      L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
        attribution: "© OpenStreetMap contributors",
      }).addTo(this.map);

      // Buat layer awal
      this.drawGeoJSON();
    },

    drawGeoJSON() {
      fetch(this.geojsonUrl)
        .then((res) => res.json())
        .then((geojsonData) => {
          this.geojsonLayer = L.geoJSON(geojsonData, {
            style: (feature) => {
              const kec = feature.properties.nama_kecamatan;
              const data = this.dataKoperasi.find(
                (d) =>
                  d.nama_kecamatan &&
                  d.nama_kecamatan.toLowerCase() === kec.toLowerCase()
              );
              const total = data
                ? parseInt(data.jumlah_koperasi_aktif) +
                  parseInt(data.jumlah_koperasi_tidak_aktif)
                : 0;

              return {
                fillColor: this.getColor(total),
                weight: 1,
                color: "white",
                fillOpacity: 0.7,
              };
            },
            onEachFeature: (feature, layer) => {
              const kec = feature.properties.nama_kecamatan;
              const data = this.dataKoperasi.find(
                (d) =>
                  d.nama_kecamatan &&
                  d.nama_kecamatan.toLowerCase() === kec.toLowerCase()
              );

              let tooltipContent;
              if (data) {
                tooltipContent = `
                  <div class="tooltip-container">
                    <div><b>${kec.toUpperCase()}</b></div>
                    <div>Aktif: ${data.jumlah_koperasi_aktif}</div>
                    <div>Tidak Aktif: ${data.jumlah_koperasi_tidak_aktif}</div>
                  </div>
                `;
              } else {
                tooltipContent = `
                  <div class="tooltip-container">
                    <b>${kec.toUpperCase()}</b><br>Data tidak tersedia
                  </div>
                `;
              }

              layer.bindTooltip(tooltipContent, {
                permanent: false,
                direction: "top",
                opacity: 1,
                className: "custom-tooltip",
              });

              layer.on("mouseover", function () {
                layer.setStyle({
                  weight: 2,
                  color: "#666",
                  fillOpacity: 0.9,
                });
              });

              layer.on("mouseout", function () {
                layer.setStyle({
                  weight: 1,
                  color: "white",
                  fillOpacity: 0.7,
                });
              });
            },
          }).addTo(this.map);
        });
    },

    updateMap() {
      if (this.geojsonLayer) {
        this.map.removeLayer(this.geojsonLayer);
      }
      this.drawGeoJSON();
    },

    getColor(total) {
      return total > 50
        ? "#084594"
        : total > 30
        ? "#2171b5"
        : total > 20
        ? "#4292c6"
        : total > 10
        ? "#6baed6"
        : "#c6dbef";
    },
  },
};
</script>

<style>
.title {
  font-size: 18px;
  margin-bottom: 10px;
}

#map {
  border: 1px solid #ccc;
}

.custom-tooltip {
  background-color: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
}

.tooltip-container {
  background-color: rgba(0, 0, 0, 0.85);
  color: white;
  padding: 8px 12px;
  border-radius: 8px;
  font-size: 12px;
  line-height: 1.4;
}

.tooltip-container b {
  font-size: 14px;
}
</style>
