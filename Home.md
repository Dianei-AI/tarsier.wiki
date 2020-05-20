### DICOM Viewer Component Properties

| Name           | Description                            |  Type  | Required | Default Value     |
| :------------: | -------------------------------------- | :----: | :------: | :---------------: |
|    imageId     | url address of each dcm file           | Array  |   true   |        []         |
| roiBorderColor |                                        | String |    no    |       'red'       |
|  dicomSource   | dcm file location                      | String |    no    |      'local'      |
|     token      | access token for remote image fetching | String |    no    |                   |
|    fileList    | local uploaded dcm file list           | Array  |    no    |        []         |
|   noduleList   | detected lesion list                   | Array  |    no    |        []         |
| lesionsByIndex |                                        | Object |    no    |        {}         |
|   leftMouse    | current using imaging tool             | String |    no    |      'Wwwc'       |
|    imgSort     | imaging scan order                     | String |    no    |       'top'       |
|     tools      | pre-configured tools                   | Array  |    no    | [   'LengthTool'] |

### Cornerstone Usage

```
	this.tools.forEach((val) => {
				cornerstoneTools.addTool(cornerstoneTools[val]);
			});
			cornerstoneTools.setToolActive(this.leftMouse, { mouseButtonMask: 1 });
```

tools是所有的工具库，在dicomViewer中默认值为'LengthTool','MagnifyTool','EllipticalRoiTool','RectangleRoiTool','FreehandMouseTool','EraserTool','ZoomMouseWheelTool','PanTool','WwwcTool'。接着对要用到的工具对this.leftMouse传值，然后激活，这个工具可以使用，以下是一些常用的工具：

|      工具名称      |           说明           | 操作方式                                                     | 设备       |
| :----------------: | :----------------------: | ------------------------------------------------------------ | ---------- |
| ZoomTouchPinchTool |    移动端2指缩放操作     | 两指距离变远，视图放大。两指距离变近，视图缩小。             | 移动端     |
|     LengthTool     |         测量工具         | 点击屏幕表示测量顶点，第二次点击表示测量的末端，显示长度     | 移动端和PC |
|    MagnifyTool     |          放大镜          | 点击屏幕，类似区域放大镜效果                                 | 移动端和PC |
| EllipticalRoiTool  |         椭圆工具         | 点击屏幕，上下左右滑动控制椭圆大小形状，二次点击时测量结束，显示椭圆面试多少mm² | 移动端和PC |
|  RectangleRoiTool  |      正方形测量工具      | 同上（这里是正方形）                                         | 移动端和PC |
| FreehandMouseTool  |  手动画图形显示多少mm²   | 点击屏幕并开始拖动，自定义形状，直到闭合，显示区域大小       | 移动端和PC |
|     EraserTool     |        橡皮檫功能        |                                                              | 移动端和PC |
| ZoomMouseWheelTool |      Pc端的影像缩放      | Pc端按住CTRL+鼠标滚轮滑动                                    | PC         |
|      PanTool       | 影像在canvas左右上下移动 | 移动端手指移动，PC鼠标拖动                                   | 移动端和PC |
|      WwwcTool      |    控制窗宽和窗位的值    | 鼠标获得手机左右或者上下拖动                                 | 移动端和PC |

