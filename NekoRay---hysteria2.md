> 5 分钟上手教程

1. 下载最新版 [NekoRay 客户端](https://github.com/MatsuriDayo/nekoray/releases/tag/3.19)，支持 Win 和 Linux

2. 处理 NekoRay 基础环境（以默认的 XRay 界面为例）

    NekoRay「首选项 -- 基本设置 -- 通用」，勾选HTTP监听端口后面的 「启用」

     <img width="40%" src="https://github.com/QIN2DIM/hy2/assets/62018067/e279eeca-8a19-4fec-9d53-8e06b3264fe4"/>
    
3. 添加 hysteria2 自定义核心

   1. 下载符合你操作系统的 [hysteria2 核心](https://github.com/apernet/hysteria/releases/tag/app%2Fv2.0.0)，如果你不知道如何选择，请看[这篇文档](https://hysteria.network/zh/docs/getting-started/Installation/)

   2.  NekoRay「 首选项 -- 打开配置目录」将下载的核心拖进去

       ![image](https://github.com/QIN2DIM/hy2/assets/62018067/8d345318-2c3d-4d18-ab7f-0efaf9443a4a)


   3. NekoRay「首选项 -- 基本设置 -- 其他核心」点击「添加」，选择你刚拖进来的可执行文件，命名为 `hysteria2`
      
      此处命名可随意设置，但你需要知道自己写了什么，因为接下来会用到
       
      <img width="40%" src = "https://github.com/QIN2DIM/hy2/assets/62018067/2ae66bfe-bb75-4e2a-a128-6ee0aca97183" />



4. 添加 hysteria2 自定义配置

   1. 运行脚本获取到打印出来的「NekoRay 自定义客户端配置」

        你可以运行 `heyhy check` 重新打印客户端配置

   2. NekoRay「服务器 -- 手动输入配置」，「通用 -- 类型」选择「自定义（其他核心）」
       
      其中需要填写的字段与脚本输出的内容一一对应，复制并填写，保存设置
    
       <img width="75%" src="https://github.com/QIN2DIM/hy2/assets/62018067/d086d0ac-0514-4b17-8627-504743880e8e"/>

5. 启动系统代理

   选中刚添加的 item，打开系统代理。检查网络状态，开始排查错误。