#php  
ubuntu环境下：

## 1.安装php

```
sudo apt update
sudo apt install php php-cli php-mysql php-curl php-xml php-mbstring -y

```


## 2.安装web服务器




解释一下包的作用：

## 1️⃣ `php`

- **功能**：安装 PHP 核心解释器及基础环境
    
- **作用**：
    
    - 提供 `php` 命令行运行环境
        
    - 支持运行 PHP 脚本
        
- **注意**：不包含额外功能模块（如数据库、HTTP 请求处理等），只是基础核心。
    

---

## 2️⃣ `php-cli`

- **功能**：Command Line Interface（命令行接口）
    
- **作用**：
    
    - 允许你在终端运行 PHP 脚本，例如：
        
        `php script.php`
        
    - 适合写命令行工具、脚本任务、测试代码
        
- **区别**：`php` 包可能包含核心库，而 `php-cli` 专门提供命令行支持。
    

---

## 3️⃣ `php-mysql`

- **功能**：MySQL 数据库驱动扩展
    
- **作用**：
    
    - PHP 能连接 MySQL 或 MariaDB 数据库
        
    - 支持常用函数/接口：
        
        - `mysqli_*`
            
        - `PDO`（PHP Data Objects）
            
- **使用场景**：Web 项目常用数据库交互。
    

---

## 4️⃣ `php-curl`

- **功能**：CURL 扩展
    
- **作用**：
    
    - PHP 可以发起 **HTTP/HTTPS 请求**，支持 GET/POST、Cookie、证书等
        
    - 常用于调用第三方 API 或抓取网页
        
- **示例**：
    
    `$ch = curl_init("https://example.com"); curl_setopt($ch, CURLOPT_RETURNTRANSFER, true); $data = curl_exec($ch); curl_close($ch);`
    

---

## 5️⃣ `php-xml`

- **功能**：XML 处理扩展
    
- **作用**：
    
    - 支持解析、生成 XML 数据
        
    - 支持 DOM、SimpleXML、XMLReader/Writer 等
        
- **使用场景**：
    
    - 读取 RSS、SOAP、配置文件等
        

---

## 6️⃣ `php-mbstring`

- **功能**：多字节字符串处理扩展（Multi-Byte String）
    
- **作用**：
    
    - 支持 UTF-8、GBK 等多字节字符操作
        
    - 提供函数如 `mb_strlen`, `mb_substr`
        
- **重要性**：对中文、日文等多字节语言项目必装，否则字符串截取、长度计算可能出错
    

---

### ✅ 总结

- `php`：PHP 核心
    
- `php-cli`：命令行运行
    
- `php-mysql`：数据库连接
    
- `php-curl`：HTTP 请求
    
- `php-xml`：XML 处理
    
- `php-mbstring`：多字节字符处理
    

💡 一般 Web 项目只要这几个包就够用了，其他功能（如 Redis、GD 图形处理）可以按需安装对应扩展。

__php-mbstring php-xml php-curl php-mysql__ 其实就类似python的包和c的库

| PHP 扩展       | Python 包                  | C 库/头文件        | 功能          |
| ------------ | ------------------------- | -------------- | ----------- |
| php-mbstring | `str`/`codecs`            | 内部 C 实现        | 多字节字符处理     |
| php-xml      | `xml.etree` / `lxml`      | libxml         | XML 解析与生成   |
| php-curl     | `requests`                | libcurl        | HTTP 请求     |
| php-mysql    | `pymysql` / `mysqlclient` | libmysqlclient | MySQL 数据库访问 |
|              |                           |                |             |


## ==为什么要安装php-cli？==
## 1️⃣ PHP 核心包 `php`

- 安装 `php` 后，系统里会有 PHP 解释器，但**主要是给 Web 服务器用的**。
    
- 也就是当你访问 Apache 或 Nginx 上的 PHP 文件时，服务器会调用 PHP 解释器执行脚本。
    
- 核心包通常包含：
    
    - PHP 核心功能
        
    - 常用扩展（可能很少）
        
    - Web SAPI（Server API），比如 `apache2handler` 或 `fpm` 模式
        

> 注意：某些 Linux 发行版的 `php` 包本身可能包含 CLI，但有些则需要单独安装 `php-cli`。

---

## 2️⃣ PHP CLI (`php-cli`)

- **CLI = Command Line Interface**，命令行模式运行 PHP 脚本
    
- 作用：
    
    - 在终端执行 PHP 脚本：
        
        `php script.php`
        
    - 用于写 **命令行工具、定时任务（cron job）、脚本测试**
        
    - 与 Web 服务器无关，不依赖 Apache/Nginx
        
- 提供的 SAPI 是 `cli`，而不是 `fpm` 或 `apache2handler`
    

---

## 3️⃣ 为什么要单独安装 `php-cli`

- 有些 Linux 发行版（如 Debian/Ubuntu）：
    
    - `php` 默认只安装 Web SAPI，不包含 CLI
        
    - 安装 `php-cli` 后才可以在终端直接运行 `php` 命令
        
- 好处：
    
    - 可以独立调试 PHP 脚本，不必通过 Web 浏览器
        
    - 支持命令行参数、标准输入输出、shell 脚本调用
        
    - 可以运行 cron 定时任务、后台脚本、数据处理脚本
        

---

## 4️⃣ 总结对比

|特性|php（核心）|php-cli|
|---|---|---|
|运行方式|Web 服务器调用|命令行/终端|
|SAPI 类型|fpm/apache2handler|cli|
|用途|Web 项目|命令行工具、脚本|
|是否依赖服务器|是|否|

就是php解释器没有php cli无法通过命令行拉起呗


