# Website Portofolio Pribadi - Tema Mobile Legends

Simpan file berikut dengan nama `index.html`, lalu upload ke repository GitHub dan aktifkan GitHub Pages.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Rendi Pratama Putra | Portfolio MLBB</title>

  <!-- Bootstrap -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

  <!-- Icons -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Orbitron', sans-serif;
    }

    body {
      background: #050816;
      color: white;
      overflow-x: hidden;
      transition: 0.4s;
    }

    body.light-mode {
      background: #f4f4f4;
      color: #111;
    }

    .navbar {
      background: rgba(0,0,0,0.7);
      backdrop-filter: blur(10px);
    }

    .navbar-brand,
    .nav-link {
      color: #00eaff !important;
      font-weight: bold;
    }

    .hero {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      position: relative;
      background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.8)),
      url('https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=2070&auto=format&fit=crop') center/cover no-repeat;
    }

    .hero::before {
      content: '';
      position: absolute;
      width: 100%;
      height: 100%;
      background: radial-gradient(circle, rgba(0,234,255,0.2), transparent);
      animation: pulse 4s infinite;
    }

    @keyframes pulse {
      0% { opacity: 0.3; }
      50% { opacity: 1; }
      100% { opacity: 0.3; }
    }

    .hero-content {
      position: relative;
      z-index: 2;
    }

    .profile-img {
      width: 180px;
      height: 180px;
      object-fit: cover;
      border-radius: 50%;
      border: 4px solid #00eaff;
      box-shadow: 0 0 25px #00eaff;
      animation: float 3s ease-in-out infinite;
    }

    @keyframes float {
      0% { transform: translateY(0px); }
      50% { transform: translateY(-15px); }
      100% { transform: translateY(0px); }
    }

    .hero h1 {
      margin-top: 20px;
      font-size: 3rem;
      color: #00eaff;
      text-shadow: 0 0 15px #00eaff;
    }

    .quote {
      margin-top: 15px;
      font-size: 1rem;
      color: #fff;
      max-width: 700px;
      margin-inline: auto;
    }

    section {
      padding: 90px 20px;
    }

    .section-title {
      text-align: center;
      margin-bottom: 50px;
      font-size: 2.2rem;
      color: #00eaff;
      text-shadow: 0 0 10px #00eaff;
    }

    .card-custom {
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(0,234,255,0.4);
      border-radius: 20px;
      padding: 30px;
      box-shadow: 0 0 20px rgba(0,234,255,0.2);
      transition: 0.4s;
      height: 100%;
    }

    .card-custom:hover {
      transform: translateY(-10px);
      box-shadow: 0 0 30px #00eaff;
    }

    .skill-box {
      text-align: center;
      padding: 30px;
    }

    .skill-box i {
      font-size: 4rem;
      color: #00eaff;
      margin-bottom: 15px;
      text-shadow: 0 0 15px #00eaff;
    }

    .portfolio-img {
      border-radius: 15px;
      overflow: hidden;
      box-shadow: 0 0 15px rgba(0,234,255,0.3);
    }

    .portfolio-img img {
      width: 100%;
      transition: 0.5s;
    }

    .portfolio-img:hover img {
      transform: scale(1.1);
    }

    .contact a {
      text-decoration: none;
      color: white;
      display: inline-block;
      margin: 10px;
      font-size: 1.2rem;
      transition: 0.3s;
    }

    .contact a:hover {
      color: #00eaff;
      text-shadow: 0 0 10px #00eaff;
    }

    .toggle-btn {
      border: none;
      background: #00eaff;
      color: black;
      padding: 10px 20px;
      border-radius: 30px;
      font-weight: bold;
      box-shadow: 0 0 15px #00eaff;
    }

    footer {
      text-align: center;
      padding: 20px;
      background: rgba(0,0,0,0.7);
      color: #00eaff;
    }

    @media (max-width: 768px) {
      .hero h1 {
        font-size: 2rem;
      }

      .quote {
        font-size: 0.9rem;
      }
    }
  </style>
</head>
<body>

  <!-- Navbar -->
  <nav class="navbar navbar-expand-lg fixed-top">
    <div class="container">
      <a class="navbar-brand" href="#">RENZZ MLBB</a>

      <button class="navbar-toggler bg-info" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
          <li class="nav-item"><a class="nav-link" href="#biodata">Biodata</a></li>
          <li class="nav-item"><a class="nav-link" href="#skill">Skill</a></li>
          <li class="nav-item"><a class="nav-link" href="#portfolio">Portofolio</a></li>
          <li class="nav-item"><a class="nav-link" href="#contact">Kontak</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- Hero -->
  <section class="hero" id="home">
    <div class="hero-content container">
      <img src="c:\Users\TEFA 10\Downloads\rendi.jpg.jpeg" class="profile-img" alt="Profile">

      <h1>Rendi Pratama Putra</h1>

      <p class="quote">
        “Jangan menyerah karena semuanya akan semakin sulit jika kamu menyerah.”
      </p>

      <button class="toggle-btn mt-4" onclick="toggleMode()">
        <i class="bi bi-moon-stars-fill"></i> Dark / Light
      </button>
    </div>
  </section>

  <!-- Biodata -->
  <section id="biodata">
    <div class="container">
      <h2 class="section-title">BIODATA PLAYER</h2>

      <div class="row justify-content-center">
        <div class="col-md-8">
          <div class="card-custom">
            <p><strong>Nama:</strong> Rendi Pratama P</p>
            <p><strong>Kelas:</strong> XA</p>
            <p><strong>Jurusan:</strong> TKJ</p>
            <p><strong>Hobi:</strong> Bermain Game</p>
            <p><strong>Cita-cita:</strong> Menjadi Pro Player</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Skill -->
  <section id="skill">
    <div class="container">
      <h2 class="section-title">MY SKILL</h2>

      <div class="row justify-content-center">
        <div class="col-md-4">
          <div class="card-custom skill-box">
            <i class="bi bi-controller"></i>
            <h3>Gaming</h3>
            <p>Berpengalaman bermain game kompetitif Mobile Legends.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Portfolio -->
  <section id="portfolio">
    <div class="container">
      <h2 class="section-title">PORTOFOLIO</h2>

      <div class="row g-4">

        <div class="col-md-3 col-sm-6">
          <div class="card-custom">
            <div class="portfolio-img mb-3">
              <img src="c:\Users\TEFA 10\Downloads\WhatsApp Image 2026-05-20 at 11.18.45.jpeg" alt="Tugas">
            </div>
            <h5>Hasil game</h5>
          </div>
        </div>

        <div class="col-md-3 col-sm-6">
          <div class="card-custom">
            <div class="portfolio-img mb-3">
              <img src="mlbb2.jpg.jpeg" alt="Desain">
            </div>
            <h5>Desain</h5>
          </div>
        </div>

        <div class="col-md-3 col-sm-6">
          <div class="card-custom">
            <div class="portfolio-img mb-3">
              <img src="c:\Users\TEFA 10\Downloads\mlbb.jpg.jpeg" alt="Kegiatan">
            </div>
            <h5>Foto gameplay</h5>
          </div>
        </div>

        <div class="col-md-3 col-sm-6">
          <div class="card-custom">
            <div class="portfolio-img mb-3">
              <img src="c:\Users\TEFA 10\Downloads\WhatsApp Image 2026-05-19 at 09.58.34.jpeg" alt="Project">
            </div>
            <h5>hasil gameplay</h5>
          </div>
        </div>

      </div>

      <div class="row justify-content-center mt-4">
        <div class="col-md-4">
          <div class="card-custom text-center">
            <div class="portfolio-img mb-3">
              <img src="c:\Users\TEFA 10\Downloads\WhatsApp Image 2026-05-20 at 11.18.46.jpeg" alt="Sertifikat">
            </div>
            <h5>akun</h5>
          </div>
        </div>
      </div>

    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="contact">
    <div class="container text-center">
      <h2 class="section-title">KONTAK</h2>

      <a href="mailto:rendipratamaputra107@gmail.com">
        <i class="bi bi-envelope-fill"></i> rendipratamaputra107@gmail.com
      </a>

      <a href="https://instagram.com" target="_blank">
        <i class="bi bi-instagram"></i> @renrhythm11
      </a>

      <a href="https://wa.me/627731344014" target="_blank">
        <i class="bi bi-whatsapp"></i> WhatsApp
      </a>
    </div>
  </section>

  <footer>
    <p>© 2026 Rendi Pratama Putra | Mobile Legends Portfolio</p>
  </footer>

  <!-- Bootstrap JS -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

  <script>
    function toggleMode() {
      document.body.classList.toggle('light-mode');
    }
  </script>

</body>
</html>
