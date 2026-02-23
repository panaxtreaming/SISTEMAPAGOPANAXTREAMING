<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PANA XTREAMING TV GO - Sistema de Pago</title>
    
    <!-- Favicon con la imagen proporcionada -->
    <link rel="icon" type="image/webp" href="https://dhgf5mcbrms62.cloudfront.net/110979006/header-fcHJMd/CWPhNmu-600x600.webp">
    <link rel="apple-touch-icon" href="https://dhgf5mcbrms62.cloudfront.net/110979006/header-fcHJMd/CWPhNmu-600x600.webp">
    <link rel="shortcut icon" href="https://dhgf5mcbrms62.cloudfront.net/110979006/header-fcHJMd/CWPhNmu-600x600.webp" type="image/webp">
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: #000000;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            max-width: 500px;
            width: 100%;
        }

        .card {
            background: #111111;
            border-radius: 20px;
            padding: 30px 25px;
            box-shadow: 0 20px 40px rgba(255,255,255,0.1);
            text-align: center;
            animation: fadeIn 0.5s ease-in;
            border: 1px solid #333;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .header-image {
            width: 100%;
            max-height: 200px;
            object-fit: cover;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #333;
            background-color: #222;
        }

        h1 {
            color: #fff;
            font-size: 24px;
            margin-bottom: 30px;
            line-height: 1.4;
            text-shadow: 0 2px 4px rgba(0,0,0,0.5);
        }

        .welcome-title {
            color: #ffd700;
            font-size: 28px;
            font-weight: bold;
            margin-bottom: 20px;
            text-transform: uppercase;
            text-shadow: 0 0 10px rgba(255,215,0,0.3);
        }

        .btn {
            background: linear-gradient(135deg, #ffd700 0%, #ffa500 100%);
            color: #000;
            border: none;
            padding: 15px 40px;
            font-size: 18px;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.3s, box-shadow 0.3s;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin: 10px 0;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(255,215,0,0.3);
        }

        .btn:active {
            transform: translateY(0);
        }

        .bank-info {
            margin-top: 20px;
            padding: 20px;
            background: #1a1a1a;
            border-radius: 15px;
            border: 1px solid #333;
        }

        .bank-name {
            color: #ffd700;
            font-size: 22px;
            font-weight: bold;
            margin-bottom: 20px;
            text-transform: uppercase;
        }

        .info-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            margin: 10px 0;
            background: #222;
            border-radius: 10px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.3);
            border: 1px solid #333;
        }

        .info-label {
            font-weight: bold;
            color: #ffd700;
            font-size: 16px;
        }

        .info-value {
            font-family: monospace;
            font-size: 18px;
            color: #fff;
            font-weight: bold;
        }

        .copy-btn {
            background: #ffd700;
            color: #000;
            border: none;
            padding: 8px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
            font-weight: bold;
            transition: all 0.3s;
        }

        .copy-btn:hover {
            background: #ffa500;
            transform: scale(1.05);
        }

        .copy-btn.copied {
            background: #28a745;
            color: white;
        }

        .message-section {
            margin-top: 30px;
        }

        .message-text {
            color: #ffd700;
            font-size: 18px;
            font-weight: bold;
            margin-bottom: 20px;
            text-shadow: 0 0 5px rgba(255,215,0,0.3);
        }

        .whatsapp-btn {
            background: #25d366;
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 18px;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: bold;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            border: 1px solid #128C7E;
        }

        .whatsapp-btn:hover {
            background: #128C7E;
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(37,211,102,0.3);
        }

        .hidden {
            display: none;
        }

        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            background: #28a745;
            color: white;
            padding: 15px 25px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            animation: slideIn 0.3s ease-in;
            z-index: 1000;
            border: 1px solid #ffd700;
        }

        @keyframes slideIn {
            from { transform: translateX(100%); }
            to { transform: translateX(0); }
        }

        .image-error {
            color: #ff6b6b;
            font-size: 12px;
            margin-top: 5px;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Pantalla de bienvenida -->
        <div id="welcomeScreen" class="card">
            <img src="https://dhgf5mcbrms62.cloudfront.net/110979006/header-fcHJMd/CWPhNmu-600x600.webp" 
                 alt="PANA XTREAMING TV GO" 
                 class="header-image"
                 onerror="this.onerror=null; this.src='data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNjAwIiBoZWlnaHQ9IjIwMCIgdmlld0JveD0iMCAwIDYwMCAyMDAiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PHJlY3Qgd2lkdGg9IjYwMCIgaGVpZ2h0PSIyMDAiIGZpbGw9IiMzMzMiLz48dGV4dCB4PSI1MCUiIHk9IjUwJSIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjI0IiBmaWxsPSIjZmZkNzAwIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkeT0iLjNlbSI+UEFOQSBYVFJFQU1JTkc8L3RleHQ+PC9zdmc+';">
            <div class="welcome-title">¡BIENVENIDOS!</div>
            <h1>AL SISTEMA DE PAGO DE SERVICIOS<br>PANA XTREAMING TV GO</h1>
            <button class="btn" onclick="showBankInfo()">ADELANTE</button>
        </div>

        <!-- Pantalla de información bancaria -->
        <div id="bankScreen" class="card hidden">
            <img src="https://dhgf5mcbrms62.cloudfront.net/110979006/header-fcHJMd/CWPhNmu-600x600.webp" 
                 alt="PANA XTREAMING TV GO" 
                 class="header-image"
                 onerror="this.onerror=null; this.src='data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNjAwIiBoZWlnaHQ9IjIwMCIgdmlld0JveD0iMCAwIDYwMCAyMDAiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PHJlY3Qgd2lkdGg9IjYwMCIgaGVpZ2h0PSIyMDAiIGZpbGw9IiMzMzMiLz48dGV4dCB4PSI1MCUiIHk9IjUwJSIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjI0IiBmaWxsPSIjZmZkNzAwIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkeT0iLjNlbSI+UEFOQSBYVFJFQU1JTkc8L3RleHQ+PC9zdmc+';">
            
            <div class="bank-name">BANCO MERCANTIL</div>
            
            <div class="bank-info">
                <div class="info-item">
                    <span class="info-label">📞 TELÉFONO:</span>
                    <span class="info-value" id="phoneNumber">04120754787</span>
                    <button class="copy-btn" onclick="copyToClipboard('04120754787', event)">COPIAR</button>
                </div>
                
                <div class="info-item">
                    <span class="info-label">🆔 CÉDULA:</span>
                    <span class="info-value" id="idNumber">1967475</span>
                    <button class="copy-btn" onclick="copyToClipboard('1967475', event)">COPIAR</button>
                </div>
            </div>

            <div class="message-section">
                <p class="message-text">¡ENVÍE LA CAPTURA DE SU PANTALLA AL SIGUIENTE WHATSAPP!</p>
                <button class="whatsapp-btn" onclick="openWhatsApp()">
                    <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91C2.13 13.72 2.63 15.45 3.53 16.98L2.07 21.94L7.16 20.51C8.67 21.33 10.33 21.78 12.04 21.78C17.5 21.78 21.95 17.33 21.95 11.87C21.95 6.41 17.5 2 12.04 2ZM12.04 20.18C10.52 20.18 9.04 19.78 7.74 19.02L7.41 18.83L4.45 19.64L5.28 16.75L5.06 16.41C4.22 15.05 3.77 13.5 3.77 11.91C3.77 7.33 7.46 3.64 12.04 3.64C16.62 3.64 20.31 7.33 20.31 11.91C20.31 16.49 16.62 20.18 12.04 20.18ZM16.24 13.82C16.01 13.71 14.91 13.18 14.7 13.1C14.49 13.02 14.33 12.98 14.17 13.21C14.01 13.44 13.55 13.93 13.41 14.09C13.27 14.25 13.13 14.27 12.9 14.16C11.79 13.64 11.06 13.23 10.33 12.21C10.1 11.88 10.56 11.91 10.99 11.08C11.07 10.93 11.03 10.8 10.97 10.69C10.91 10.58 10.41 9.48 10.21 9.02C10.01 8.57 9.8 8.63 9.64 8.62C9.49 8.61 9.31 8.61 9.13 8.61C8.95 8.61 8.66 8.67 8.41 8.95C8.16 9.23 7.41 9.93 7.41 11.36C7.41 12.79 8.44 14.17 8.59 14.37C8.74 14.57 10.5 17.16 13.16 18.21C13.86 18.5 14.4 18.65 14.82 18.77C15.53 18.97 16.17 18.94 16.68 18.86C17.25 18.77 18.44 18.3 18.66 17.78C18.88 17.26 18.88 16.81 18.82 16.71C18.76 16.61 18.58 16.54 18.32 16.43C18.06 16.32 16.47 15.54 16.24 13.82Z"/>
                    </svg>
                    ENVIAR COMPROBANTE
                </button>
            </div>
        </div>
    </div>

    <div id="notification" class="notification hidden"></div>

    <script>
        function showBankInfo() {
            document.getElementById('welcomeScreen').classList.add('hidden');
            document.getElementById('bankScreen').classList.remove('hidden');
        }

        function showNotification(message, isError = false) {
            const notification = document.getElementById('notification');
            notification.textContent = message;
            notification.style.background = isError ? '#dc3545' : '#28a745';
            notification.classList.remove('hidden');
            
            setTimeout(() => {
                notification.classList.add('hidden');
            }, 2000);
        }

        function copyToClipboard(text, event) {
            event.preventDefault();
            event.stopPropagation();
            
            const button = event.target;
            
            if (navigator.clipboard && navigator.clipboard.writeText) {
                navigator.clipboard.writeText(text).then(() => {
                    const originalText = button.textContent;
                    button.textContent = '✓ COPIADO';
                    button.classList.add('copied');
                    
                    showNotification(`¡${text} copiado!`);
                    
                    setTimeout(() => {
                        button.textContent = originalText;
                        button.classList.remove('copied');
                    }, 2000);
                    
                    if (navigator.vibrate) {
                        navigator.vibrate(50);
                    }
                }).catch(err => {
                    fallbackCopyText(text, button);
                });
            } else {
                fallbackCopyText(text, button);
            }
        }

        function fallbackCopyText(text, button) {
            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            
            try {
                textarea.select();
                textarea.setSelectionRange(0, 99999);
                const successful = document.execCommand('copy');
                
                if (successful) {
                    const originalText = button.textContent;
                    button.textContent = '✓ COPIADO';
                    button.classList.add('copied');
                    
                    showNotification(`¡${text} copiado!`);
                    
                    setTimeout(() => {
                        button.textContent = originalText;
                        button.classList.remove('copied');
                    }, 2000);
                    
                    if (navigator.vibrate) {
                        navigator.vibrate(50);
                    }
                } else {
                    showNotification('Error al copiar', true);
                }
            } catch (err) {
                showNotification('Error al copiar', true);
            } finally {
                document.body.removeChild(textarea);
            }
        }

        function openWhatsApp() {
            const phoneNumber = '584120754787';
            const message = 'Hola, aquí está mi comprobante de pago para PANA XTREAMING TV GO';
            const whatsappUrl = `https://wa.me/${phoneNumber}?text=${encodeURIComponent(message)}`;
            
            window.open(whatsappUrl, '_blank');
            showNotification('Redirigiendo a WhatsApp...');
        }

        document.addEventListener('DOMContentLoaded', function() {
            const buttons = document.querySelectorAll('button');
            buttons.forEach(button => {
                button.addEventListener('click', function(e) {
                    e.preventDefault();
                });
            });
        });
    </script>
</body>
</html>
