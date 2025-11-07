# myPortfolio

<!DOCTYPE html>
<html lang="uz">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Portfolio</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.13.1/font/bootstrap-icons.min.css">
  <style>
        body {
            background-color: #f8f9fa;
        }

        .hero {
            background: linear-gradient(90deg, #0d6efd, #3b82f6);
            color: white;
            text-align: center;
            padding: 100px 20px;
        }

        .hero h1 {
            font-weight: 700;
            color: #ff5e5e;
        }

        .section-title {
            text-align: center;
            margin-top: 60px;
            margin-bottom: 40px;
        }

        .section-title h2::after {
            content: "";
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 3px;
            background-color: #0d6efd;
        }

        .card {
            border: none;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
            cursor: pointer;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.15);
        }

        .card img {
            border-top-left-radius: 10px;
            border-top-right-radius: 10px;
            height: 180px;
            object-fit: cover;
        }

        .modal-content {
            border-radius: 10px;
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
        }

        .tech-list i {
            color: #198754;
        }

        .feature-list i {
            color: #f4c542;
        }
    </style>
</head>

<body>

   
         
            <!DOCTYPE html>
            <html lang="uz">
            <head>
              <meta charset="UTF-8">
              <meta name="viewport" content="width=device-width, initial-scale=1.0">
              <title>Mening ishlarim</title>
              <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
            
              <style>
                body {
                  background-color: #f8f9fa;
                }
                h1 {
                  text-align: center;
                  margin-top: 40px;
                  font-weight: 600;
                }
                img {
                  width: 100%;
                  height: auto;
                }
              </style>
            </head>
            <body>
            
                
    <section class="hero">
        <h1>Portfolio</h1>
        <p>Veb dasturchi va grafik dizayner</p>
        <a href="#ishlar" class="btn btn-light mt-3">Mening ishlarim</a>
    </section>

    <!-- Portfolio Cards -->
    <section id="ishlar" class="container my-5">
        <div class="section-title position-relative">
            <h2 class="fw-bold">Mening ishlarim</h2>
        </div>
        <div class="row g-4">

              <div class="container mt-5">
                <h1>Mening ishlarim</h1>
                <div class="row mt-4">
            
                  <!-- 1-Karta -->
                  <div class="col-md mb-4 border mx-1 ">
                    <button class="btn p-0 border-0" data-bs-toggle="modal" data-bs-target="#modal1">
                      <img class="rounded-4" src="https://picsum.photos/400/300?random=1" alt="">
                      <div class="p-2">
                        <h5 class="mt-2">Veb sayt loyihasi</h5>
                        <p class="text-muted">Responsive dizayn va zamonaviy ko‘rinishdagi sayt.</p>
                        
                      </div>
                    </button>
                  </div>
            
                  <!-- 2-Karta -->
                  <div class="col-md mb-4 border mx-1">
                    <button class="btn p-0 border-0" data-bs-toggle="modal" data-bs-target="#modal2">
                      <img class="rounded-4" src="https://picsum.photos/400/300?random=2" alt="">
                      <div class="p-2">
                        <h5 class="mt-2">Mobil ilova</h5>
                        <p class="text-muted">iOS va Android uchun zamonaviy mobil ilova.</p>
                      </div>
                    </button>
                  </div>
            
                  <!-- 3-Karta -->
                  <div class="col-md mb-4 border mx-1">
                    <button class="btn p-0 border-0" data-bs-toggle="modal" data-bs-target="#modal3">
                      <img class="rounded-4" src="https://picsum.photos/400/300?random=3" alt="">
                      <div class="p-2">
                        <h5 class="mt-2">Blog sayti</h5>
                        <p class="text-muted">Kontent boshqaruv tizimiga ega blog platformasi.</p>
                      </div>
                    </button>
                  </div>
            
                </div>
              </div>
            
              <!-- Modal 1 -->
              <div class="modal fade" id="modal1" tabindex="-1" aria-labelledby="label1" aria-hidden="true">
                <div class="modal-dialog modal-dialog-centered modal-dialog-scrollable">
                  <div class="modal-content">
                    <div class="modal-header">
                      <h5 class="modal-title" id="label1">Veb sayt loyihasi</h5>
                      <button class="btn-close" data-bs-dismiss="modal"></button>
                    </div>
                    <div class="modal-body">
                      <img src="https://picsum.photos/400/300?random=1" class="rounded-3 mb-3" alt="">
                      <p>Bu loyiha Bootstrap 5 yordamida ishlab chiqilgan. Unda responsiv dizayn, interaktiv komponentlar va silliq animatsiyalar mavjud.</p>
                    </div>
                    <div class="modal-footer">
                      <button class="btn btn-secondary" data-bs-dismiss="modal">Yopish</button>
                      <button class="btn btn-primary">Ko‘rish</button>
                    </div>
                  </div>
                </div>
              </div>
            
              <!-- Modal 2 -->
              <div class="modal fade" id="modal2" tabindex="-1" aria-labelledby="label2" aria-hidden="true">
                <div class="modal-dialog modal-dialog-centered modal-dialog-scrollable">
                  <div class="modal-content">
                    <div class="modal-header">
                      <h5 class="modal-title" id="label2">Mobil ilova</h5>
                      <button class="btn-close" data-bs-dismiss="modal"></button>
                    </div>
                    <div class="modal-body">
                      <img src="https://picsum.photos/400/300?random=2" class="rounded-3 mb-3" alt="">
                      <p>iOS va Android tizimlari uchun ishlab chiqilgan zamonaviy va tezkor mobil dastur.</p>
                    </div>
                    <div class="modal-footer">
                      <button class="btn btn-secondary" data-bs-dismiss="modal">Yopish</button>
                      <button class="btn btn-primary">Ko‘rish</button>
                    </div>
                  </div>
                </div>
              </div>
            
              <!-- Modal 3 -->
              <div class="modal fade" id="modal3" tabindex="-1" aria-labelledby="label3" aria-hidden="true">
            
       
            <div class="modal-dialog modal-dialog-centered modal-dialog-scrollable">
                  <div class="modal-content">
                    <div class="modal-header">
                      <h5 class="modal-title" id="label3">Blog sayti</h5>
                      <button class="btn-close" data-bs-dismiss="modal"></button>
                    </div>
                    <div class="modal-body">
                      <img src="https://picsum.photos/400/300?random=3" class="rounded-3 mb-3" alt="">
                      <p>Bu blog platformasi foydalanuvchilarga kontent joylashtirish va boshqarish imkonini beradi.</p>
                    </div>
                    <div class="modal-footer">
                      <button class="btn btn-secondary" data-bs-dismiss="modal">Yopish</button>
                      <button class="btn btn-primary">Ko‘rish</button>
                    </div>
                  </div>
                </div>
              </div>
            
              <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
            </body>
            </html>
