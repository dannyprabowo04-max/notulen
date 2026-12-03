<div style="margin-bottom: 10px; display: flex; gap: 8px;">
  <button type="button" id="btnRekam" style="background: #dc2626; color: white; border: none; padding: 8px 12px; border-radius: 6px; cursor: pointer;">
    🎙️ Mulai Rekam Suara
  </button>
  <button type="button" id="btnRangkum" style="background: #059669; color: white; border: none; padding: 8px 12px; border-radius: 6px; cursor: pointer;">
    ✨ Rangkum Otomatis
  </button>
</div>
<small id="statusRekam" style="color: #6b7280; display: block; margin-bottom: 8px;"></small>

<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Notulen Online & Offline</title>
  <link rel="manifest" href="manifest.json">
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/dexie/dist/dexie.js"></script>
</head>
<body class="bg-gray-100 p-4 md:p-8">
  <div class="max-w-2xl mx-auto bg-white p-6 rounded-xl shadow">
    <div class="flex justify-between items-center mb-4">
      <h1 class="text-xl font-bold text-gray-800">Notulen Rapat</h1>
      <span id="status-koneksi" class="text-xs px-2 py-1 rounded bg-green-100 text-green-700 font-medium">Online</span>
    </div>

    <!-- Form Input Notulen -->
    <form id="form-notulen" class="space-y-3 mb-6">
      <input type="text" id="judul" placeholder="Judul Rapat" required class="w-full p-2 border rounded">
      <input type="date" id="tanggal" required class="w-full p-2 border rounded">
      <textarea id="isi" rows="4" placeholder="Hasil pembahasan & tindak lanjut..." required class="w-full p-2 border rounded"></textarea>
      <button type="submit" class="w-full bg-blue-600 text-white py-2 rounded font-semibold hover:bg-blue-700">
        Simpan Notulen
      </button>
    </form>

    <!-- Daftar Notulen -->
    <h2 class="font-semibold text-gray-700 mb-3">Daftar Notulen Tersimpan</h2>
    <div id="daftar-notulen" class="space-y-3"></div>
  </div>

  <script>
    // 1. Inisialisasi Database Lokal (IndexedDB via Dexie)
    const db = new Dexie("NotulenDB");
    db.version(1).stores({
      notulen: "++id, judul, tanggal, isi, synced"
    });

    // 2. Deteksi Status Online / Offline
    function updateStatus() {
      const badge = document.getElementById("status-koneksi");
      if (navigator.onLine) {
        badge.textContent = "Online (Tersinkron)";
        badge.className = "text-xs px-2 py-1 rounded bg-green-100 text-green-700 font-medium";
        sinkronKeCloud();
      } else {
        badge.textContent = "Offline (Disimpan Lokal)";
        badge.className = "text-xs px-2 py-1 rounded bg-amber-100 text-amber-700 font-medium";
      }
    }
    window.addEventListener("online", updateStatus);
    window.addEventListener("offline", updateStatus);

    // 3. Simpan Notulen ke Database Lokal
    document.getElementById("form-notulen").addEventListener("submit", async (e) => {
      e.preventDefault();
      await db.notulen.add({
        judul: document.getElementById("judul").value,
        tanggal: document.getElementById("tanggal").value,
        isi: document.getElementById("isi").value,
        synced: navigator.onLine ? 1 : 0
      });
      e.target.reset();
      tampilkanNotulen();
      if (navigator.onLine) sinkronKeCloud();
    });

    // 4. Tampilkan Data dari Lokal
    async function tampilkanNotulen() {
      const semua = await db.notulen.reverse().toArray();
      const container = document.getElementById("daftar-notulen");
      container.innerHTML = semua.map(item => `
        <div class="p-3 border rounded bg-gray-50">
          <div class="flex justify-between">
            <h3 class="font-bold text-gray-800">${item.judul}</h3>
            <span class="text-xs text-gray-500">${item.tanggal}</span>
          </div>
          <p class="text-sm text-gray-700 mt-1 whitespace-pre-line">${item.isi}</p>
        </div>
      `).join("");
    }

    // 5. Placeholder Fungsi Sinkronisasi ke Server (Supabase/Firebase)
    async function sinkronKeCloud() {
      const belumSync = await db.notulen.where("synced").equals(0).toArray();
      if (belumSync.length > 0) {
        console.log("Mengirim data tertunda ke server:", belumSync);
        // Tambahkan kode API fetch/Supabase/Firebase di sini
        for (let item of belumSync) {
          await db.notulen.update(item.id, { synced: 1 });
        }
      }
    }

<div style="margin-bottom: 10px; display: flex; gap: 8px;">
  <button type="button" id="btnRekam" style="background: #dc2626; color: white; border: none; padding: 8px 12px; border-radius: 6px; cursor: pointer;">
    🎙️ Mulai Rekam Suara
  </button>
  <button type="button" id="btnRangkum" style="background: #059669; color: white; border: none; padding: 8px 12px; border-radius: 6px; cursor: pointer;">
    ✨ Rangkum Otomatis
  </button>
</div>
<small id="statusRekam" style="color: #6b7280; display: block; margin-bottom: 8px;"></small>
    updateStatus();
    tampilkanNotulen();
  </script>
</body>
</html>
