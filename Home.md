### DICOM Viewer 组件属性

| 名称           | 描述                            |  类型  | 是否必需 | 默认值     |
| :------------: | -------------------------------------- | :----: | :------: | :---------------: |
|    imageId     | 拼接好的 DCM 文件地址           | Array  |   true   |        []         |
| roiBorderColor |                                        | String |    no    |       'red'       |
|  dicomSource   | DCM 文件来源                      | String |    no    |      'local'      |
|     token      |  | String |    no    |                   |
|    fileList    | 本地上传 DCM 文件列表           | Array  |    no    |        []         |
|   noduleList   | 检出结节列表                   | Array  |    no    |        []         |
| lesionsByIndex |                                        | Object |    no    |        {}         |
|   leftMouse    | 当前使用工具             | String |    no    |      'Wwwc'       |
|    imgSort     | 影像扫描顺序                     | String |    no    |       'top'       |
|     tools      | 阅片工具箱                   | Array  |    no    |   ['LengthTool']  |

### Cornerstone 使用说明

```
this.tools.forEach((val) => {
    cornerstoneTools.addTool(cornerstoneTools[val]);
});
cornerstoneTools.setToolActive(this.leftMouse, { mouseButtonMask: 1 });
```

属性 tools 用来配置阅片工具库，在 DicomViewer 中默认值包含有 LengthTool、MagnifyTool、EllipticalRoiTool、RectangleRoiTool、FreehandMouseTool、EraserTool、ZoomMouseWheelTool、PanTool、WwwcTool。通过对需要使用的工具进行 this.leftMouse 传值并激活就可正常使用，以下是一些常用的工具：

|      工具名称       |           说明           | 操作方式                                                     | 设备       |
| :----------------: | :----------------------: | ------------------------------------------------------------ | ---------- |
| ZoomTouchPinchTool |    移动端两指缩放操作     | 两指距离变远，视图放大。两指距离变近，视图缩小。             | 移动端     |
|     LengthTool     |         测量工具         | 点击屏幕表示测量顶点，第二次点击表示测量的末端，显示长度     | 移动端和PC |
|    MagnifyTool     |          放大镜          | 点击屏幕，类似区域放大镜效果                                 | 移动端和PC |
| EllipticalRoiTool  |         椭圆工具         | 点击屏幕，上下左右滑动控制椭圆大小形状，二次点击时测量结束，显示椭圆面试多少mm² | 移动端和PC |
|  RectangleRoiTool  |      正方形测量工具      | 同上（这里是正方形）                                         | 移动端和PC |
| FreehandMouseTool  |  手动画图形显示多少mm²   | 点击屏幕并开始拖动，自定义形状，直到闭合，显示区域大小       | 移动端和PC |
|     EraserTool     |        橡皮檫功能        |                                                              | 移动端和PC |
| ZoomMouseWheelTool |      Pc端的影像缩放      | Pc端按住CTRL+鼠标滚轮滑动                                    | PC         |
|      PanTool       | 影像在canvas左右上下移动 | 移动端手指移动，PC鼠标拖动                                   | 移动端和PC |
|      WwwcTool      |    控制窗宽和窗位的值    | 鼠标获得手机左右或者上下拖动                                 | 移动端和PC |

