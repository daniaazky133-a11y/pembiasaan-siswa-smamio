<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pembiasaan SMAMIO 10 GKB</title>
    <style>
        body { font-family: 'Arial', sans-serif; text-align: center; background-color: #f4f4f4; padding: 20px; }
        .container { background: white; max-width: 400px; margin: auto; padding: 20px; border-radius: 15px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); }
        h2 { color: #007bff; }
        .waktu { font-size: 1.5em; font-weight: bold; margin: 10px 0; }
        .status { padding: 15px; border-radius: 10px; margin-top: 20px; font-weight: bold; }
        .aktif { background-color: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
        .tunggu { background-color: #fff3cd; color: #856404; border: 1px solid #ffeeba; }
    </style>
</head>
<body>

<div class="container">
    <img src="https://via.placeholder.com/100" alt="Logo SMAMIO" style="border-radius: 50%;">
    <h2>SMAMIO 10 GKB</h2>
    <p>Jadwal Pembiasaan Ibadah</p>
    <div id="jam" class="waktu">00:00:00</div>
    <div id="info-pembiasaan" class="status">Memeriksa jadwal...</div>
</div>

<script>
    function updateWaktu() {
        const sekarang = new Date();
        const jam = sekarang.getHours();
        const menit = sekarang.getMinutes();
        const waktuString = sekarang.toLocaleTimeString('id-ID');
        document.getElementById('jam').innerText = waktuString;

        const totalMenit = (jam * 60) + menit;
        let pesan = "Mari perbanyak dzikir & belajar";
        let statusKelas = "tunggu";

        // Definisi Jadwal (dalam menit dari jam 00:00)
        const jadwal = [
            {nama: "Shalat Tahajud", mulai: 180, selesai: 270}, // 03:00 - 04:30
            {nama: "Shalat Dhuha", mulai: 450, selesai: 570},  // 07:30 - 09:30
            {nama: "Shalat Dhuhur", mulai: 705, selesai: 780}, // 11:45 - 13:00
            {nama: "Shalat Ashar", mulai: 900, selesai: 960}   // 15:00 - 16:00
        ];

        jadwal.forEach(item => {
            if (totalMenit >= item.mulai && totalMenit <= item.selesai) {
                pesan = "🔔 Waktunya " + item.nama;
                statusKelas = "aktif";
            }
        });

        const infoDiv = document.getElementById('info-pembiasaan');
        infoDiv.innerText = pesan;
        infoDiv.className = "status " + statusKelas;
    }

    setInterval(updateWaktu, 1000);
    updateWaktu();
</script>

</body>
</html>
