# 平安夜小屋

一个 3D 的平安夜互动小游戏。打开 `index.html` 就能玩，每位访客的彩蛋组合都不同。

三个场景：温暖的家（`#home`）、八音盒圣诞市集（`#market`）、北欧港口雪镇（`#town`）。不带后缀时按访客编号随机分配。

- 3D 渲染：three.js r128（MIT）
- 字体：站酷快乐体 ZCOOL KuaiLe（SIL OFL 1.1，见 FONT-LICENSE.txt），只嵌入了用到的字
- 猫的呼噜声：来自 Moodist 项目收录的录音（CC0 / Pixabay 许可）
- 圣诞头像的抠图与人脸定位：MediaPipe Selfie Segmentation / Face Detection 模型权重（Google，Apache License 2.0，https://www.apache.org/licenses/LICENSE-2.0 ），已改写为纯 JS 推理；照片只在本机处理，不上传
