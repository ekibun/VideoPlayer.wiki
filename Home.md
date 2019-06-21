这是我写的[Bangumi客户端](https://bgm.tv/group/topic/346386)的一个视频播放器扩展

其中播放线路可以根据自定义js脚本进行搜索添加，也可以从文件中读取视频播放。

## 从文件读取

当选择“链接“为接口模板时，线路 `id` 为对应的资源文件，可以是本地文件也可以是网络资源。

此外，为了对应集数变化，使用 `{{ep}}` 标记将自动填入集数信息，其中 `ep` 可换成 `DecimalFormat` 模板。

例如，手机中存在一系列视频文件，其集数信息可以用数字表示：
> 
 /storage/emulated/0/Download/[LKSUB][Hitoribocchi no Marumaru Seikatsu][**01**][720P]_x264.mp4
> 
 /storage/emulated/0/Download/[LKSUB][Hitoribocchi no Marumaru Seikatsu][**02**][720P]_x264.mp4
> 
...

则将 `id` 写为：
> 
/storage/emulated/0/Download/[LKSUB][Hitoribocchi no Marumaru Seikatsu][**{{00}}**][720P]_x264.mp4

程序将根据剧集编号自动读取对应集数。

## JavaScript脚本

可以通过编写js脚本的形式自定义接口模板，实现以下5个函数

* 搜索 `(key: string): LineInfo[]` 

* 获取剧集信息 `(line: LineInfo, episode: VideoEpisode): VideoInfo` 

* 获取视频信息 `(video: VideoInfo): VideoRequest` 

* 获取弹幕信息 `(video: VideoInfo): any` 

* 获取弹幕 `(video: VideoInfo, key: string, pos: number): DanmakuInfo[]` 

以上所有函数均为可选，若 `搜索` 代码为空则不会出现在搜索列表里，若 `获取弹幕` 代码为空则加载弹幕不可选。

此外，程序额外封装了一些Java函数以便于脚本调用：

* http.get `(url: string, header: { [key:string]: string }): HttpResponse` 

* http.post `(url: string, header: { [key:string]: string }, body: { [key:string]: string }): HttpResponse` 

* http.post `(url: string, header: { [key:string]: string }, body: string, me mimetype: string): HttpResponse` 

* http.inflate  `(bytes: Byte[], encoding: string): string` 

最后是一些类型定义：
 ```
type LineInfo = {
    site: string, 
    id: string,
    offset: number,
    title: string,
    loadDanmaku: bool
}
type VideoInfo = {
    site: string,
    id:string,
    url: string
}
type VideoRequest = {
    url: string,
    header: { [key:string]: string },
    overrideExtension?: string
}
type DanmakuInfo = {
    time: number,
    type: number,
    textSize: number,
    color: number,
    content: string,
    timeStamp: number
}
 ```