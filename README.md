<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>新年烟花</title>
    <script>
        // 自动跳转到烟花页面
        setTimeout(function() {
            window.location.href = "fireworks.html";
        }, 1000);
    </script>
    <style>
        body {
            background: linear-gradient(to bottom, #000428, #004e92);
            color: #fff;
            text-align: center;
            font-family: 'Microsoft YaHei', sans-serif;
            margin: 0;
            padding: 50px;
            height: 100vh;
            box-sizing: border-box;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }
        a {
            color: #ff0080;
            text-decoration: none;
            font-size: 20px;
            background: rgba(255, 0, 128, 0.2);
            padding: 15px 30px;
            border-radius: 25px;
            border: 1px solid #ff0080;
            transition: all 0.3s ease;
        }
        a:hover {
            background: rgba(255, 0, 128, 0.4);
            transform: scale(1.1);
        }
    </style>
</head>
<body>
    <h1>🎆 新年烟花网页 🎆</h1>
    <p>正在跳转到烟花页面...</p>
    <a href="fireworks.html">立即进入</a>
</body>
</html>