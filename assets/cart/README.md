# 图书馆书车和三本书 · Isaac Sim

解压整包后，在 Isaac Sim 使用 File → Open 打开 Library_Cart_and_3_Books.usda。保留同目录的独立 USD 和 textures 子目录。Overview 为预置视角。车和书分别位于 /World/Cart 和 /World/Books 下。

- 车为三层钢板、两端开孔把手、四个万向轮的几何模型。长 × 宽 × 含把手高为 **77 × 43 × 107 cm**。上层板顶 85 cm、车板沿长度方向 72 cm、把手横梁截面 2.5 cm、轮径 10 cm。
- 模型单位是米，Z 向上。车体和轮组为固定碰撞几何，三本书各有独立刚体与盒碰撞体。书的质量为模拟初始值，滚轮转向和滚动未建关节。
- 按确认选择自上而下深色、黄色、蓝色三本。书脊和蓝色漆面取自原始录制。下两层高度、书尺寸与位姿来自深度和图像拟合。被遮挡的封面、页块与轮组细节为近似。书厚约 1.7、2.1、1.9 cm（自上而下）。
- validation.json 记录 OpenUSD 重开、真实包围盒、资产引用、贴图和物理 schema 验证。Preview.png 由已交付的 USD 生成。本机未验证 Isaac Sim 的实际 PhysX 播放。
- reconstruction.json 保留原始文件身份、坐标校准和书脊来源帧。原采集文件完整保存在原路径。
