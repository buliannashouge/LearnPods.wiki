# ** iOS工程中引入 CocoaPods**

##  第一步：打开终端
##  第二步：cd 工程根目录  进入工程文件夹
### 这里的工程目录就是*.xcodeproj文件将要所在的地方。（可以输入cd和空格后把工程文件夹直接拖到终端里，路径自己就出来了，回车就能直接进入 对应目录。）
##  第三步：执行指令：pod init
### 指令执行成功后，会自动生成一个Podfile文本文件，可以直接打开该文件进行编辑。
### 文件中添加需要的第三方。如： pod 'AFNetworking'  。

`target 'LearnJoinPods' do`
  
  `pod 'AFNetworking'`
  `pod 'SDWebImage'`
  `pod 'MJRefresh'`

  `target 'LearnJoinPodsTests' do`
    `inherit! :search_paths`
    `# Pods for testing`
  `end`

  `target 'LearnJoinPodsUITests' do`
    `inherit! :search_paths`
    `# Pods for testing`
  `end`

`end`

##  第四步：在终端中执行命令：pod install
### 等待终端下载podfile中添加的第三方（因为要把第三方下载到目录中，过程会比较久，耐心等待）
###  执行成功后项目文件夹中多了好多pods的文件。其中有个白色的*xcworkspace文件，这个文件就是新的项目启动文件，代替原来蓝色的*xcodeproj文件。

 ## 其他：
### 1.使用CocoaPods之后以后记得打开项目要打开那个白色的*xcworkspace文件。
###  2.如果项目中导入头文件时候找不到的话，需要设置一下路径
###  选择工程Target -> Build Settings -> 搜索header,找到"User Header Search Paths" -> 新增一个值"$(PODS_ROOT)",并且选择”recursive”，这样Xcode就会在项目目录中递归搜索文件且会自动找到Pods文件,头文件自动补齐功能马上就好使了。
