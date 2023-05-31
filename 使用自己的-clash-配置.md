1. 准备好自己的 clash config 文件
2. 是上传到实例中 clash 目录下替换掉原本的 config.yaml 文件，记得保持同名还是得叫 config.yaml
![Screenshot_20230531-231815](https://github.com/tzwm/autodl-sd-webui/assets/828837/53efe505-3b33-476e-84fc-d40c56fe5097)
![Screenshot_20230531-231821](https://github.com/tzwm/autodl-sd-webui/assets/828837/c116fd27-b60c-4694-927f-a25398a64458)
3. 在工具箱中点击重启 clash 的那个格子，然后在上面工具栏点击执行
![Screenshot_20230531-231909](https://github.com/tzwm/autodl-sd-webui/assets/828837/82fd5130-117b-4001-a957-f536e3c78170)
4. 执行完上面的步骤，重启下 webui 后，webui 本身就会走你的 clash 配置了
5. 如果想要在服务器上通过自己的 clash 配置直接下载 civitai 模型。可以在工具箱里添加一格，写上
```
!export http_proxy=127.0.0.1 https_proxy=127.0.0.1 && aria2c https://civitai.com/api/download/models/85891 
```
链接是你要下载的模型链接，记得是下载地址不是模型的页面地址。下载后再挪到对应目录就行。
