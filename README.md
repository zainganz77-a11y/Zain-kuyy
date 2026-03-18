# Zain-kuyy
Link
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kirim Pesan - Zain</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&display=swap');

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background: linear-gradient(135deg, #e0eafc 0%, #cfdef3 100%);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            color: #2d3436;
        }

        /* Container Utama dengan efek Glassmorphism */
        .container {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            padding: 40px 30px;
            border-radius: 24px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.05);
            width: 90%;
            max-width: 380px;
            text-align: center;
            border: 1px solid rgba(255, 255, 255, 0.5);
        }

        .avatar {
            width: 70px;
            height: 70px;
            background: linear-gradient(45deg, #6c5ce7, #a29bfe);
            border-radius: 20px;
            margin: -75px auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 30px;
            box-shadow: 0 10px 20px rgba(108, 92, 231, 0.2);
        }

        h2 {
            font-weight: 800;
            font-size: 1.4rem;
            margin-bottom: 25px;
            color: #2d3436;
        }

        input, textarea {
            width: 100%;
            padding: 16px;
            margin-bottom: 12px;
            border: 2px solid #f1f3f5;
            border-radius: 16px;
            font-size: 1rem;
            outline: none;
            background: #f8f9fa;
            transition: 0.3s;
            font-family: inherit;
        }

        input:focus, textarea:focus {
            border-color: #6c5ce7;
            background: #fff;
            box-shadow: 0 0 0 4px rgba(108, 92, 231, 0.1);
        }

        .show-pass {
            display: flex;
            align-items: center;
            font-size: 0.85rem;
            color: #636e72;
            margin: -5px 0 20px 5px;
            cursor: pointer;
        }

        .show-pass input {
            width: auto;
            margin-right: 8px;
            margin-bottom: 0;
        }

        .btn {
            width: 100%;
            padding: 16px;
            background: #2d3436;
            color: white;
            border: none;
            border-radius: 16px;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: 0.3s;
        }

        .btn:hover {
            background: #000;
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }

        .hidden { display: none; }

        .footer-text {
            margin-top: 30px;
            padding-top: 20px;
            border-top: 1px solid #eee;
            font-size: 0.75rem;
            color: #b2bec3;
            font-weight: 600;
            letter-spacing: 1px;
        }

        textarea { height: 120px; resize: none; }
    </style>
</head>
<body>

    <div class="container">
        <div id="loginStep">
            <div class="avatar">✨</div>
            <h2>Selamat Datang</h2>
            <input type="text" id="username" placeholder="Siapa namamu?">
            <input type="password" id="password" placeholder="Masukkan sandi">
            <label class="show-pass">
                <input type="checkbox" onclick="togglePass()"> Tampilkan sandi
            </label>
            <button class="btn" onclick="goNext()">Lanjut</button>
        </div>

        <div id="messageStep" class="hidden">
            <div class="avatar">💬</div>
            <h2>Kirim pesan ke Zain</h2>
            <form id="contactForm">
                <input type="hidden" name="access_key" value="324d1abd-5619-465a-a217-c5d4ec148dab">
                <input type="hidden" name="pengirim" id="hiddenUser">
                <textarea name="pesan" placeholder="Tulis sesuatu yang menarik..." required></textarea>
                <button type="submit" id="sendBtn" class="btn">Kirim Sekarang</button>
            </form>
        </div>

        <div id="thanksStep" class="hidden">
            <div class="avatar">✅</div>
            <h2>Terima Kasih</h2>
            <p style="color: #636e72; line-height: 1.6;">pesan mu berhasil terkirim ke zain</p>
            <button class="btn" onclick="location.reload()" style="margin-top: 20px; background: #f1f3f5; color: #2d3436;">Kirim lagi</button>
            
            <div class="footer-text">
                By PT zain corp kencana
            </div>
        </div>
    </div>

    <script>
        function togglePass() {
            const x = document.getElementById("password");
            x.type = x.type === "password" ? "text" : "password";
        }

        function goNext() {
            const user = document.getElementById("username").value;
            const pass = document.getElementById("password").value;
            
            if (pass === "zynx") {
                document.getElementById("hiddenUser").value = user || "Anonim";
                document.getElementById("loginStep").classList.add("hidden");
                document.getElementById("messageStep").classList.remove("hidden");
            } else {
                alert("Sandi salah, silakan coba lagi.");
            }
        }

        const form = document.getElementById('contactForm');
        const btn = document.getElementById('sendBtn');

        form.addEventListener('submit', function(e) {
            e.preventDefault();
            btn.innerText = "Mengirim...";
            btn.disabled = true;

            const formData = new FormData(form);
            const object = Object.fromEntries(formData);
            const json = JSON.stringify(object);

            fetch('https://api.web3forms.com/submit', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
                body: json
            })
            .then(res => {
                if (res.ok) {
                    document.getElementById("messageStep").classList.add("hidden");
                    document.getElementById("thanksStep").classList.remove("hidden");
                }
            })
            .catch(() => {
                alert("Gagal terkirim, cek koneksi kamu.");
                btn.innerText = "Kirim Sekarang";
                btn.disabled = false;
            });
        });
    </script>
</body>
</html>
