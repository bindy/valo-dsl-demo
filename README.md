# 指令型节点 demo：模型生成绘制指令，valo 渲染

链路：大模型生成 `scene.json`（36 条绘制指令：rect / roundRect / circle / path / text）
→ 解释器翻译成 valo DisplayList → WebGPU 渲染（Impeller 路线）。

- 在线看：https://bindy.github.io/valo-dsl-demo/ （需要 WebGPU，桌面 Chrome 最佳；页面带 1→1.35 倍缩放动画）
- `?preview` 参数：同一份指令用 Canvas2D 渲染作对照
- `shot-dsl-preview.png`：Canvas2D 对照图

本地实测（云端虚拟机 SwiftShader 软件渲染，无真 GPU，valo 上屏截图为白、视觉未验证）：
DL 构建 55.7ms（含中文整形），36 draws / 64 drawCalls，缩放动画 90 帧平均 CPU 2.75ms/帧。
真 GPU 效果请在自己机器上打开在线版看。

- 纳斯达克海报版（259 条指令）：https://bindy.github.io/valo-dsl-demo/nasdaq.html
