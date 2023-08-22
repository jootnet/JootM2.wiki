First, you need to install Node.js


Then, save the following code as ***JootM2ResourceServer.mjs***
```javascript
import { fullArchive } from 'node-7z-archive';
import { fileURLToPath } from 'url';
import * as path from 'path';
import * as fs from 'fs';
import express from 'express'
import cors from 'cors';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const fileUrl = 'https://mirfiles.co.uk/resources/mir2/clients/wemade/mir2_install.exe';
const file = path.join(__dirname, 'mir2_install.exe');
const targetDir = path.join(__dirname, 'mir2_resources');
const serverPort = 55842

// 1.下载安装文件
if (!fs.existsSync(file)) {
    // TODO 这里应该不使用简单的是否存在进行判断，应该结合文件checksum来判断
    import('https').then(https => https.get(fileUrl, response => {
        response.pipe(fs.createWriteStream(file));

        response.on('end', unzipFile);
    }));
}
else {
    unzipFile();
}

// 2.解压安装文件（7z可以解压某些以前的exe文件）
function unzipFile() {
    // TODO 这里每次都重新解压了，想避免出现问题，后期可以优化
    try {
        fs.rmSync(targetDir, { recursive: true });
    } catch {}
    
    fullArchive(file, targetDir)
    .progress(function (files) {
        console.log('Some files are extracted: %s', files);
    })

    // When all is done
    .then(function () {
        genResourcesJson()
    })

    // On error
    .catch(function (err) {
        console.error(err);
    });
}

// 3.生成资源列表
function genResourcesJson() {
    let dataDir = null
    let mapDir = null
    let wavDir = null
    fs.readdirSync(targetDir).forEach((file) => {
        if (file.toLowerCase() == "data") {
            dataDir = file
        } else if (file.toLowerCase() == "map") {
            mapDir = file
        } else if (file.toLowerCase() == "wav") {
            wavDir = file
        }
    });
    if (null == dataDir || null == mapDir || null == wavDir) {
        console.error("Data Map Wav")
        return;
    }
    const images = {}
    const indexDataFiles = new Array
    fs.readdirSync(path.join(targetDir, dataDir)).forEach((file) => {
        var fileNameLower = file.toLowerCase();
        if (fileNameLower.endsWith("wix") || fileNameLower.endsWith("wzx")) indexDataFiles.push(file);
    });
    indexDataFiles.forEach(indexFile => {
        const indexFileNameLowerNoExt = indexFile.split(".")[0].toLowerCase();
        fs.readdirSync(path.join(targetDir, dataDir)).forEach((file) => {
            var fileNameLower = file.toLowerCase();
            if (fileNameLower == indexFileNameLowerNoExt + ".wzl" || fileNameLower == indexFileNameLowerNoExt + ".wil") {
                const libObj = { x: dataDir + '/' + indexFile, l: dataDir + '/' + file }
                images[indexFileNameLowerNoExt] = libObj
            }
        });
    });
    const maps = {}
    fs.readdirSync(path.join(targetDir, mapDir)).forEach((file) => {
        var fileNameLower = file.toLowerCase();
        if (fileNameLower.endsWith("map")) {
            maps[fileNameLower.split('.')[0]] = mapDir + '/' + file;
        }
    });
    const wavs = {}
    fs.readdirSync(path.join(targetDir, wavDir)).forEach((file) => {
        var fileNameLower = file.toLowerCase();
        if (fileNameLower.endsWith("wav")) {
            wavs[fileNameLower.split('.')[0]] = wavDir + '/' + file;
        }
    });
    fs.writeFileSync(path.join(targetDir, "resources.json"), JSON.stringify({ images, maps, wavs}))

    startServer();
}

// 4.启动资源服务器
function startServer() {
    const app = express();
    // 允许跨域
    app.use(cors());
    // 发布静态资源
    app.use(express.static(targetDir));
    app.listen(serverPort, () => {
        console.log(`Server running on port ${serverPort}`);
    });
}
```
Then start the site by executing the following command
```powershell
npm i node-7z-archive --save-dev
npm i express --save-dev
npm i cors --save-dev

node .\JootM2ResourceServer.mjs
```

> [!IMPORTANT]
> Please perform the operation of this article in an empty folder