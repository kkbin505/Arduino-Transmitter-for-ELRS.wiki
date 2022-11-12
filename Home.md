Welcome to the Arduino-Transmitter-for-ELRS wiki!
欢迎来到SimpleTX百科

SimpleTX是一个极简的开源DIY遥控系统，使用最常用的单片机Arduino NANO,可以方便制作一个自己的遥控器，支持最新的ExpressLRS系统，支持8通道，提供上千米的遥控距离，整个系统成本不到百元。

我为什么要做这个系统：
一直以来，我使用地平线DX8玩穿越机，DSMX协议遥控距离有限，容易失控。直到ExpressLRS横空出世，让平民有了一个远距离遥控的选择，可惜地平线DX8不支持ELRS，地平线支持该协议的新控价格在3000以上，让我有了换控的想法。
平时使用DX8，体积庞大，不便于携带，所以希望换一个小控，TBS Tango2进入了我的视野，最大的问题仍然是价格。最后买了T-Lite，使用一个月后发现不适合我的手感，二手卖掉了。
在翻阅ExpressLRS的资料偶然发现有两个DIY遥控器不错，作者提供了PCB，打印外壳，BOM等信息，完全能够DIY一个ExpressLRS的遥控器。在这两个项目启发下我想能不能自己DIY一个ExpressLRS遥控器。
我过去曾经做过一个项目，用arduino nano制作了一个用nrf24的的四通道遥控器，代码非常精简，于是想在这个项目基础上扩展成支持ExpressLRS遥控器。



![微信图片_20220213205906](https://user-images.githubusercontent.com/43392862/153756463-16c5e99b-b1b6-4f23-9fea-cefb4bb9df04.jpg)

# 功能:
- 支持 ExpressLRS 2.4G 外置高频头
- 4 模拟通道+4数字通道
- 没有屏幕，没有UI,开机即用


以下是介绍视频：
https://www.bilibili.com/video/BV1L341177