#esp32的WIFI开发 

## 📌 第三步：配置 Wi-Fi 连接信息

在你项目的根目录下执行以下命令，打开图形化配置界面：

`idf.py menuconfig`

### 📂 菜单路径：


`Example Configuration  --->     (Your_SSID) WiFi SSID     (Your_PASSWORD) WiFi Password`

### ✍️ 操作步骤：

1. 使用方向键移动光标到 `Example Configuration`，按回车进入。
    
2. 修改以下两项内容：
    
    - **WiFi SSID**：输入你家路由器的名称（建议英文）。
        
    - **WiFi Password**：输入对应的 Wi-Fi 密码。
        
3. 按 `Esc` 返回上级菜单。
    
4. 使用快捷键 `S` 或选择 `Save` 保存配置。
    
5. 再次按 `Esc` 选择 `Exit` 退出配置界面。
    

> ⚠️ 注意事项：
> 
> - SSID 和密码 **必须一致并区分大小写**
>     
> - ESP32 仅支持 **2.4GHz Wi-Fi**，5G Wi-Fi 无法连接
>     
> - 避免使用中文或特殊字符作为 SSID/密码，可能导致连接失败
>