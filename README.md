# Gaming-ind-ac-store
100% insurance 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GAMING IND - Free Fire Account Store</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Rajdhani:wght@500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #ff4500;
            --primary-glow: #ff6b00;
            --bg-dark: #0a0a0c;
            --card-bg: #141419;
            --text-light: #f0f0f5;
            --accent-green: #00ff88;
            --accent-blue: #00c3ff;
            --accent-yellow: #ffcc00;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Rajdhani', sans-serif; }
        body { background-color: var(--bg-dark); color: var(--text-light); }
        
        header {
            display: flex; justify-content: space-between; align-items: center;
            padding: 15px 5%; background: rgba(10, 10, 12, 0.95);
            border-bottom: 2px solid var(--primary); position: sticky; top: 0; z-index: 100;
        }
        .logo { font-family: 'Orbitron', sans-serif; font-size: 24px; font-weight: 900; color: var(--primary); text-shadow: 0 0 10px var(--primary); }
        .nav-btns { display: flex; gap: 10px; align-items: center; flex-wrap: wrap; }
        .nav-btns button {
            background: transparent; border: 1px solid var(--primary); color: #fff;
            padding: 8px 16px; font-weight: 700; cursor: pointer; border-radius: 4px; transition: 0.3s;
        }
        .nav-btns button:hover { background: var(--primary); box-shadow: 0 0 15px var(--primary); }

        .user-status { color: var(--accent-green); font-weight: bold; margin-right: 10px; font-size: 14px; display: none; }

        .hero {
            text-align: center; padding: 60px 20px;
            background: linear-gradient(rgba(0,0,0,0.8), rgba(10,10,12,1)), url('https://images.unsplash.com/photo-1542751371-adc38448a05e?auto=format&fit=crop&w=1200&q=80') center/cover;
        }
        .hero h1 { font-family: 'Orbitron', sans-serif; font-size: 42px; color: #fff; text-shadow: 0 0 15px var(--primary); }
        .hero p { font-size: 18px; margin: 15px 0 25px; color: #ccc; }
        .cta-btns { display: flex; justify-content: center; gap: 15px; flex-wrap: wrap; }
        .btn-main { background: var(--primary); color: #fff; padding: 12px 28px; font-size: 18px; font-weight: 700; border: none; cursor: pointer; border-radius: 5px; box-shadow: 0 0 15px var(--primary); }
        .btn-sec { background: transparent; border: 2px solid var(--accent-green); color: var(--accent-green); padding: 12px 28px; font-size: 18px; font-weight: 700; cursor: pointer; border-radius: 5px; }
        .btn-sec:hover { background: var(--accent-green); color: #000; box-shadow: 0 0 15px var(--accent-green); }

        .payment-banner {
            background: #111116;
            border: 1px solid #252530;
            border-radius: 8px;
            padding: 20px;
            margin: 20px 0 40px;
            text-align: center;
        }
        .payment-banner h3 {
            font-family: 'Orbitron', sans-serif;
            color: var(--accent-yellow);
            font-size: 18px;
            margin-bottom: 12px;
        }
        .payment-methods {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 20px;
            flex-wrap: wrap;
        }
        .payment-chip {
            background: #1c1c24;
            border: 1px solid #333;
            padding: 8px 16px;
            border-radius: 6px;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 14px;
        }

        .container { max-width: 1200px; margin: 40px auto; padding: 0 20px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 25px; }
        .card { background: var(--card-bg); border: 1px solid #222; border-radius: 8px; overflow: hidden; position: relative; transition: 0.3s; }
        .card:hover { border-color: var(--primary); transform: translateY(-5px); box-shadow: 0 5px 20px rgba(255,69,0,0.3); }
        .card-img-gallery { width: 100%; height: 200px; background: #222; display: flex; flex-direction: column; position: relative; }
        .main-img { width: 100%; height: 140px; background-size: cover; background-position: center; }
        .thumb-bar { display: flex; height: 60px; border-top: 1px solid #333; }
        .thumb { flex: 1; background-size: cover; background-position: center; cursor: pointer; border-right: 1px solid #222; opacity: 0.7; transition: 0.2s; }
        .thumb:hover { opacity: 1; border: 1px solid var(--primary); }
        .card-body { padding: 20px; }
        .card-title { font-family: 'Orbitron', sans-serif; font-size: 18px; margin-bottom: 10px; }
        .price { font-size: 22px; color: var(--accent-green); font-weight: 700; margin: 10px 0; }
        .buy-btn { width: 100%; background: #25D366; color: #fff; border: none; padding: 10px; font-weight: 700; cursor: pointer; border-radius: 4px; display: flex; align-items: center; justify-content: center; gap: 8px; font-size: 15px; margin-top: 10px; }

        .sold-out-badge {
            position: absolute; top: 10px; right: 10px;
            background: #ff3333; color: #fff; font-family: 'Orbitron', sans-serif;
            font-size: 12px; font-weight: 900; padding: 4px 10px; border-radius: 4px;
            box-shadow: 0 0 10px rgba(255,51,51,0.8); z-index: 5;
        }

        .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.85); z-index: 1000; justify-content: center; align-items: center; }
        .modal-content { background: var(--card-bg); border: 2px solid var(--primary); width: 90%; max-width: 550px; max-height: 90vh; overflow-y: auto; border-radius: 8px; padding: 30px; position: relative; }
        .close-btn { position: absolute; top: 15px; right: 20px; font-size: 24px; color: #fff; cursor: pointer; }
        .form-group { margin-bottom: 15px; }
        .form-group label { display: block; margin-bottom: 5px; font-weight: 600; }
        .form-group input, .form-group textarea, .form-group select { width: 100%; padding: 10px; background: #0a0a0c; border: 1px solid #333; color: #fff; border-radius: 4px; }
        .submit-btn { width: 100%; background: var(--primary); color: #fff; padding: 12px; border: none; font-weight: 700; cursor: pointer; border-radius: 4px; margin-top: 10px; }
        
        .auth-tabs { display: flex; gap: 10px; margin-bottom: 20px; border-bottom: 1px solid #333; }
        .auth-tab { flex: 1; text-align: center; padding: 10px; cursor: pointer; font-weight: 700; font-family: 'Orbitron', sans-serif; color: #888; border-bottom: 2px solid transparent; }
        .auth-tab.active { color: var(--primary); border-bottom-color: var(--primary); }
        .auth-form { display: none; }
        .auth-form.active { display: block; }

        .multi-image-preview { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin-top: 10px; }
        .preview-box { height: 75px; background: #0a0a0c; border: 1px dashed #444; display: flex; align-items: center; justify-content: center; overflow: hidden; border-radius: 4px; font-size: 12px; color: #666; text-align: center; }
        .preview-box img { width: 100%; height: 100%; object-fit: cover; }
        
        .pay-options { display: flex; flex-direction: column; gap: 10px; margin: 15px 0; }
        .pay-option { background: #1c1c24; border: 1px solid #333; padding: 12px; border-radius: 6px; cursor: pointer; display: flex; align-items: center; gap: 10px; }
        .pay-option:hover { border-color: var(--accent-green); }
        .pay-option input { width: auto; }

        .gateway-card { background: #0f0f14; border: 1px solid #2a2a35; padding: 15px; border-radius:
