海康相机首次打开时直接进入曝光与增益调整模式，按 Q 或通过窗口内的退出滑条结束预览。海康相机的手动曝光范围限制为 1000–700000 μs，整数增益范围限制为 0–24。以上均为代码设置的限值，实际取值还可能受到设备自身限制。迈德威视相机首次预览时可通过 T 进入调整模式。设备参数文件与 ROS 相机标定 YAML 文件分别加载。海康相机首次调整完成后，程序会尝试保存设备参数。

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/44b26a17-2a6a-40a0-954b-a28d3f7eda7a"
    alt="Coordinate Transformation and Pixel Mapping Diagram"
    width="650"
  />
</p>

EnemyType=0表示敌红、己蓝，选择when_enemy_red；EnemyType=1 表示敌蓝、己红，选择 when_enemy_blue。两组数组分别记录四个三维标定点的名称及顺序，程序按照对应数组的顺序依次提示用户点击。

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/1677a7e4-64bd-4790-a6c8-a2258f4dc2b9"
    alt="CoordinateSystem"
    width="350"
  />
</p>
<p align="center">
  <strong>预设场地四点 PnP 标定示意图</strong>
</p>

1. 在 PickPoints 窗口中，根据提示依次点击四个标定位置。ZOOM_WINDOW 用于显示局部放大图像，点击坐标通过 cornerSubPix() 进行亚像素级细化。

2. 每次点击后按普通键确认并继续，按 Z 撤销当前选点，按 Q 取消本次标定。标定过程中应保持相机与场地的相对位置固定。

3. 程序依次尝试 P3P、AP3P 和 EPnP 三种求解方法，并根据四个标定点的平均像素重投影误差选择最优解。终端会输出所选方法、重投影误差、旋转参数、平移参数以及相机在赛场坐标系中的位置。

4. 使用额外的已知位置检查投影结果与地图朝向。标定求得的位姿保存在当前 MapMapping 对象中，仅在本次运行期间有效，下一次启动时需要重新标定。

