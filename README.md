[index.html](https://github.com/user-attachments/files/26363139/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>布语AI生图 | 桌布电商专属生图工具</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Microsoft YaHei', sans-serif;
        }
        body {
            background-color: #1E1E2E;
            color: #F8F9FA;
            min-height: 100vh;
            padding: 20px;
        }
        /* 头部样式（科技风标题） */
        .header {
            text-align: center;
            margin-bottom: 40px;
            padding: 20px 0;
            border-bottom: 1px solid rgba(0, 180, 216, 0.3);
        }
        .header h1 {
            font-size: 2.5rem;
            color: #00B4D8;
            text-shadow: 0 0 10px rgba(0, 180, 216, 0.7);
            margin-bottom: 10px;
        }
        .header p {
            color: #CED4DA;
            font-size: 1.1rem;
        }
        /* 核心操作区（科技风卡片） */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 300px 1fr;
            gap: 30px;
        }
        .setting-panel {
            background-color: #2D2D3F;
            border-radius: 12px;
            padding: 25px;
            box-shadow: 0 0 20px rgba(0, 180, 216, 0.2);
        }
        .setting-panel h2 {
            color: #00B4D8;
            margin-bottom: 20px;
            font-size: 1.5rem;
            border-left: 3px solid #00B4D8;
            padding-left: 10px;
        }
        .option-group {
            margin-bottom: 25px;
        }
        .option-group label {
            display: block;
            margin-bottom: 10px;
            color: #CED4DA;
            font-size: 1.1rem;
        }
        .option-group select, .option-group input {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid rgba(0, 180, 216, 0.5);
            border-radius: 8px;
            background-color: #3D3D5C;
            color: #F8F9FA;
            font-size: 1rem;
            outline: none;
            transition: all 0.3s ease;
        }
        .option-group select:focus, .option-group input:focus {
            border-color: #00B4D8;
            box-shadow: 0 0 10px rgba(0, 180, 216, 0.5);
        }
        /* 生成按钮（科技风发光） */
        #generateBtn {
            width: 100%;
            padding: 15px;
            background-color: #00B4D8;
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 0 15px rgba(0, 180, 216, 0.5);
        }
        #generateBtn:hover {
            background-color: #0096C7;
            box-shadow: 0 0 25px rgba(0, 180, 216, 0.8);
            transform: translateY(-2px);
        }
        /* 图片展示区 */
        .result-panel {
            background-color: #2D2D3F;
            border-radius: 12px;
            padding: 25px;
            box-shadow: 0 0 20px rgba(0, 180, 216, 0.2);
        }
        .result-panel h2 {
            color: #00B4D8;
            margin-bottom: 20px;
            font-size: 1.5rem;
            border-left: 3px solid #00B4D8;
            padding-left: 10px;
        }
        .image-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }
        .image-item {
            background-color: #3D3D5C;
            border-radius: 8px;
            padding: 15px;
            text-align: center;
            transition: all 0.3s ease;
        }
        .image-item:hover {
            box-shadow: 0 0 15px rgba(0, 180, 216, 0.5);
            transform: translateY(-5px);
        }
        .image-item img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 8px;
            margin-bottom: 15px;
        }
        .download-btn {
            padding: 8px 15px;
            background-color: #3D3D5C;
            border: 1px solid #00B4D8;
            color: #00B4D8;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        .download-btn:hover {
            background-color: #00B4D8;
            color: white;
        }
        /* 加载动画 */
        .loading {
            display: none;
            text-align: center;
            padding: 50px;
        }
        .loading span {
            display: inline-block;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background-color: #00B4D8;
            margin: 0 5px;
            animation: loading 1.2s infinite ease-in-out;
        }
        .loading span:nth-child(2) {
            animation-delay: 0.2s;
        }
        .loading span:nth-child(3) {
            animation-delay: 0.4s;
        }
        @keyframes loading {
            0%, 100% {
                transform: scale(0.8);
                opacity: 0.5;
            }
            50% {
                transform: scale(1.2);
                opacity: 1;
            }
        }
        /* 响应式适配 */
        @media (max-width: 768px) {
            .container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>布语AI生图</h1>
        <p>桌布电商主图/详情图专属生成器 | 一键出图，免费商用</p>
    </div>

    <div class="container">
        <!-- 设置面板 -->
        <div class="setting-panel">
            <h2>生成设置</h2>
            <div class="option-group">
                <label for="style">桌布风格</label>
                <select id="style">
                    <option value="北欧ins风" selected>北欧ins风</option>
                    <option value="简约风">简约风</option>
                    <option value="奶油风">奶油风</option>
                    <option value="新中式">新中式</option>
                    <option value="日系风">日系风</option>
                </select>
            </div>
            <div class="option-group">
                <label for="imageType">图片类型</label>
                <select id="imageType">
                    <option value="主图" selected>淘宝主图（800×800）</option>
                    <option value="白底图">合规白底图</option>
                    <option value="场景图">家居场景图</option>
                </select>
            </div>
            <div class="option-group">
                <label for="pattern">桌布花纹（可选）</label>
                <input type="text" id="pattern" placeholder="例如：格子、碎花、条纹、纯色">
            </div>
            <div class="option-group">
                <label for="num">生成数量</label>
                <select id="num">
                    <option value="3" selected>3张</option>
                    <option value="4">4张</option>
                    <option value="5">5张</option>
                </select>
            </div>
            <button id="generateBtn">一键生成桌布图片</button>
        </div>

        <!-- 结果展示面板 -->
        <div class="result-panel">
            <h2>生成结果（点击下载）</h2>
            <div class="loading" id="loading">
                <span></span>
                <span></span>
                <span></span>
                <p>生成中...请稍候</p>
            </div>
            <div class="image-container" id="imageContainer">
                <!-- 生成的图片会在这里展示 -->
                <p style="grid-column: 1 / -1; text-align: center; color: #CED4DA;">点击生成按钮，获取你的桌布图片</p>
            </div>
        </div>
    </div>

    <script>
        // 替换成你自己的APIKey（Segmind和Hugging Face二选一，推荐Segmind）
        const segmindApiKey = "SG_3c0e3d20e12829e9"; // 注册地址：https://www.segmind.com/（注册后直接复制APIKey粘贴此处）
        const hfApiKey = "替换成你的Hugging Face免费APIKey"; // 注册地址：https://huggingface.co/（备用，无需替换，除非不用Segmind）

        // 获取DOM元素
        const generateBtn = document.getElementById('generateBtn');
        const styleSelect = document.getElementById('style');
        const imageTypeSelect = document.getElementById('imageType');
        const patternInput = document.getElementById('pattern');
        const numSelect = document.getElementById('num');
        const imageContainer = document.getElementById('imageContainer');
        const loading = document.getElementById('loading');

        // 桌布专属提示词模板（根据选择自动生成，无需用户输入）
        function getPrompt() {
            const style = styleSelect.value;
            const imageType = imageTypeSelect.value;
            const pattern = patternInput.value || "纯色"; // 默认纯色
            let prompt = "";

            if (imageType === "主图") {
                prompt = `${style}桌布，${pattern}，高清电商主图，800×800，居中构图，明亮柔和自然光，实木餐桌，干净简约家居场景，质感细腻，高饱和度，无水印，适合淘宝主图，商业摄影风格`;
            } else if (imageType === "白底图") {
                prompt = `纯白色背景，${style}桌布，${pattern}，平铺俯视图，无阴影无杂物，电商平台合规白底图，高清细节，无水印，商业静物摄影`;
            } else if (imageType === "场景图") {
                prompt = `${style}桌布，${pattern}，铺在实木餐桌上，温馨家居场景（客厅/餐厅），自然光影，干净整洁，高清实拍质感，适合淘宝详情页展示，色彩柔和`;
            }
            return prompt;
        }

        // 下载图片函数
        function downloadImage(url, filename) {
            const a = document.createElement('a');
            a.href = url;
            a.download = filename || `桌布_${new Date().getTime()}.png`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
        }

        // 生成图片（调用Segmind API，首选）
        async function generateImage() {
            const prompt = getPrompt();
            const num = numSelect.value;
            loading.style.display = "block";
            imageContainer.innerHTML = "";

            try {
                const response = await fetch("https://api.segmind.com/v1/sd1.5/image-generation", {
                    method: "POST",
                    headers: {
                        "Content-Type": "application/json",
                        "x-api-key": segmindApiKey
                    },
                    body: JSON.stringify({
                        prompt: prompt,
                        width: imageTypeSelect.value === "主图" ? 800 : 1200,
                        height: imageTypeSelect.value === "主图" ? 800 : 800,
                        num_images: num,
                        steps: 25,
                        guidance_scale: 7.5
                    })
                });

                const data = await response.json();
                loading.style.display = "none";

                // 展示生成的图片
                data.images.forEach((imgUrl, index) => {
                    const imageItem = document.createElement('div');
                    imageItem.className = "image-item";
                    imageItem.innerHTML = `
                        <img src="${imgUrl}" alt="桌布图片${index+1}">
                        <button class="download-btn" onclick="downloadImage('${imgUrl}', '桌布_${styleSelect.value}_${index+1}.png')">下载</button>
                    `;
                    imageContainer.appendChild(imageItem);
                });
            } catch (error) {
                loading.style.display = "none";
                imageContainer.innerHTML = `<p style="grid-column: 1 / -1; text-align: center; color: #ff4444;">生成失败，请检查APIKey是否正确，或刷新页面重试</p>`;
                console.error("生成失败：", error);
            }
        }

        // 点击生成按钮触发
        generateBtn.addEventListener('click', generateImage);

        // 备用：调用Hugging Face API（如需切换，注释上面的generateImage，启用下面的）
        // async function generateHfImage() {
        //     const prompt = getPrompt();
        //     const num = numSelect.value;
        //     loading.style.display = "block";
        //     imageContainer.innerHTML = "";

        //     try {
        //         const response = await fetch("https://api-inference.huggingface.co/models/runwayml/stable-diffusion-v1-5", {
        //             method: "POST",
        //             headers: {
        //                 "Content-Type": "application/json",
        //                 "Authorization": `Bearer ${hfApiKey}`
        //             },
        //             body: JSON.stringify({
        //                 inputs: prompt,
        //                 parameters: {
        //                     width: imageTypeSelect.value === "主图" ? 800 : 1200,
        //                     height: imageTypeSelect.value === "主图" ? 800 : 800,
        //                     num_images_per_prompt: num,
        //                     guidance_scale: 7.5
        //                 }
        //             })
        //         });

        //         const blob = await response.blob();
        //         const imgUrl = URL.createObjectURL(blob);
        //         loading.style.display = "none";

        //         // 展示图片（Hugging Face一次生成1张，循环生成对应数量）
        //         for (let i = 0; i < num; i++) {
        //             const imageItem = document.createElement('div');
        //             imageItem.className = "image-item";
        //             imageItem.innerHTML = `
        //                 <img src="${imgUrl}" alt="桌布图片${i+1}">
        //                 <button class="download-btn" onclick="downloadImage('${imgUrl}', '桌布_${styleSelect.value}_${i+1}.png')">下载</button>
        //             `;
        //             imageContainer.appendChild(imageItem);
        //         }
        //     } catch (error) {
        //         loading.style.display = "none";
        //         imageContainer.innerHTML = `<p style="grid-column: 1 / -1; text-align: center; color: #ff4444;">生成失败，请检查APIKey是否正确，或刷新页面重试</p>`;
        //         console.error("生成失败：", error);
        //     }
        // }
    </script>
</body>
</html>
