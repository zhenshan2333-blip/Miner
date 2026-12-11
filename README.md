# 挖矿放置 · Miner Idle

竖屏像素风挂机挖矿小游戏。纯静态单文件，无后端、无登录、无云存档；进度保存在浏览器 `localStorage`，可手动导出/导入 JSON。

![游戏预览](screenshot.png)

## 玩法

- 点击「挖矿」或开启「自动挖矿」，每镐获得随机矿石；
- 卖出矿石获得金币，升级镐子提高速度与产量；
- 当前矿层挖满后「下潜」，进入更深、更值钱的矿层；
- 共 5 层：浅层矿洞 → 铁脉层 → 银脉层 → 金脉层 → 晶簇洞。

## 本地运行

直接双击 `index.html` 即可，或起一个静态服务器：

```bash
python -m http.server 8080
```

然后打开 `http://127.0.0.1:8080/`。

## 部署到 GitHub Pages

1. 把本目录推到 GitHub 仓库；
2. 仓库 `Settings → Pages`；
3. `Build and deployment` 选择 `Deploy from a branch`；
4. Branch 选 `main`，目录选 `/ (root)`；
5. 保存后访问 `https://<用户名>.github.io/Miner/`。

## 存档

- 自动保存到 `localStorage`，键名 `miner-idle-save-v1`；
- 「导出存档」下载 JSON；
- 「导入」选择之前导出的 JSON；
- 换设备/清浏览器前请先导出备份。

## 说明

- 客户端单机游戏，存档可被本机修改，没有防作弊/排行榜；
- 无任何外部依赖、字体或图片，离线也能玩。
