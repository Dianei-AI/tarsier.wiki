# ai-dicom-viewer移动端 2020/5/11

## 项目说明

为了方便使用cornerstone库和提高不同项目项目中的cornerstone组件维护效率，由Nero封装的的公司常用cornerstone库，目前已上传至npm组件库。这篇文档主要对该组件库一些细节和使用。



### 样式部分

技术栈：flexable.js  + postcss

vue-cli3.0+详细使用方式：https://www.jianshu.com/p/272f7228d892

主要采用rem布局，UI设计是使用的iPone6的，（iphone6: 375px*667px  实际像素：750px*1334px），通过引入flexible.js改变不同尺寸html根元素的fontSize,
为了方便计算不想手动把px转为rem，引入postcss-px2rem, 在项目中只要写px，编译会自动转化（1rem=75px），如在设计图上有一个75px的物体 即（width：75px），编译完显示（width：1rem）

### diacomView组件传值介绍

|      属性      | 说明                     |  类型  | required |      默认值       |
| :------------: | ------------------------ | :----: | :------: | :---------------: |
| roiBorderColor |                          | String |    no    |       'red'       |
|  rangeOfWWWl   |                          | Object |    no    |       ww,wl       |
|  dicomSource   | 判断本地文件还是网上加载 | String |    no    |      'local'      |
|     token      | token                    | String |    no    |         -         |
|    imageId     | 每张图片拼接的url        | Array  |   true   |        []         |
|   baseNames    | 所有影片命名             | Array  |   true   |        []         |
|    fileList    | 本地文件的信息           | Array  |    no    |        []         |
|   noduleList   | 节结的信息               | Array  |    no    |        []         |
| lesionsByIndex |                          | Object |    no    |        {}         |
|   leftMouse    | 使用的工具               | String |    no    |      'Wwwc'       |
|    imgSort     | 影片扫描的顺序           | String |    no    |       'top'       |
|     tools      | 全部工具                 | Array  |    no    | [   'LengthTool'] |

### cornerstone工具介绍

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

通过调研发现移动端Hammer.js 对手势操作监控很好用，具体操作请百度。

#### 开发

`npm run serve`启用本地开发环境，比如启动是在 8888 端口时