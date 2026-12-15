<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Januar Aditya Pratama - Profil Resmi</title>
    <meta name="description" content="Profil resmi Januar Aditya Pratama, pelajar Manajemen Perkantoran & Layanan Bisnis SMK Semesta Bumiayu, General Manager Bank Semesta, Koordinator Sekbid Pasok OSIS, dan Player Tuba PSMB GEN 12.">
    <meta name="author" content="Januar Aditya Pratama">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #f1f5f9;
            color: #1e293b;
            line-height: 1.65;
            padding: 24px 16px;
        }
        .container {
            max-width: 960px;
            margin: 0 auto;
        }
        .card {
            background: #ffffff;
            border-radius: 18px;
            box-shadow: 0 10px 28px rgba(15, 23, 42, 0.08);
            overflow: hidden;
        }
        .header {
            background: linear-gradient(135deg, #070d1f, #1d4ed8);
            color: #ffffff;
            padding: 40px 28px;
            text-align: center;
        }
        .avatar {
            width: 112px;
            height: 112px;
            border-radius: 50%;
            border: 4px solid #facc15;
            object-fit: cover;
            margin-bottom: 16px;
            background-color: #e2e8f0;
        }
        .header h1 {
            font-size: 28px;
            font-weight: 700;
            margin-bottom: 6px;
        }
        .header .subtitle {
            font-size: 15px;
            color: #dbeafe;
            margin-bottom: 14px;
        }
        .badges {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 8px;
        }
        .badge {
            background: rgba(255, 255, 255, 0.14);
            border: 1px solid rgba(250, 204, 21, 0.45);
            color: #ffffff;
            padding: 5px 12px;
            border-radius: 999px;
            font-size: 12.5px;
            font-weight: 500;
        }
        .content {
            padding: 32px 28px;
        }
        .section {
            margin-bottom: 32px;
        }
        .section:last-child {
            margin-bottom: 0;
        }
        .section-title {
            font-size: 20px;
            color: #0f172a;
            margin-bottom: 16px;
            padding-bottom: 8px;
            border-bottom: 2px solid #e2e8f0;
        }
        .about-text {
            font-size: 15px;
            color: #334155;
        }

        /* Bagian Organisasi & Ekstrakurikuler */
        .org-list {
            display: grid;
            gap: 16px;
        }
        .org-card {
            background-color: #f8fafc;
            border: 1px solid #e2e8f0;
            border-left: 4px solid #1d4ed8;
            border-radius: 12px;
            padding: 20px;
        }
        .org-role {
            font-size: 12px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: #1d4ed8;
            margin-bottom: 4px;
        }
        .org-name {
            font-size: 17px;
            font-weight: 700;
            color: #0f172a;
            margin-bottom: 8px;
        }
        .org-desc {
            font-size: 14.5px;
            color: #475569;
        }

        /* Bagian Rekam Jejak Pendidikan (Gaya Kartu Gelap Beraksen Emas) */
        .edu-section {
            background-color: #070d1f;
            color: #f8fafc;
            padding: 32px 24px;
            border-radius: 16px;
        }
        .edu-heading {
            font-size: 22px;
            font-weight: 700;
            margin-bottom: 20px;
            color: #ffffff;
        }
        .edu-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 18px;
        }
        .edu-card {
            background-color: #0e1a36;
            border: 1px solid rgba(148, 163, 184, 0.18);
            border-radius: 12px;
            padding: 22px 20px;
            transition: transform 0.2s ease, border-color 0.2s ease;
        }
        .edu-card:hover {
            transform: translateY(-3px);
            border-color: rgba(250, 204, 21, 0.5);
        }
        .edu-card--active {
            border: 1.5px solid #facc15;
        }
        .edu-label {
            font-size: 11.5px;
            font-weight: 700;
            letter-spacing: 0.08em;
            color: #facc15;
            text-transform: uppercase;
            margin-bottom: 8px;
        }
        .edu-school {
            font-size: 17.5px;
            font-weight: 700;
            line-height: 1.35;
            color: #ffffff;
            margin-bottom: 10px;
        }
        .edu-desc {
            font-size: 14px;
            line-height: 1.65;
            color: #cbd5e1;
        }

        /* Keahlian & Tautan */
        .skills {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }
        .skill-tag {
            background-color: #eff6ff;
            color: #1d4ed8;
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 13.5px;
            font-weight: 600;
        }
        .social-links {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }
        .social-btn {
            text-decoration: none;
            background-color: #0f172a;
            color: #ffffff;
            padding: 9px 16px;
            border-radius: 8px;
            font-size: 14px;
            font-weight: 500;
            transition: background-color 0.2s ease;
        }
        .social-btn:hover {
            background-color: #1d4ed8;
        }
        .footer {
            text-align: center;
            padding: 16px;
            background-color: #f8fafc;
            font-size: 13px;
            color: #64748b;
            border-top: 1px solid #e2e8f0;
        }

        @media (max-width: 820px) {
            .edu-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <div class="card">
            <div class="header">
                <img src="https://via.placeholder.com/150" alt="Foto Profil Januar Aditya Pratama" class="avatar">
                <h1>Januar Aditya Pratama</h1>
                <p class="subtitle">Manajemen Perkantoran &amp; Layanan Bisnis • SMK Semesta Bumiayu</p>
                <div class="badges">
                    <span class="badge">General Manager Bank Semesta (2026–2027)</span>
                    <span class="badge">Koordinator Sekbid Pasok OSIS (2026–2027)</span>
                    <span class="badge">Player Tuba PSMB GEN 12</span>
                </div>
            </div>

            <div class="content">
                <div class="section">
                    <h2 class="section-title">Tentang Saya</h2>
                    <p class="about-text">
                        Saya adalah <strong>Januar Aditya Pratama</strong>, pelajar program keahlian
                        <strong>Manajemen Perkantoran &amp; Layanan Bisnis</strong> di SMK Semesta Bumiayu
                        (masuk tahun 2025). Aktif memimpin unit menabung siswa di sekolah, mengelola kegiatan
                        keorganisasian OSIS, serta berkarya bersama tim marching band.
                    </p>
                </div>

                <div class="section">
                    <h2 class="section-title">Pengalaman Organisasi &amp; Ekstrakurikuler</h2>
                    <div class="org-list">
                        <div class="org-card">
                            <div class="org-role">Asst. General Manager (2025–2026) • General Manager (2026–2027)</div>
                            <div class="org-name">Bank Semesta — Unit Menabung SMK Semesta Bumiayu</div>
                            <p class="org-desc">
                                Mengemban amanah di Bank Semesta, unit menabung siswa di SMK Semesta Bumiayu, sebagai
                                Assistant General Manager (periode 2025–2026) dan melanjutkan peran sebagai General
                                Manager (periode 2026–2027). Berperan dalam memimpin operasional harian layanan menabung
                                siswa, membimbing kerja tim, serta menjaga ketertiban pencatatan dan kepercayaan warga sekolah.
                            </p>
                        </div>

                        <div class="org-card">
                            <div class="org-role">Anggota Sekbid Pasok (2025–2026) • Koordinator Sekbid Pasok (2026–2027)</div>
                            <div class="org-name">OSIS SMK Semesta Bumiayu</div>
                            <p class="org-desc">
                                Aktif sebagai pengurus OSIS SMK Semesta Bumiayu pada bidang Sekbid Pasok, diawali sebagai
                                Anggota Sekbid Pasok (periode 2025–2026) dan dipercaya menjadi Koordinator Sekbid Pasok
                                (periode 2026–2027). Berperan dalam mengoordinasikan kebutuhan pasokan, mendukung kelancaran
                                program kerja OSIS dan kegiatan sekolah, serta menjaga kekompakan tim.
                            </p>
                        </div>

                        <div class="org-card">
                            <div class="org-role">Player Tuba • Marching Band</div>
                            <div class="org-name">PSMB GEN 12</div>
                            <p class="org-desc">
                                Berperan sebagai Player Tuba di PSMB GEN 12 (marching band). Turut berpartisipasi dalam
                                ajang Piala Raja HB Cup di Yogyakarta serta berhasil meraih Juara 3 Concert Art, yang
                                melatih kekompakan, ketahanan fisik, kepekaan musikal, dan mental tampil di panggung besar.
                            </p>
                        </div>
                    </div>
                </div>

                <div class="section">
                    <div class="edu-section">
                        <h2 class="edu-heading">Rekam Jejak Pendidikan</h2>
                        <div class="edu-grid">
                            <div class="edu-card">
                                <div class="edu-label">PENDIDIKAN DASAR</div>
                                <h3 class="edu-school">SD 07 Dukuhturi (2016–2022)</h3>
                                <p class="edu-desc">
                                    Membangun fondasi akademik dasar, kedisiplinan, serta pembiasaan nilai-nilai kebersamaan dan tanggung jawab sejak dini.
                                </p>
                            </div>

                            <div class="edu-card">
                                <div class="edu-label">PENDIDIKAN MENENGAH</div>
                                <h3 class="edu-school">SMP Islam Ta'alumulhuda Bumiayu (2022–2025)</h3>
                                <p class="edu-desc">
                                    Menempa karakter religius, aktif dalam kegiatan siswa di lingkungan sekolah, serta memperluas wawasan sosial dan kerja sama.
                                </p>
                            </div>

                            <div class="edu-card edu-card--active">
                                <div class="edu-label">PENDIDIKAN KEJURUAN</div>
                                <h3 class="edu-school">SMK Semesta Bumiayu (2025–Sekarang)</h3>
                                <p class="edu-desc">
                                    Mendalami Manajemen Perkantoran &amp; Layanan Bisnis, tata kelola organisasi dan administrasi, serta kepemimpinan melalui Bank Semesta dan OSIS.
                                </p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="section">
                    <h2 class="section-title">Bidang Fokus</h2>
                    <div class="skills">
                        <span class="skill-tag">Manajemen Perkantoran &amp; Layanan Bisnis</span>
                        <span class="skill-tag">Pengelolaan Unit Menabung Siswa</span>
                        <span class="skill-tag">Koordinasi &amp; Kepemimpinan OSIS</span>
                        <span class="skill-tag">Marching Band (Tuba)</span>
                    </div>
                </div>

                <div class="section">
                    <h2 class="section-title">Tautan &amp; Media Sosial</h2>
                    <div class="social-links">
                        <a href="#" target="_blank" rel="noopener noreferrer" class="social-btn">Instagram</a>
                        <a href="#" target="_blank" rel="noopener noreferrer" class="social-btn">LinkedIn</a>
                        <a href="#" target="_blank" rel="noopener noreferrer" class="social-btn">Email</a>
                    </div>
                </div>
            </div>

            <div class="footer">
                &copy; 2026 Januar Aditya Pratama • Profil Digital
            </div>
        </div>
    </div>

</body>
</html>
