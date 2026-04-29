<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RTZshop Asset Calculator</title>
    <style>
        body {
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: radial-gradient(circle at top right, #1a1a2e, #0f0f1a);
            font-family: 'Segoe UI', sans-serif;
        }

        .glass-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(15px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
            text-align: center;
            width: 320px;
        }

        h3 { color: #fff; margin-bottom: 20px; font-weight: 300; letter-spacing: 1px; }

        input {
            width: 100%;
            padding: 15px;
            background: rgba(0, 0, 0, 0.2);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            color: #00d2ff;
            font-size: 20px;
            text-align: center;
            box-sizing: border-box;
            transition: 0.3s;
        }

        input:focus {
            outline: none;
            border-color: #00d2ff;
            box-shadow: 0 0 10px rgba(0, 210, 255, 0.2);
        }

        .result-label { color: #888; margin-top: 25px; font-size: 14px; }
        .result-val {
            font-size: 32px;
            color: #fff;
            margin-top: 5px;
            text-shadow: 0 0 15px rgba(0, 210, 255, 0.5);
        }
    </style>
</head>
<body>

    <div class="glass-card">
        <h3>ASSET CALCULATOR</h3>
        <input type="number" id="inputNum" placeholder="输入数字..." oninput="calculate()">
        <div class="result-label">转换结果 (x 0.020)</div>
        <div class="result-val" id="result">0.000</div>
    </div>

    <script>
        function calculate() {
            let num = document.getElementById('inputNum').value;
            let resultSpan = document.getElementById('result');
            if (num) {
                // 计算并强制显示三位小数
                let val = (num * 0.020).toFixed(3);
                resultSpan.innerText = val;
            } else {
                resultSpan.innerText = "0.000";
            }
        }
    </script>
</body>
</html>
