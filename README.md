# 实景三维模型在线浏览

由 `Desktop\terra_obj\BlockR`（Smart3D/ContextCapture 倾斜摄影成果）转换而来，可直接放到任意静态托管上供他人浏览。

## 文件说明

| 文件 | 大小 | 说明 |
|---|---|---|
| `index.html` | 10 KB | 浏览页面，three.js + OrbitControls 自定义控制器，含阻尼、朝光标缩放、双击定位、俯视/正视/复位、自动旋转、全屏、画质切换 |
| `terra_hd.glb` | 62.8 MB | 高清版：原始全精度 **555 万三角面**，49 张 2048 webp 贴图，Draco 压缩。桌面端流畅 |
| `terra_lite.glb` | 26.9 MB | 轻量版：减面至约 **220 万三角面**，1024 贴图。手机 / 弱网用 |
| `preview.png` | — | 效果预览图 |

原数据：2.79M 顶点 / 5.55M 三角面 / 49 张 8192×8192 贴图 / 覆盖约 1024×790 m。
压缩链路：OBJ → GLB（obj2gltf）→ 补算法线 → Draco + webp（gltf-transform），**830 MB → 26.9–62.8 MB**。

## 一、交互操作说明（已针对地形浏览优化）

| 操作 | 桌面 | 手机 / 平板 |
|---|---|---|
| 旋转 | 左键拖动 | 单指拖动 |
| **平移** | **右键拖动**或**中键拖动**（也可按住 Shift + 左键） | 双指拖动 |
| **缩放** | **滚轮**（朝鼠标指向的那块地方缩放，不会跑偏） | 双指捏合 |
| **快速定位** | 目标位置**双击**，相机飞到该处 | 目标位置**双击轻点** |
| 快捷视角 | 顶部「俯视 / 正视 / 复位」按钮 | 同上 |
| 分级缩放 | 右侧 ＋ / － 按钮，每档固定倍数，便于逐层看清细节 | 同上 |

控制器参数：阻尼平滑（`dampingFactor 0.075`）、旋转灵敏度降到 `0.55` 防止甩飞、平移跟随屏幕平面（`screenSpacePanning`）、**缩放锚定光标**（`zoomToCursor`）、禁止钻到地下（`maxPolarAngle 0.495π`）、近远裁剪面按模型尺寸自适应（避免放大后穿模或深度抖动）。

> 之前用 model-viewer 时平移只能靠双指/右键、缩放固定朝屏幕中心，所以会觉得别扭；换成 three.js 后这几项都可调了。

## 二、本地预览（必须先启动 http 服务）

直接双击 `index.html` 会打不开（`file://` 协议被浏览器拦截模型加载）。用任意一种方式起服务：

```powershell
# 方式 1：Python（本机已装）
cd C:\Users\xudin\Doubao\chats\2026-12-03\new-chat
python -m http.server 8765

# 方式 2：Node
npx serve .
```

然后浏览器打开 `http://127.0.0.1:8765/index.html`。
手机预览：同一 WiFi 下访问 `http://<电脑内网IP>:8765/index.html?m=lite`（`?m=lite` 直接加载轻量版）。

## 三、发布到公网（任选一种）

### A. GitHub Pages（免费，最省事）
1. 新建仓库，把 `index.html`、`terra_hd.glb`、`terra_lite.glb` 三个文件上传到仓库根目录。
2. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存。
3. 一两分钟后访问 `https://<用户名>.github.io/<仓库名>/`，把链接发给任何人即可。
   > 注意：单个文件必须 < 100 MB。`terra_hd.glb` 62.8 MB 可以；如果用 Git LFS 也行。

### B. 阿里云 OSS / 腾讯云 COS（国内访问快，适合正式对外）
1. 新建 Bucket，开启「静态网站托管」，把三个文件传到根目录。
2. 阿里云 OSS 需把 Bucket 读权限设为「公共读」，并绑定自定义域名（默认域名会强制下载）。
3. 访问 `https://<域名>/index.html`。
   要点：给 `.glb` 设置 `Content-Type: model/gltf-binary`，否则个别浏览器会当附件下载。

### C. 公司内网服务器（只给同事看）
把三个文件丢到 Nginx / IIS 的站点目录即可，例如 Nginx：

```nginx
location / {
    root   /var/www/terra;
    index  index.html;
    types { model/gltf-binary glb; }
}
```

## 四、几个必须注意的点

1. **不要直接上传原始 OBJ 目录**：830 MB 且为文本格式，浏览器无法加载。
2. **必须通过 http/https 访问**：`file://` 下 fetch 会被 CORS 拦。
3. **坐标**：模型坐标已按 `SRSOrigin 581033.8156, 3746362.1243, 755.22` 做了本地化，页面显示的是模型自身坐标（局部坐标），不与地图联动。若要在 Cesium 里叠到真实经纬度，需要按 EPSG:4546+5609 反算后在页面里加 `modelMatrix` 平移。
4. **手机性能**：高清版 555 万面在中低端手机会掉帧，建议分享链接时用 `?m=lite`。
5. **后续更新模型**：直接替换同名 `.glb` 即可，页面无需改动。

## 五、想继续优化的方向

- 若要**更大范围**（几平方公里以上）：把 `terra_obj` 的整个 `Data` 目录用 `CesiumLab` 或开源 `fanvanzh/3dtiles` 切成 3D Tiles，再用 CesiumJS 加载，这样能承载 GB 级数据。
- 若要**看清贴地细节**：把贴图保留到 4096，`terra_hd.glb` 会涨到约 150 MB，需配 CDN。
- 若要**量测**（测距、测面积、标高）：model-viewer 不支持，需要换成 CesiumJS + 拾取，或直接用 CesiumLab / 图新地球发布。

