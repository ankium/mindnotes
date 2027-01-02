
# 第1章 简介 Introduction

## 1.1 ASP.NET Core 简介

### 1.1.1 什么是 ASP.NET Core

ASP.NET Core 是微软推出的跨平台、高性能、开源的 Web 应用开发框架，可运行在 Windows、Linux、macOS 上，用于构建现代化的 Web 应用、API、微服务、物联网应用及移动后端。它支持云原生部署，具备模块化、轻量化的 HTTP 请求管道，并内置依赖注入、配置管理和安全机制。

### 1.1.2 ASP.NET Core 有什么功能

*   轻型和模块化 HTTP 请求管道。
*   Kestrel： 高性能 和跨平台 HTTP 服务器。
*   集成依赖项注入。
*   基于环境的配置。
*   丰富的日志记录、跟踪和运行时指标。
*   Blazor：使用 C# 创建丰富的交互式 Web UI 组件- 无需 JavaScript。
*   与常用的客户端框架和库无缝集成，包括 Angular、 React、 Vue 和 Bootstrap。
*   最小 API：通过流畅地声明 API 路由和终结点，使用最少的代码和配置生成快速 Web API。
*   SignalR：添加实时 Web 功能。
*   gRPC：高性能远程过程调用（RPC）服务。
*   安全性：用于 身份验证、 授权和 数据保护的内置安全功能。
*   测试：轻松创建单元和集成测试。
*   工具：使用 Visual Studio 和 Visual Studio Code 最大限度地提高开发效率。

### 1.1.3 ASP.NET Core 有什么特性

*   跨平台与开源：可在多操作系统上开发与部署，社区驱动更新。

*   高性能：内置 Kestrel 高性能服务器，性能在 Web 框架中名列前茅。

*   统一开发模型：MVC、Razor Pages、Blazor、Web API 融合。

*   内置安全：支持身份验证、授权、数据保护。

*   云就绪：支持容器化、微服务架构及云平台部署。

### 1.1.4 ASP.NET Core 的组成部分

*   ASP.NET Core MVC
*   ASP.NET Core Web API
*   ASP.NET Core Razor Pages
*   ASP.NET Core Blazor

### 1.1.5 学习 ASP.NET Core 的前置技能

*   C#：Classes 类、Interfaces 接口、Inheritance 继承、async/await 异步、Extension Methods 扩展方法、LINQ、Lambda表达式
*   HTML、CSS、JavaScript、jQuery等前端开发的中级知识
*   数据库：基础SQL操作

## 1.2 为何选择 ASP.NET Core

### 1.2.1 ASP.NET Core 有哪些优势

| 特性/维度 | ASP.NET Core                            | ASP.NET MVC                  | ASP.NET WebForms             |
| ----- | --------------------------------------- | ---------------------------- | ---------------------------- |
| 诞生年份  | 2016                                    | 2009                         | 2002                         |
| 平台支持  | 跨平台（Windows、Linux、macOS）                | 仅 Windows（依赖 .NET Framework） | 仅 Windows（依赖 .NET Framework） |
| 开源状态  | 完全开源（GitHub）                            | 部分开源（底层仍依赖闭源 .NET Framework） | 闭源                           |
| 性能    | 高性能，模块化设计，轻量级中间件管道                      | 性能中等，受限于 .NET Framework      | 性能较低，视图状态（ViewState）开销大      |
| 架构模式  | 支持 MVC、Razor Pages、Web API、Blazor 等多种模式 | 严格遵循 MVC 模式                  | 事件驱动模型，类似 WinForms           |
| 依赖注入  | 内置原生支持                                  | 需第三方库（如 Unity、Autofac）       | 不支持（需手动实现或第三方库）              |
| 中间件管道 | 灵活可配置的中间件管道                             | 基于 HTTP 模块和处理程序（较固定）         | 基于页面生命周期和控件树（复杂且不灵活）         |
| 前端控制  | 完全控制 HTML/CSS/JS，无隐藏状态                  | 完全控制前端输出                     | 自动生成大量隐藏字段（ViewState），前端控制弱  |
| 测试支持  | 高度可测试，天然支持单元测试和集成测试                     | 支持单元测试（控制器可独立测试）             | 难以测试（强耦合页面生命周期和控件）           |
| 部署方式  | 可自托管（Kestrel）、IIS、Nginx、Docker 等        | 仅支持 IIS 托管                   | 仅支持 IIS 托管                   |
| 版本迭代  | 持续更新（每年大版本），长期支持（LTS）                   | 已停止新功能开发（仅安全维护）              | 已淘汰，不再推荐用于新项目                |
| 云原生支持 | 原生支持容器化、微服务、配置系统、日志等                    | 有限支持                         | 不支持                          |
| 学习曲线  | 中等（需理解现代 Web 理念）                        | 中等（熟悉 MVC 即可）                | 低（适合传统桌面开发者）                 |
| 适用场景  | 新项目、微服务、高并发、跨平台部署                       | 维护旧项目、企业内部系统                 | 遗留系统维护（不推荐新项目使用）             |

### 1.2.2 总结

*   新项目首选 ASP.NET Core：具备最佳性能、跨平台能力、现代化架构和长期支持。
*   ASP.NET MVC：适用于维护基于 .NET Framework 的现有项目，但不建议用于新开发。
*   ASP.NET WebForms：已过时，技术债务高，仅用于极个别遗留系统维护。

> 微软官方已明确将发展重心全面转向 ASP.NET Core，并推荐使用 Blazor、Razor Pages 或 Minimal API 等现代开发模式构建新一代 Web 应用。

# 第2章 准备开始 Getting Started

## 2.1 开发环境设置（前置软件和SDK）

*   [.NET SDK 10](https://dotnet.microsoft.com/zh-cn/)

*   开发工具：
    *   [Visual Studio](https://visualstudio.microsoft.com/) 或者 [Visual Studio Code](https://code.visualstudio.com/) 或者 [Jetbrains Rider](https://www.jetbrains.com.cn/rider/)
    *   数据库：[SQL Server](https://www.microsoft.com/zh-cn/sql-server/sql-server-downloads)
    *   API测试管理工具：[Postman](https://www.postman.com/) 或者 [Hoppscotch](https://hoppscotch.com/)

> Windows 平台下安装 Visual Studio 并选择相应开发组件后会自动安装.NET运行时，Mac 和 Linux 平台需要安装 .NET SDK。

## 2.2 创建第一个 ASP.NET Core 应用

### 2.2.1 命令行创建项目

```powershell
 dotnet new web --no-https true --use-program-main true --language C# --framework net8.0 -n MP001 -o ./
```

### 2.2.2 图形GUI创建项目（略）

## 2.3 Kestrel 和其他服务器软件

### 2.3.1 应用服务器

Kestrel：Kestrel是ASP.NET Core应用程序的默认跨平台HTTP服务器，它充当开发服务器，也作为能接收真实互联网请求的实际应用服务器。

### 2.3.2 反向代理服务器

*   IIS
*   Nginx
*   Apache

### 2.3.3 Kestrel应用服务器和反向代理服务器的组合方案

![2026-03-26-09-20-12](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-26-09-20-12.svg)

## 2.4 启动文件设置

顾名思义，launchSettings.json是一个在应用启动时自动来加载的配置文件，该配置文件可以采用不同的设置启动应用程序。下面使用Visual Studio 2026 在ASP.NET Core 10 环境下自动创建的launchSettings.json文件的全部内容。

### 2.4.1 launchSettings.json默认配置概览

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5014",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "https": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "https://localhost:7017;http://localhost:5014",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}

```

> **在 .NET 8+ 开始，Visual Studio 与 CLI 默认不再自动为新项目添加 iisExpress 配置项，原因如下：**
>
> | 原因                           | 说明                                                                |
> | ---------------------------- | ----------------------------------------------------------------- |
> | **Kestrel 作为默认开发服务器的能力大幅提升** | Kestrel 已经非常稳定，支持 HTTPS、调试、反向代理、热重载等，完全满足本地开发需求，无需依赖 IIS Express。 |
> | **IIS Express 在本地开发中使用率下降**  | 现代 ASP.NET Core 应用多用于云原生、Docker、微服务，IIS Express 部署意义不大。           |
> | **简化项目结构与配置管理**              | 保留冗余配置会增加心智负担，降低可维护性。                                             |
>
> **隐藏 IIS Express 是为了推动“统一开发体验”**
>
> ASP.NET Core 团队希望开发者：
>
> > 主要使用 Kestrel 进行开发调试；
> >
> > 通过 applicationUrl 指定端口；
> >
> > 仅在需要 IIS 集成部署（如 web.config、appCmd.exe、旧版 Windows Server）时才使用 IIS Express。
>
> 这有助于：
>
> > 减少对 Web Server 的依赖误解；
> >
> > 增强跨平台能力（IIS Express 仅 Windows 可运行）；

### 2.4.2 launchSettings.json配置详解

#### 2.4.2.1 JSON配置

在ASP.NET Core 8及以前的环境中，该配置文件默认添加了iisSettings和profiles两个节点，iisSettings节点提供IIS相关的配置，profiles节点定义了一系列不同场景的Profile。

```json
{
  "$schema": "http://json.schemastore.org/launchsettings.json",
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:5370",
      "sslPort": 0
    }
  },
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5148",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}

```

初始的launchSettings.json配置文件会默认创建两个Profile，一个被命名为“IIS Express”，另一个则使用应用名称命名（App）。每个Profile相当于定义了应用启动时采用的设置，包括应用启动的方式、环境变量和URL等，具体设置如下：

*   **commandName**:启动当前应用程序的命令类型，有效的选项包括IIS、IISExpress、Executable和Project，前3个选项分别表示采用IIS、IIXExpress和指定的可执行文件（.exe）来启动应用程序。如果使用"dotnet run"命令启动应用程序，则需要将对应Profile的commandName属性设置为Project。
*   **executablePath**：如果commandName属性的值被设置亩Executable，则需要利用executablePath属性设置启动可执行文件的路径（绝对路径或相对路径）。
*   **environmentVariables**：该属性用来设置环境变量。由于launchSettings.json配置文件只在开发环境中使用，所以默认会添加一个名为“ASPNETCORE\_ENVIRONMENT”的环境变量来表示当前部署环境的。
*   **commandLineArgs**：命令行参数，即传入main方法的参数列表。如果采用“顶级语句”特性，则对应ars变量。
*   **workingDirectory**：启动当前应用运行的工作目录。
*   **applicationUrl**：应用程序采用的URL列表，多个URL之间使用英文分号（;）分隔。
*   **launchBrowser**：一个布尔类型的开关，表示应用程序启动时是否自动启动浏览器。
*   **launchUrl**：如果launchBrowser属性的值被设置为True，则浏览器采用的初始化路径通过launchUrl属性进行设置。
*   **nativeDebugging**：是否启动本地代码调试（Native Code Debugging），默认值为False。
*   **externalUrlConfiguration**：如果该属性的值被设置为True，就意味着禁用本地配置，默认值为False。
*   **use64Bit**：如果commandName属性的值被设置为IIS Express，则use64Bit属性决定采用x64版本还是x86版本，默认值为False，这样ASP.NET Core应用默认采用x86版本的IIS Express。

#### 2.4.2.2 GUI配置

launchSettings.json配置文件中的所有设置仅仅针对开发环境，在产品（Production）环境下是不需要这个配置这个文件的，所以应用发布后生成的文件列表中也不包含该配置文件。该配置文件其实不需要手动编辑，当前项目属性对话框（右键点击项目 -> 选择“属性” -> 进入“调试”选项卡）中的“Debug”选项卡下的所有设置最终都会体现在该配置文件止。



### 2.4.3 launchSettings.json启动加载

#### 2.4.3.1 通过 Visual Studio 工具栏选择指定Profile启动项目

如果在launchSettings.json配置文件中设置了多个Profile，则它们会以图示的形式出现在Visual Studio的工具栏中。我们可以选择任意一个Profile来启动当前程序。如果在Profile中通过设置launchBrowser属性决定启动浏览器，则可以选择浏览器的类型。



#### 2.4.3.2 通过 Dotnet 命令选择指定Profile启动项目

如果我们通过执行“dotnet run”命令启动项目应用程序，则lanchSettings.json配置文件默认会被加载。我们可以通过命令行参数“--launch-profile”指定采用的Profile。如果没有对Profile做显式指定，则默认选择配置文件中的第一个“commandName”为“Project”的Profile。

```powershell
dotnet run --project MP001 --launch-profile http
```



如果在执行“dotnet run”命令时不希望加载launchSettings.json配置文件，则可以显式指定命令行参数“--no-launch-profile”。

```powershell
dotnet run --project MP001 --no-launch-profile
```



#### 2.4.3.3 在项目配置文件中排除launchSettings.json文件的生成

如果不需要生成这个launchSettings.json配置文件，则可以修改项目文件并按照如下方式添加一个名为“NoDefaultLaunchSettingsFile”的属性。


```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <NoDefaultLaunchSettingsFile>true</NoDefaultLaunchSettingsFile>
  </PropertyGroup>

</Project>

```

### 2.4.4 托管模型（项目启动时用的服务器）

在launchSettings还可以进行Kestrel和IIS以及IIS Express托管模型的配置。

<table>
    <tr>
        <th>CommandName</th><th>Asp.NetCoreHostingModel</th><th>Internal Web Server</th><th>External Web Server</th>
    </tr>
    <tr>
        <td>Project</td><td>Hosting Setting Ignored</td><td colspan="2">Only one web server is used - Kestrel</td>
    </tr>
    <tr>
        <td rowspan="2">IIS Express</td><td>InProcess</td><td colspan="2">Only one web server is used - IIS Express</td>
    </tr>
    <tr>
        <td>OutOfProcess</td><td>Kestrel</td><td>IIS Express</td>
    </tr>
    <tr>
        <td rowspan="2">IIS</td><td>InProcess</td><td colspan="2">Only one web server is used - IIS</td>
    </tr>
    <tr>
        <td>OutOfProcess</td><td>Kestrel</td><td>IIS</td>
    </tr>
</table>

# 第3章 初识 HTTP

## 3.1 HTTP 协议

HTTP（HyperText Transfer Protocol，超文本传输协议）是互联网上应用最广泛的协议之一，用于在客户端（如浏览器）和服务器之间传输超文本（如网页）。

HTTP 是万维网（WWW）的基础，支持网页浏览、文件下载、API 调用等应用场景。

## 3.2 HTTP 请求响应工作原理

![2026-03-26-09-21-18](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-26-09-21-18.svg)

### 3.2.1 原理简述

1.  **客户端发起请求**\
    用户在浏览器中输入网址（如 `https://example.com/api/users`），浏览器根据 URL 构造一条 **HTTP 请求**，包含：

    *   请求方法（如 `GET`、`POST`）
    *   请求头（如 `User-Agent`、`Content-Type`）
    *   可选请求体（如 JSON 数据）
2.  **建立 TCP 连接（可选 TCP/SSL）**

    *   客户端向服务器发起 TCP 连接请求。
    *   如果是 HTTPS，则通过 **TLS/SSL 握手** 加密通信，保障安全。
3.  **服务器接收请求并处理**

    *   Web 服务器（如 Nginx、Apache）或应用服务器（如 Kestrel、Tomcat）接收请求。
    *   根据请求路径（URL）、方法、头信息，定位到对应的服务逻辑（如 ASP.NET Core 控制器方法）。
    *   执行业务逻辑（如查询数据库、调用 API）。
4.  **服务器返回响应**\
    服务器构造一个 **HTTP 响应**，包含：

    *   状态码（如 `200 OK`、`404 Not Found`、`500 Internal Server Error`）
    *   响应头（如 `Content-Type`、`Cache-Control`）
    *   可选响应体（如 JSON 数据、HTML 页面）
5.  **客户端接收并处理响应**

    *   浏览器收到响应后：

        *   若是 HTML，解析并渲染页面；
        *   若是 JSON，通过 JavaScript 处理并更新页面；
        *   若是文件（如图片、PDF），下载或显示；
    *   根据响应头决定是否缓存、重定向或跳转。
6.  **连接关闭（或复用）**

    *   HTTP/1.1 默认 **Keep-Alive**，可复用连接；
    *   HTTP/2 支持多路复用，更高效；
    *   通信结束后，连接关闭或等待下一次请求。

### 3.2.2 生活类比

> *就像你去餐厅点餐：*
>
> *   ***你写菜单条**（客户端发请求）*
> *   ***服务员拿去厨房**（服务器接收）*
> *   ***厨师做菜**（服务器处理）*
> *   ***服务员端菜回来**（服务器返回响应）*
> *   ***你吃掉或退菜**（客户端处理结果）*

### 3.2.3 一句话总结

> 客户端发请求 → 服务器收请求 → 处理逻辑 → 返回响应 → 客户端接收处理 → 可能再次请求

## 3.3 HTTP 的关键特性

1.  **无状态协议**：

    *   每次请求都是独立的，服务器不会保存客户端的状态。
    *   通过 Cookie 或 Session 实现状态管理。
2.  **支持多种请求方法**：

    *   **GET**：获取资源。
    *   **POST**：提交数据。
    *   **PUT**：更新资源。
    *   **DELETE**：删除资源。
3.  **支持多种数据类型**：

    *   通过 `Content-Type` 头指定数据类型（如 `text/html`、`application/json`）。
4.  **缓存机制**：

    *   通过 `Cache-Control` 和 `ETag` 头实现缓存，提高性能。
5.  **可扩展性**：

    *   支持自定义请求头和响应头，扩展功能。

## 3.4 HTTP 响应

### 3.4.1 **HTTP 响应结构**

HTTP 响应由以下部分组成：

1.  **状态行**：包括协议版本（如 HTTP/1.1）、状态码（如 200）和状态消息（如 OK）。
2.  **响应头**：包含附加信息（如 `Content-Type`、`Content-Length`）。
3.  **响应体**：包含实际数据（如 HTML 内容）。

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1234

<html>...</html>
```

![2026-03-26-09-21-37](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-26-09-21-37.svg)

### 3.4.2 HTTP 响应状态码

#### 3.4.2.1 常见 HTTP 响应状态码汇总表（截至 HTTP/1.1）

| 状态码   | 状态描述                      | 含义说明                      | 典型使用场景                            | ASP.NET Core 对应 `HttpResponse.StatusCode` |
| ----- | ------------------------- | ------------------------- | --------------------------------- | ----------------------------------------- |
| `100` | Continue                  | 客户端应继续发送请求体（部分请求已接收）      | 用于分块上传前的预检                        | `100`                                     |
| `101` | Switching Protocols       | 服务器同意切换协议（如升级为 WebSocket） | WebSockets、SPDY                   | `101`                                     |
| `102` | Processing (RFC 2518)     | 服务器正在处理请求，响应可能延迟          | WebDAV 操作                         | `102`                                     |
| `200` | OK                        | 请求成功，响应体包含结果              | GET、PUT、POST 等成功操作                | `200`                                     |
| `201` | Created                   | 资源创建成功，响应中包含新资源位置         | 创建资源后返回 `Location` 头              | `201`                                     |
| `202` | Accepted                  | 请求已接受但尚未处理完成              | 异步任务、后台处理                         | `202`                                     |
| `204` | No Content                | 请求成功，但无响应体（无内容返回）         | 删除操作、清空缓存                         | `204`                                     |
| `206` | Partial Content           | 服务器成功执行了范围请求（如断点续传）       | 大文件下载、分块传输                        | `206`                                     |
| `301` | Moved Permanently         | 资源已永久移动到新 URL             | SEO 重定向、API 版本迁移                  | `301`                                     |
| `302` | Found (Moved Temporarily) | 资源临时移动到新 URL              | 临时跳转、重定向登录页                       | `302`                                     |
| `304` | Not Modified              | 客户端缓存有效，无需重新传输            | 基于 `ETag` 或 `Last-Modified` 的缓存优化 | `304`                                     |
| `307` | Temporary Redirect        | 临时重定向，保留原始请求方法（如 POST）    | 保持请求方法的重定向                        | `307`                                     |
| `308` | Permanent Redirect        | 永久重定向，保留请求方法              | 与 301 类似，但强调方法不变                  | `308`                                     |
| `400` | Bad Request               | 请求语法错误或格式无效               | 参数缺失、JSON 解析失败                    | `400`                                     |
| `401` | Unauthorized              | 请求需身份验证（未认证）              | 未登录、缺少 token                      | `401`                                     |
| `403` | Forbidden                 | 有权限但拒绝访问                  | 权限不足、IP 黑名单                       | `403`                                     |
| `404` | Not Found                 | 请求的资源不存在                  | 路由错误、URL 拼写错误                     | `404`                                     |
| `405` | Method Not Allowed        | 请求方法不被支持                  | 对某路径使用了非法方法（如 GET 到 POST 接口）      | `405`                                     |
| `408` | Request Timeout           | 客户端请求超时                   | 客户端连接太久未发送完成                      | `408`                                     |
| `409` | Conflict                  | 请求与当前资源状态冲突               | 并发修改、唯一键冲突                        | `409`                                     |
| `410` | Gone                      | 资源已永久删除（比 404 更明确）        | 已移除但不想保留旧链接                       | `410`                                     |
| `412` | Precondition Failed       | 前置条件未满足（如 `If-Match` 不匹配） | 条件更新失败                            | `412`                                     |
| `429` | Too Many Requests         | 请求频率过高（限流）                | API 限流、防刷保护                       | `429`                                     |
| `500` | Internal Server Error     | 服务器内部错误（未处理异常）            | 代码抛出异常未捕获                         | `500`                                     |
| `501` | Not Implemented           | 服务器不支持该功能                 | 未实现的功能 / 接口                       | `501`                                     |
| `502` | Bad Gateway               | 网关或代理服务器收到无效响应            | 反向代理故障、后端服务崩溃                     | `502`                                     |
| `503` | Service Unavailable       | 服务器暂时无法处理请求               | 维护、高并发、资源不足                       | `503`                                     |
| `504` | Gateway Timeout           | 网关在规定时间内未收到响应             | 反向代理等待后端超时                        | `504`                                     |

####  3.4.2.2 ASP.NET Core中的静态类StatusCodes

```csharp

#region Assembly Microsoft.AspNetCore.Http.Abstractions, Version=10.0.0.0, Culture=neutral, PublicKeyToken=adb9793829ddae60
// C:\Program Files\dotnet\packs\Microsoft.AspNetCore.App.Ref\10.0.15\ref\net10.0\Microsoft.AspNetCore.Http.Abstractions.dll
#endregion

namespace Microsoft.AspNetCore.Http
{
    //
    // Summary:
    //     A collection of constants for HTTP status codes.
    //
    // Remarks:
    //     Descriptions for status codes are available from Microsoft.AspNetCore.WebUtilities.ReasonPhrases.GetReasonPhrase(Int32).
    public static class StatusCodes
    {
        //
        // Summary:
        //     HTTP status code 100.
        public const int Status100Continue = 100;
        //
        // Summary:
        //     HTTP status code 413.
        public const int Status413RequestEntityTooLarge = 413;
        //
        // Summary:
        //     HTTP status code 413.
        public const int Status413PayloadTooLarge = 413;
        //
        // Summary:
        //     HTTP status code 414.
        public const int Status414RequestUriTooLong = 414;
        //
        // Summary:
        //     HTTP status code 414.
        public const int Status414UriTooLong = 414;
        //
        // Summary:
        //     HTTP status code 415.
        public const int Status415UnsupportedMediaType = 415;
        //
        // Summary:
        //     HTTP status code 416.
        public const int Status416RequestedRangeNotSatisfiable = 416;
        //
        // Summary:
        //     HTTP status code 416.
        public const int Status416RangeNotSatisfiable = 416;
        //
        // Summary:
        //     HTTP status code 417.
        public const int Status417ExpectationFailed = 417;
        //
        // Summary:
        //     HTTP status code 418.
        public const int Status418ImATeapot = 418;
        //
        // Summary:
        //     HTTP status code 419.
        public const int Status419AuthenticationTimeout = 419;
        //
        // Summary:
        //     HTTP status code 421.
        public const int Status421MisdirectedRequest = 421;
        //
        // Summary:
        //     HTTP status code 422.
        public const int Status422UnprocessableEntity = 422;
        //
        // Summary:
        //     HTTP status code 423.
        public const int Status423Locked = 423;
        //
        // Summary:
        //     HTTP status code 424.
        public const int Status424FailedDependency = 424;
        //
        // Summary:
        //     HTTP status code 426.
        public const int Status426UpgradeRequired = 426;
        //
        // Summary:
        //     HTTP status code 428.
        public const int Status428PreconditionRequired = 428;
        //
        // Summary:
        //     HTTP status code 429.
        public const int Status429TooManyRequests = 429;
        //
        // Summary:
        //     HTTP status code 431.
        public const int Status431RequestHeaderFieldsTooLarge = 431;
        //
        // Summary:
        //     HTTP status code 451.
        public const int Status451UnavailableForLegalReasons = 451;
        //
        // Summary:
        //     HTTP status code 499. This is an unofficial status code originally defined by
        //     Nginx and is commonly used in logs when the client has disconnected.
        public const int Status499ClientClosedRequest = 499;
        //
        // Summary:
        //     HTTP status code 500.
        public const int Status500InternalServerError = 500;
        //
        // Summary:
        //     HTTP status code 501.
        public const int Status501NotImplemented = 501;
        //
        // Summary:
        //     HTTP status code 502.
        public const int Status502BadGateway = 502;
        //
        // Summary:
        //     HTTP status code 503.
        public const int Status503ServiceUnavailable = 503;
        //
        // Summary:
        //     HTTP status code 504.
        public const int Status504GatewayTimeout = 504;
        //
        // Summary:
        //     HTTP status code 505.
        public const int Status505HttpVersionNotsupported = 505;
        //
        // Summary:
        //     HTTP status code 506.
        public const int Status506VariantAlsoNegotiates = 506;
        //
        // Summary:
        //     HTTP status code 507.
        public const int Status507InsufficientStorage = 507;
        //
        // Summary:
        //     HTTP status code 508.
        public const int Status508LoopDetected = 508;
        //
        // Summary:
        //     HTTP status code 412.
        public const int Status412PreconditionFailed = 412;
        //
        // Summary:
        //     HTTP status code 411.
        public const int Status411LengthRequired = 411;
        //
        // Summary:
        //     HTTP status code 410.
        public const int Status410Gone = 410;
        //
        // Summary:
        //     HTTP status code 409.
        public const int Status409Conflict = 409;
        //
        // Summary:
        //     HTTP status code 101.
        public const int Status101SwitchingProtocols = 101;
        //
        // Summary:
        //     HTTP status code 102.
        public const int Status102Processing = 102;
        //
        // Summary:
        //     HTTP status code 200.
        public const int Status200OK = 200;
        //
        // Summary:
        //     HTTP status code 201.
        public const int Status201Created = 201;
        //
        // Summary:
        //     HTTP status code 202.
        public const int Status202Accepted = 202;
        //
        // Summary:
        //     HTTP status code 203.
        public const int Status203NonAuthoritative = 203;
        //
        // Summary:
        //     HTTP status code 204.
        public const int Status204NoContent = 204;
        //
        // Summary:
        //     HTTP status code 205.
        public const int Status205ResetContent = 205;
        //
        // Summary:
        //     HTTP status code 206.
        public const int Status206PartialContent = 206;
        //
        // Summary:
        //     HTTP status code 207.
        public const int Status207MultiStatus = 207;
        //
        // Summary:
        //     HTTP status code 208.
        public const int Status208AlreadyReported = 208;
        //
        // Summary:
        //     HTTP status code 226.
        public const int Status226IMUsed = 226;
        //
        // Summary:
        //     HTTP status code 300.
        public const int Status300MultipleChoices = 300;
        //
        // Summary:
        //     HTTP status code 301.
        public const int Status301MovedPermanently = 301;
        //
        // Summary:
        //     HTTP status code 510.
        public const int Status510NotExtended = 510;
        //
        // Summary:
        //     HTTP status code 302.
        public const int Status302Found = 302;
        //
        // Summary:
        //     HTTP status code 304.
        public const int Status304NotModified = 304;
        //
        // Summary:
        //     HTTP status code 305.
        public const int Status305UseProxy = 305;
        //
        // Summary:
        //     HTTP status code 306.
        public const int Status306SwitchProxy = 306;
        //
        // Summary:
        //     HTTP status code 307.
        public const int Status307TemporaryRedirect = 307;
        //
        // Summary:
        //     HTTP status code 308.
        public const int Status308PermanentRedirect = 308;
        //
        // Summary:
        //     HTTP status code 400.
        public const int Status400BadRequest = 400;
        //
        // Summary:
        //     HTTP status code 401.
        public const int Status401Unauthorized = 401;
        //
        // Summary:
        //     HTTP status code 402.
        public const int Status402PaymentRequired = 402;
        //
        // Summary:
        //     HTTP status code 403.
        public const int Status403Forbidden = 403;
        //
        // Summary:
        //     HTTP status code 404.
        public const int Status404NotFound = 404;
        //
        // Summary:
        //     HTTP status code 405.
        public const int Status405MethodNotAllowed = 405;
        //
        // Summary:
        //     HTTP status code 406.
        public const int Status406NotAcceptable = 406;
        //
        // Summary:
        //     HTTP status code 407.
        public const int Status407ProxyAuthenticationRequired = 407;
        //
        // Summary:
        //     HTTP status code 408.
        public const int Status408RequestTimeout = 408;
        //
        // Summary:
        //     HTTP status code 303.
        public const int Status303SeeOther = 303;
        //
        // Summary:
        //     HTTP status code 511.
        public const int Status511NetworkAuthenticationRequired = 511;
    }
}

```

#### 3.4.2.3 ASP.NET Core 开发提示（推荐用法）

*   使用 `HttpContext.Response.StatusCode` 设置状态码。
*   使用 `context.Response.WriteAsync("...")` + `context.Response.StatusCode = 400` 实现自定义错误。
*   在 Razor Pages / MVC 控制器中可直接返回 `BadRequest()`、`NotFound()`、`Unauthorized()` 等操作结果。
*   对于 400/401/404 等错误，建议结合 `UseStatusCodePages` 或中间件统一处理。

```csharp

// 示例：返回 404
return NotFound("用户不存在");

// 示例：返回 500
return StatusCode(500, "服务内部错误，请联系管理员。");

```

#### 3.4.2.4 示例：在 ASP.NET Core 中自定义响应状态码

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Run(async (HttpContext context) =>
{
    context.Response.StatusCode = 500;
    await context.Response.WriteAsync("An error occurred.");
});

app.Run();

```


#### 3.4.2.5 HTTP 响应状态码总结

| 类别    | 关键码                               | 用途            |
| ----- | --------------------------------- | ------------- |
| 成功    | `200`, `201`, `204`               | 正常响应、创建资源、无内容 |
| 重定向   | `301`, `302`, `304`               | 页面跳转、缓存优化     |
| 客户端错误 | `400`, `401`, `403`, `404`, `429` | 请求问题、权限不足、限流  |
| 服务器错误 | `500`, `502`, `503`, `504`        | 后端异常、服务不可用    |

### 3.4.3 HTTP 响应头

#### 3.4.3.1 常见 HTTP 响应头字段汇总表（适用于 ASP.NET Core）

| 响应头名称                                 | 说明                  | 典型用途                         | 示例值                                                                                         | ASP.NET Core 中设置方式                                                                        |
| ------------------------------------- | ------------------- | ---------------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `Content-Type`                        | 指定响应体的 MIME 类型      | 告知客户端返回内容格式（JSON、HTML、XML 等） | `application/json`<br>`text/html; charset=utf-8`                                            | `context.Response.ContentType = "application/json";`<br>或在控制器中用 `Ok(json)` 自动设置           |
| `Content-Length`                      | 响应体的字节长度            | 用于连接关闭前判断数据是否完整传输            | `1234`                                                                                      | 通常由 ASP.NET Core 自动计算并写入                                                                  |
| `Content-Language`                    | 响应内容的语言             | 多语言支持标识                      | `zh-CN`, `en-US`                                                                            | `context.Response.Headers["Content-Language"] = "zh-CN";`                                 |
| `Content-Encoding`                    | 响应体的编码方式            | 指明压缩方式（如 gzip）               | `gzip`, `br`                                                                                | 启用 `Response Compression Middleware` 自动添加                                                 |
| `Content-Disposition`                 | 建议客户端如何处理响应体（下载或显示） | 文件下载提示                       | `attachment; filename="report.pdf"`<br>`inline`（浏览器直接显示）                                    | `context.Response.Headers["Content-Disposition"] = "attachment; filename=\"data.json\"";` |
| `Cache-Control`                       | 控制缓存行为（客户端/代理）      | 决定是否缓存、缓存时长                  | `public, max-age=3600`<br>`no-cache, no-store`                                              | `context.Response.Headers["Cache-Control"] = "public, max-age=600";`                      |
| `Expires`                             | 过期时间（HTTP/1.0）      | 指明响应的过期时间（UTC）               | `Wed, 21 Oct 2025 07:28:00 GMT`                                                             | 与 `Cache-Control` 协同使用，但已逐步被替代                                                            |
| `ETag`                                | 资源的“指纹”或版本标识        | 用于条件请求（如 `If-None-Match`）    | `"abc123"`<br>`"W/\"abc123\""`（弱 ETag）                                                      | `context.Response.Headers["ETag"] = "\"v1.2.3\"";`                                        |
| `Last-Modified`                       | 资源最后修改时间            | 支持 `If-Modified-Since` 条件请求  | `Tue, 20 Oct 2025 14:30:00 GMT`                                                             | `context.Response.Headers["Last-Modified"] = "Tue, 20 Oct 2025 14:30:00 GMT";`            |
| `Location`                            | 重定向目标 URL           | 用于 `301`、`302` 等重定向响应        | `https://example.com/new-page`                                                              | `context.Response.Headers["Location"] = "/new-url";`，或在控制器中使用 `Redirect()`                |
| `Set-Cookie`                          | 设置浏览器 Cookie        | 用于身份验证、会话管理                  | `sid=abc123; HttpOnly; Secure; SameSite=Lax`                                                | `context.Response.Cookies.Append("sid", "abc123", new CookieOptions { ... });`            |
| `WWW-Authenticate`                    | 请求需认证的方式            | 提供给客户端认证提示（如 `401` 错误）       | `Bearer realm="api", authorization_url="https://auth.example.com"`<br>`Basic realm="Login"` | 通常由身份认证中间件（如 JWT、Cookie）自动处理                                                              |
| `Strict-Transport-Security` (HSTS)    | 强制使用 HTTPS          | 防止 HTTP 劫持                   | `max-age=31536000; includeSubDomains; preload`                                              | 在 `Startup.cs` / `Program.cs` 注册中间件：`app.UseHsts();`                                      |
| `X-Content-Type-Options`              | 防止 MIME 类型嗅探        | 减少 XSS 风险                    | `nosniff`                                                                                   | `context.Response.Headers["X-Content-Type-Options"] = "nosniff";`                         |
| `X-Frame-Options`                     | 控制页面能否被嵌入 iframe    | 防止点击劫持                       | `DENY`<br>`SAMEORIGIN`<br>`ALLOW-FROM https://trusted.com`                                  | `context.Response.Headers["X-Frame-Options"] = "DENY";`                                   |
| `X-Download-Options`                  | 控制浏览器如何下载文件         | 防止安全风险（IE）                   | `noopen`                                                                                    | `context.Response.Headers["X-Download-Options"] = "noopen";`                              |
| `Referrer-Policy`                     | 控制 Referer 头的发送控制   | 防止隐私泄露                       | `no-referrer`, `strict-origin-when-cross-origin`                                            | `context.Response.Headers["Referrer-Policy"] = "strict-origin-when-cross-origin";`        |
| `Permissions-Policy` (前称 CSP-Related) | 控制浏览器特性权限           | 如摄像头、GPS、麦克风访问               | `camera=(), geolocation=()`, `microphone=()`                                                | 通常通过 `app.Use(async (context, next) => { ... })` 手动添加；或使用 `app.UseDefaultFiles()` 等辅助     |
| `Access-Control-Allow-Origin`         | CORS 响应头：允许哪个域访问    | 跨域请求控制                       | `https://frontend.example.com`<br>`*`（不推荐生产使用）                                              | 由 `UseCors()` 中间件自动设置                                                                     |
| `Access-Control-Allow-Methods`        | 允许的 HTTP 方法         | 跨域预检响应                       | `GET, POST, PUT`                                                                            | 同上，通过 CORS 中间件配置                                                                          |
| `Access-Control-Allow-Headers`        | 允许的自定义请求头           | 预检请求响应                       | `Content-Type, Authorization`                                                               | 通过 CORS 配置设置                                                                              |
| `Access-Control-Allow-Credentials`    | 是否允许发送凭证（如 Cookie）  | 可与 `origin` 为 `*` 冲突         | `true`                                                                                      | CORS 配置中设置                                                                                |

#### 3.4.3.2 ASP.NET Core 实际使用建议

1.  自动设置的头（自动添加） Content-Type（由 IActionResult / Response.WriteAsync 推断） Content-Length（由框架自动计算） Date（系统时间戳，自动添加） Server（默认为 Kestrel，可配置）

2.  通过中间件自动处理 HSTS：app.UseHsts(); CORS：app.UseCors(); Response Compression：app.UseResponseCompression();

3.  手动设置推荐方式

```csharp
// 设置自定义响应头（索引覆盖）
context.Response.Headers["Custom-Header"] = "value";
context.Response.Headers["Cache-Control"] = "public, max-age=3600";
context.Response.Headers["X-Frame-Options"] = "DENY";
context.Response.Headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains";

// 使用 Cookie
context.Response.Cookies.Append("theme", "dark", new CookieOptions
{
    Expires = DateTimeOffset.Now.AddDays(7),
    HttpOnly = true,
    Secure = true,
    SameSite = SameSiteMode.Lax
});
```

#### 3.4.3.3 示例：在 ASP.NET Core 中自定义响应头

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Run(async (HttpContext context) =>
{
    //覆盖式设置响应头（Index）
    context.Response.Headers["Content-Type"] = "text/html";
    context.Response.Headers["MyKey"] = "MyValue";
    context.Response.Headers["X-Powered-By"] = "ASP.NET Core";
    //追加式设置响应头（Append）
    context.Response.Headers.Append("X-Content-Type-Options", "nosniff");
    context.Response.Headers.Append("X-Frame-Options", "DENY");
    context.Response.Headers.Append("Referrer-Policy", "strict-origin-when-cross-origin");
    await context.Response.WriteAsync("<h3>Hello Response Headers.<h3>");
});

app.Run();
```


#### 3.4.3.4 安全响应头（必加）

| 头                                 | 作用         | 是否建议启用        |
| --------------------------------- | ---------- | ------------- |
| `Strict-Transport-Security`       | 强制 HTTPS   | 推荐（生产环境）      |
| `X-Content-Type-Options: nosniff` | 防止 MIME 嗅探 | 推荐            |
| `X-Frame-Options: DENY`           | 防点击劫持      | 推荐            |
| `X-Download-Options: noopen`      | 提高文件下载安全   | 推荐（尤其涉及特敏感文件） |
| `Referrer-Policy`                 | 保护用户隐私     | 推荐            |

> 建议在 Program.cs 中全局启用安全头：

```csharp
app.Use(async (context, next) =>
{
    context.Response.Headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains";
    context.Response.Headers["X-Content-Type-Options"] = "nosniff";
    context.Response.Headers["X-Frame-Options"] = "DENY";
    context.Response.Headers["Referrer-Policy"] = "strict-origin-when-cross-origin";

    await next();
});
```

#### 3.4.3.5 HTTP 响应头总结

| 类别       | 关键头                                                 | 用途            |
| -------- | --------------------------------------------------- | ------------- |
| **内容类型** | `Content-Type`, `Content-Length`                    | 定义响应内容格式      |
| **缓存控制** | `Cache-Control`, `ETag`, `Last-Modified`            | 优化性能、减少重复请求   |
| **重定向**  | `Location`                                          | 搭配 301/302 使用 |
| **认证相关** | `WWW-Authenticate`, `Set-Cookie`                    | 登录、身份验证       |
| **安全头**  | `HSTS`, `X-Frame-Options`, `X-Content-Type-Options` | 防止攻击、保护用户     |
| **CORS** | `Access-Control-Allow-*`                            | 支持跨域请求        |

## 3.5 HTTP 请求

### 3.5.1 **HTTP 请求结构**

HTTP 请求由以下部分组成：

1.  **请求行**：包括请求方法（如 GET、POST）、请求资源（如 `/index.html`）和协议版本（如 HTTP/1.1）。
2.  **请求头**：包含附加信息（如 `Host`、`User-Agent`、`Accept`）。
3.  **请求体**：可选，用于传输数据（如 POST 请求的表单数据，GET请求不含请求体）。

```http
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

![2026-03-26-09-22-05](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-26-09-22-05.svg)

### 3.5.2 查询字符串

#### 3.5.2.1 查询字符串格式

*   英文问号前面的是URL
*   英文问号后面的是查询字符串
*   查询字符串之间不允许有空格
*   查询字符串是用等号分隔的键值对
*   多个键值对之间用&符号连接

```http
http://localhost:1234/dashboard?id=100&username=ankium
```

#### 3.5.2.2 示例：在 ASP.NET Core 中获取查询字符串

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Run(async (HttpContext context) =>
{
    //覆盖式设置响应头（Index）
    context.Response.Headers["Content-Type"] = "text/html";
    if (context.Request.Method=="GET")
    {
        //获取查询字符串中的name参数值，并在响应中输出
        if (context.Request.Query.ContainsKey("name"))
        {
            string name = context.Request.Query["name"]!;
            await context.Response.WriteAsync($"<h3>{name}<h3>");
        }
    }
    
});

app.Run();
```


### 3.5.3 请求头

#### 3.5.3.1 常见 HTTP 请求头字段汇总表（适用于 ASP.NET Core）

| 请求头名称                   | 说明                       | 典型用途                  | 示例值                                                              | 可否在 ASP.NET Core 中获取 | 获取方式（C#）                                         |
| ----------------------- | ------------------------ | --------------------- | ---------------------------------------------------------------- | -------------------- | ------------------------------------------------ |
| `Host`                  | 客户端请求的目标主机与端口            | 虚拟主机路由、服务多租户识别        | `example.com:8080`                                               |  是                  | `context.Request.Host.ToString()`                |
| `User-Agent`            | 客户端浏览器或客户端标识             | 识别设备类型、操作系统、版本        | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36`   |  是                  | `context.Request.Headers["User-Agent"]`          |
| `Accept`                | 客户端可接受的内容类型              | 决定返回数据格式（如 JSON、HTML） | `application/json`, `text/html`, `*/*`                           |  是                  | `context.Request.Headers["Accept"]`              |
| `Accept-Language`       | 客户端偏好的语言                 | 多语言支持                 | `zh-CN,zh;q=0.9,en;q=0.8`                                        |  是                  | `context.Request.Headers["Accept-Language"]`     |
| `Accept-Encoding`       | 客户端支持的编码方式（压缩）           | 优化传输性能                | `gzip`, `br`, `deflate`, `identity`                              |  是                  | `context.Request.Headers["Accept-Encoding"]`     |
| `Accept-Charset`        | 客户端支持的字符集                | 标识编码偏好（如 UTF-8）       | `UTF-8`, `ISO-8859-1`                                            |  是                  | `context.Request.Headers["Accept-Charset"]`      |
| `Authorization`         | 身份认证凭证                   | JWT、Basic、Bearer 等认证  | `Bearer eyJhbGciOiJIUzI1NiIs...`<br>`Basic dXNlcjpwYXNzd29yZA==` |  是                  | `context.Request.Headers["Authorization"]`       |
| `Content-Type`          | 请求体的 MIME 类型             | 告知服务器发送的数据格式          | `application/json`, `application/x-www-form-urlencoded`          |  是                  | `context.Request.ContentType`                    |
| `Content-Length`        | 请求体的字节长度                 | 用于接收完整数据包             | `1234`                                                           |  是                  | `context.Request.ContentLength`                  |
| `Content-Encoding`      | 请求体使用的编码方式               | 例如 gzip 压缩的请求体        | `gzip`                                                           |  是                  | `context.Request.Headers["Content-Encoding"]`    |
| `Cookie`                | 浏览器发送的 Cookie            | 会话维持、身份识别             | `sessionid=abc123; theme=dark`                                   |  是                  | `context.Request.Headers["Cookie"]`              |
| `Referer` （拼写正确）        | 请求来源页面的 URL              | 防盗链、分析用户来源            | `https://google.com/search?q=api`                                |  是                  | `context.Request.Headers["Referer"]`             |
| `Origin`                | 发起请求的源地址（CORS）           | 用于跨域请求判断              | `https://frontend.example.com`                                   |  是                  | `context.Request.Headers["Origin"]`              |
| `X-Requested-With`      | 标识请求是否为 AJAX 请求          | 区分普通页面请求与 JS 异步请求     | `XMLHttpRequest`                                                 |  是                  | `context.Request.Headers["X-Requested-With"]`    |
| `If-Modified-Since`     | 条件请求：仅当资源已修改才返回          | 避免重复下载                | `Tue, 20 Oct 2025 14:30:00 GMT`                                  |  是                  | `context.Request.Headers["If-Modified-Since"]`   |
| `If-None-Match`         | 条件请求：基于 ETag 的缓存验证       | 提高缓存效率                | `"abc123"`<br>`"W/\"abc123\""（弱 ETag）`                           |  是                  | `context.Request.Headers["If-None-Match"]`       |
| `Range`                 | 请求部分内容（断点续传）             | 大文件分块下载               | `bytes=0-1023`<br>`bytes=1024-2047`                              |  是                  | `context.Request.Headers["Range"]`               |
| `If-Match`              | 条件更新：仅当资源匹配某 ETag 时才执行更新 | 防并发冲突                 | `"abc123"`                                                       |  是                  | `context.Request.Headers["If-Match"]`            |
| `If-Unmodified-Since`   | 仅当资源未修改时才执行操作            | 保证数据一致性               | `Tue, 20 Oct 2025 14:30:00 GMT`                                  |  是                  | `context.Request.Headers["If-Unmodified-Since"]` |
| `X-Forwarded-For`       | 代理服务器转发的客户端真实 IP         | 识别真实访问者（负载均衡、CDN）     | `192.168.1.1, 10.0.0.1`                                          |  是（需配置）             | `context.Request.Headers["X-Forwarded-For"]`     |
| `X-Forwarded-Proto`     | 客户端请求的协议（HTTP/HTTPS）     | 判断真实协议（尤其在反向代理后）      | `https`                                                          |  是                  | `context.Request.Headers["X-Forwarded-Proto"]`   |
| `X-Real-IP`             | 真实客户端 IP（Nginx/Apache 等） | 获取客户端真实地址             | `1.2.3.4`                                                        |  是（需配置）             | `context.Request.Headers["X-Real-IP"]`           |
| `Authorization: Bearer` | JWT Token 认证常用方式         | API 认证、OAuth2         | `Bearer eyJhbGciOiJIUzI1NiIs...`                                 |  是                  | `context.Request.Headers["Authorization"]`       |

#### 3.5.3.2 示例：在 ASP.NET Core 中获取请求头

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Run(async (HttpContext context) =>
{
    //覆盖式设置响应头（Index）
    context.Response.Headers["Content-Type"] = "text/html";
    if (context.Request.Method=="GET")
    {
        if (context.Request.Headers.ContainsKey("User-Agent"))
        {
            string userAgent = context.Request.Headers["User-Agent"]!;
            await context.Response.WriteAsync($"<h3>{userAgent}<h3>");
        }
    }
    
});

app.Run();
```


#### 3.5.3.3 安全头 & 可信代理配置建议

| 头                   | 是否可信           | 配置建议                                          |
| ------------------- | -------------- | --------------------------------------------- |
| `X-Forwarded-For`   |  仅在可信代理后生效    | 推荐使用 `Microsoft.AspNetCore.HttpOverrides` 中间件 |
| `X-Forwarded-Proto` |  仅当反向代理设置时才可信 | 同上，启用 `UseForwardedHeaders()`                 |
| `Authorization`     |  仅来自可信客户端     | 建议在中间件中验证签名、密钥等                               |
| `Referer`           |  可伪造          | 不可作为安全依据，仅用于分析、防盗链                            |

#### 3.5.3.4 最佳实践

| 使用场景           | 推荐做法                                             |
| -------------- | ------------------------------------------------ |
| RESTful API 认证 | 优先使用 `Authorization: Bearer <token>`             |
| 获取真实客户端 IP     | 使用 `X-Forwarded-For` + `UseForwardedHeaders()`   |
| 检查是否为 AJAX 请求  | 使用 `X-Requested-With: XMLHttpRequest`            |
| 支持大文件下载        | 使用 `Range` 请求头 + `206 Partial Content` 响应        |
| 缓存优化           | 用 `If-None-Match` + `ETag`，配合 `304 Not Modified` |
| 避免重复请求         | 使用幂等方法（`PUT` / `DELETE`）替代 `POST` 完成更新           |

#### 3.5.3.5 HTTP 请求头总结

| 类别        | 关键请求头                                             | 用途             |
| --------- | ------------------------------------------------- | -------------- |
| **身份识别**  | `Authorization`, `Cookie`, `User-Agent`           | 认证、会话、识别客户端    |
| **内容协商**  | `Accept`, `Accept-Language`, `Accept-Encoding`    | 决定响应格式、语言、压缩方式 |
| **缓存优化**  | `If-Modified-Since`, `If-None-Match`, `If-Match`  | 提高缓存命中率，减少传输   |
| **安全与验证** | `Origin`, `Referrer`, `X-Forwarded-*`             | 防盗链、跨域限制、记录来源  |
| **请求上下文** | `Host`, `Content-Type`, `Content-Length`, `Range` | 理解请求结构，支持分块传输  |

> ***建议：*** 将本表作为 API 开发、调试、安全防护、反向代理配置 的核心参考手册。
>
> ***最后提醒：***
>
> *   *不要完全信任客户端传来的头，特别是 `X-*` 头和 `Authorization`。*
> *   *在生产环境中，务必启用 `ForwardedHeaders` 并做头部验证。*
> *   *使用 `IHeaderDictionary` 读取请求头，避免字符串拼接错误。*

### 3.5.4 HTTP 请求方法

| 方法        | HTTP 标准  | 说明                 | 幂等性 | 安全性 | 典型用途                  | ASP.NET Core 使用方式                                                                                   | 备注   |
| --------- | -------- | ------------------ | --- | --- | --------------------- | --------------------------------------------------------------------------------------------------- | :--- |
| `GET`     | RFC 7231 | 获取资源（无副作用）         |  是 |  是 | 查询数据、读取信息（如获取用户列表）    | `public IActionResult GetUsers()`<br>在控制器中用 `[HttpGet]` 特性                                          |      |
| `POST`    | RFC 7231 | 创建新资源或提交数据         |  否 |  否 | 创建用户、提交表单、上传文件        | `public IActionResult CreateUser(...)`<br>`[HttpPost]`                                              |      |
| `PUT`     | RFC 7231 | 更新（替换）整个资源         |  是 |  否 | 替换某个资源完整版本（如更新全量用户信息） | `public IActionResult PutUser(int id, User user)`<br>`[HttpPut]`                                    |      |
| `PATCH`   | RFC 5789 | 部分更新（部分补丁）         |  否 |  否 | 只修改部分字段（如更新用户邮箱）      | `public IActionResult PatchUser(int id, [FromBody] JsonPatchDocument<User> patch)`<br>`[HttpPatch]` |      |
| `DELETE`  | RFC 7231 | 删除资源               |  是 |  否 | 删除记录、移除资源             | `public IActionResult DeleteUser(int id)`<br>`[HttpDelete]`                                         |      |
| `HEAD`    | RFC 7231 | 获取资源元信息（不返回响应体）    |  是 |  是 | 检查资源是否存在、获取头信息        | `public IActionResult HeadUser(int id)`<br>`[HttpHead]`                                             |      |
| `OPTIONS` | RFC 7231 | 获取服务器支持的 HTTP 方法   |  是 |  是 | CORS 预检请求、检查接口能力      | `public IActionResult GetOptions()`<br>`[HttpOptions]`                                              |      |
| `TRACE`   | RFC 7231 | 回显请求（用于诊断）         |  是 |  是 | 调试客户端/代理路径            | 通常禁用（安全风险）                                                                                          | 演示用途 |
| `CONNECT` | RFC 7231 | 建立隧道连接（如 HTTPS 代理） | —   | —   | HTTP 代理、SSL 通道        | 仅用于代理服务器                                                                                            |      |

#### HTTP GET vs POST 请求：核心区别（简明版）

| 区别项        | **GET 请求**                 | **POST 请求**         |
| ---------- | -------------------------- | ------------------- |
| **用途**     | 获取数据（读取资源）                 | 提交数据（创建/更新资源）       |
| **数据位置**   | 附在 URL 参数中（`?key=value`）   | 包含在请求体（Body）中       |
| **安全性**    | 不安全（URL 显示数据，可被缓存、记录、分享）   | 相对安全（敏感数据不在 URL 中）  |
| **数据大小限制** | 有限制（受 URL 长度限制，通常 2048 字符） | 无硬限制（受服务器/框架限制）     |
| **幂等性**    | 幂等（多次执行结果一致）               | 非幂等（可能产生副作用，如创建新资源） |
| **缓存机制**   | 可被浏览器/CDN 缓存               | 不可缓存（除非显式配置）        |
| **可读性**    | 易于查看和调试（URL 可复制）           | 需查看请求体（不易直接查看）      |
| **常见场景**   | 查询、获取列表、获取详情（如 `/users/1`） | 提交表单、上传文件、创建用户、支付请求 |

### 3.5.5 HTTP 请求体

> HTTP 请求体（Request Body） 是 HTTP 请求中用于携带客户端发送给服务器的数据内容的部分。它位于请求头部（Headers）之后，空行之后，仅在部分 HTTP 方法中存在，并且是实现“数据交互”的关键载体。

#### 3.5.5.1 支持请求体的方法

| 请求方法       | 是否支持请求体         |
| ---------- | --------------- |
| `GET`     |  通常不使用（语义上不推荐） |
| `POST`    |  是核心用途         |
| `PUT`     |  用于更新资源        |
| `PATCH`   |  用于部分更新        |
| `DELETE`  |  可选（如传过滤条件）    |

> 注意：虽然 GET 语法上允许请求体，但大多数服务器和代理（如 CDN、Nginx）会忽略它，且浏览器通常不发送。强烈不建议在 GET 中使用请求体。

#### 3.5.5.2 请求体的主要格式

请求体的内容必须通过 Content-Type 头部告知服务器其格式，以下是常见类型：

| 格式                                     | Content-Type                        | 说明                                            |
| -------------------------------------- | ----------------------------------- | --------------------------------------------- |
| 🔹 `application/json`                  | `application/json`                  | 最常用，适用于现代 API，如：`{ "name": "张三", "age": 25 }` |
| 🔹 `application/x-www-form-urlencoded` | `application/x-www-form-urlencoded` | 表单默认格式，如：`name=张三&age=25`（URL 编码）             |
| 🔹 `multipart/form-data`               | `multipart/form-data`               | 上传文件或含文件的表单（必须用此格式）                           |
| 🔹 `text/plain`                        | `text/plain`                        | 纯文本（如日志、简单文本输入）                               |
| 🔹 `application/xml`                   | `application/xml`                   | 早期 API 或 SOAP 接口使用                            |
| 🔹 `application/octet-stream`          | `application/octet-stream`          | 二进制数据（如文件上传、PDF、图片等）                          |

>  建议：在开发中，除非特殊需求，优先使用 application/json。

#### 3.5.5.3 典型使用场景

| 场景       | 示例说明                                              |
| -------- | ------------------------------------------------- |
| 💬 创建资源  | `POST /users` → 请求体中传新用户信息                        |
| 🖼️ 文件上传 | `POST /upload` → 使用 `multipart/form-data` 上传图片或文档 |
| 📝 表单提交  | `POST /login` → `x-www-form-urlencoded` 提交用户名和密码  |
| 🔄 资源更新  | `PUT /users/123` → 请求体包含待更新字段                     |
| 💰 支付请求  | `POST /payments` → 传金额、订单号、支付方式                   |
| 🔍 高级查询  | `POST /search` → 传复杂查询条件（如多个筛选项、分页、排序）            |

#### 3.5.5.4 示例：在 ASP.NET Core 中获取请求体

> HttpContext.Request.Body 是一个 Stream，它代表原始 HTTP 请求体数据流。由于 ASP.NET Core 中的请求体只能被读取一次，为了安全、灵活地获取原始数据内容（尤其用于中间件、自定义过滤器或请求日志记录等场景），使用 StreamReader 是最常见、最可靠的读取方式。

```csharp
using Microsoft.Extensions.Primitives;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Run(async (HttpContext context) =>
{
    // 使用StreamReader读取请求体
    StreamReader reader = new StreamReader(context.Request.Body);
    string requestBody = await reader.ReadToEndAsync();
    // 将请求体解析为查询字符串字典
    Dictionary<string,StringValues> queryDict = Microsoft.AspNetCore.WebUtilities.QueryHelpers.ParseQuery(requestBody);

    // 根据查询字符串字典中的键值对进行处理
    if (queryDict.ContainsKey("firstName"))
    {
        // 获取firstName键对应的值，可能是一个字符串数组
        StringValues firstName = queryDict["firstName"];
        foreach (var name in firstName)
        {
            await context.Response.WriteAsync($"Hello, {name}!\n");
        }
    }

    // 处理其他键值对
    if (queryDict.ContainsKey("age"))
    {
        // 获取age键对应的第一个值
        string age = queryDict["age"][0]!;
        await context.Response.WriteAsync($"Age = {age}");
    }
});

app.Run();
```

Chrome 浏览器不允许在网页以外发送POST请求，因此借助 API 工具 Hoppscoth 发送POST请求并携带 text/plain 格式的原始请求体数据。

```http
firstName=YunShan&age=30&firstName=YunFan
```

## 3.6 跨平台 API 管理工具

*   **Postman**

Postman 是全球最流行的 API 开发与测试工具，用于设计、发送、调试、测试、记录和共享 HTTP(S) 请求，贯穿整个 API 开发生命周期。


*   **Hoppscotch**

Hoppscotch 是一款开源、现代化、功能强大的 在线 HTTP 客户端工具，专为开发者设计，可用于测试 API、调试请求与响应、构建和分享 HTTP 请求。



我们已经在前面学习请求体时使用过 Hoppscotch 工具！

## 3.7 知识扩展

### 3.7.1 [HTTP 标头](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers)

### 3.7.2 **HttpContext 上下文对象介绍**

> 封装有关单个 HTTP 请求的所有特定于 HTTP 的信息。HTTP Context 是在收到请求时自动创建的对象类型。
>
> 【继承】：Object->HttpContext
>
> 【实现】：IServiceProvider

```csharp
public sealed class HttpContext : IServiceProvider
```

# 第4章 中间件 Middleware

## 4.1 中间件介绍

### 4.1.1 中间件定义

中间件（Middleware）是 ASP.NET Core 请求处理管道中的“组件”或“处理器”，用于拦截、处理、修改 HTTP 请求与响应，实现日志、认证、异常处理、路由、缓存等非业务逻辑功能。

![2026-03-26-09-22-40](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-26-09-22-40.svg)

> 中间件是被组装到应用请求管道中用于处理请求和响应的组件。可以想象为一组方法，每当收到请求时，它们按顺序依次执行。在 ASP.NET Core 中，这类方法被称为中间件。每个中间件只负责一个功能，所有中间件按顺序链接在一起，按照添加的顺序依次执行，在所有中间件执行完成后，最终响应将返回给浏览器。

### 4.1.2 中间件的核心思想

请求处理管道：ASP.NET Core 不是“运行一个 Main 方法就完事”的传统程序，它是一个 事件驱动、函数式链式请求处理系统。

```TEXT

[ Client ]
     ↓
[ Network/Server ]
     ↓
[ HTTP Request (入站) ]
     ↓
┌────────────────────────────┐
│    Middleware #1           │ ← 拦截请求
├────────────────────────────┤
│    Middleware #2           │ ← 可以改请求，或直接返回响应
├────────────────────────────┤
│    Middleware #3           │ ← 甚至可以终止管道（early return）
├────────────────────────────┤
│    Final Handler (Controller) │ ← 最终业务逻辑
└────────────────────────────┘
     ↓
[ Response (出站) ]
     ↓
[ Client ]
```

> 终端中间件：也叫短路中间件，该中间件不将请求传递给后续中间件。
>
> 每个中间件都可以“选择是否继续向下传递请求”，也可以直接返回响应。

### 4.1.3 中间件的本质

在 .NET 中，中间件本质上是：

```csharp
Func<RequestDelegate, RequestDelegate>
```

更直观地，它是一个 委托函数，签名如下：

```csharp
public async Task InvokeAsync(HttpContext context, RequestDelegate next)
```

*   `context`：当前 HTTP 上下文（Request + Response）
*   `next`：**下一个中间件**（或最终的请求处理函数 —— Controller）

### 4.1.4 中间件的生命周期

| 阶段                 | 发生顺序          | 说明                                |
| ------------------ | ------------- | --------------------------------- |
| **入站（Inbound）**    | 从上往下          | 中间件按注册顺序执行 `InvokeAsync`          |
| **处理（Processing）** | 最终 Handler 执行 | 如 Controller 或 Razor Page         |
| **出站（Outbound）**   | 从下往上          | `next.Invoke()` 之后的代码才执行，类似“后置操作” |

```csharp
public class LoggingMiddleware
{
    private readonly RequestDelegate _next;

    public LoggingMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // 1. 入站：请求到达，开始日志
        Console.WriteLine("请求进入中间件");

        // 2. 调用下一个中间件（或 Controller）
        await _next(context);

        // 3. 出站：响应传出时执行（可以记录响应时间）
        Console.WriteLine("请求已处理完成");
    }
}
```

> 注意：await \_next(context) 之后的代码，是响应发送前的“后置处理”。

### 4.1.5 中间件的三大原则

| 原则             | 说明                                                                                  |
| -------------- | ----------------------------------------------------------------------------------- |
|  **顺序至关重要**   | `UseA()` → `UseB()` → `UseC()`，出站顺序为 C → B → A                                      |
|  **不能破坏管道**   | 如果中间件不调用 `await next(context)`，请求将“卡住”，用户无响应                                        |
|  **只能读一次请求体** | 若中间件读了 `Request.Body`，后端 Controller 读不到。必须用 `EnableBuffering()` + `MemoryStream` 复制 |

![2026-03-26-09-23-15](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-26-09-23-15.svg)

## 4.2 常见中间件类型

| 中间件                           | 用途              | 实现方式                            |
| ----------------------------- | --------------- | ------------------------------- |
| `UseRouting()`                | 路由匹配            | 将 `/api/users/1` 映射到 Controller |
| `UseAuthentication()`         | 认证              | 从 Token/Session 中提取用户           |
| `UseAuthorization()`          | 授权              | 检查是否允许访问某资源                     |
| `UseCors()`                   | 跨域支持            | 设置 `Access-Control-Allow-*` 头   |
| `UseStaticFiles()`            | 静态文件服务          | 返回 `/wwwroot/style.css`         |
| `UseDeveloperExceptionPage()` | 开发异常页面          | 全局捕获异常并展示堆栈                     |
| `UseSerilog()`                | 日志记录            | 记录请求/响应、耗时、异常                   |
| `UseHttpLogging()`            | 内建请求日志（.NET 8+） | 输出完整请求日志（无需写代码）                 |

![2026-03-26-09-23-29](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-26-09-23-29.svg)

## 4.3 自定义中间件

### 4.3.1 强类型中间件（实现接口IMiddleware）

*   步骤1：实现接口

```csharp
// 该自定义中间件实现了IMiddleware接口，提供了InvokeAsync方法来处理HTTP请求和响应。
public class MyCustomMiddleware : IMiddleware
{
    public async Task InvokeAsync(HttpContext context, RequestDelegate next)
    {
        await context.Response.WriteAsync("My Custom Middleware - Start.\n");
        await next(context);
        await context.Response.WriteAsync("My Custom Middleware - End.\n");
    }
}
```

*   步骤2：注册服务并使用中间件

```csharp
var builder = WebApplication.CreateBuilder(args);
// 注册自定义中间件
builder.Services.AddTransient<MyCustomMiddleware>();
var app = builder.Build();
// 使用自定义中间件
app.UseMiddleware<MyCustomMiddleware>();
app.Run();
```

### 4.3.2 扩展方法中间件（IApplicatioinBuilder扩展方法）

*   步骤1：创建中间件类

```csharp
// 该自定义中间件实现了IMiddleware接口，提供了InvokeAsync方法来处理HTTP请求和响应。
public class MyCustomMiddleware : IMiddleware
{
    public async Task InvokeAsync(HttpContext context, RequestDelegate next)
    {
        await context.Response.WriteAsync("My Custom Middleware - Start.\n");
        await next(context);
        await context.Response.WriteAsync("My Custom Middleware - End.\n");
    }
}
```

*   步骤2：扩展方法（提升可读性）

```csharp
//在实际项目中，创建扩展方法与创建自定义中间件一起是一种惯例和通用做法
public static class MyCustomMiddlewareExtensions
{
    // 该扩展方法允许我们在应用程序的请求管道中使用MyCustomMiddleware。
    public static IApplicationBuilder UseMyCustomMiddleware(this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<MyCustomMiddleware>();
    }
}
```

*   步骤3：使用中间件

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
// 通过扩展方法调用自定义中间件
app.UseMyCustomMiddleware();
app.Run();
```

### 4.3.3 普通类型中间件（常规中间件）

*   步骤1：创建中间件类

```csharp
public class HelloCustomMiddleware
{
    private readonly RequestDelegate _next;

    public HelloCustomMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task Invoke(HttpContext httpContext)
    {

        if (httpContext.Request.Query.ContainsKey("firstname")&&httpContext.Request.Query.ContainsKey("lastname"))
        {
            string fullName = $"{httpContext.Request.Query["firstname"]} {httpContext.Request.Query["lastname"]}";
            await httpContext.Response.WriteAsync($"Hello {fullName}");
        }
    }
}
```

*   步骤2：扩展方法（提升可读性）

```csharp
public static class HelloCustomMiddlewareExtensions
{
    public static IApplicationBuilder UseHelloCustomMiddleware(this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<HelloCustomMiddleware>();
    }
}
```

*   步骤3：使用中间件

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
// 通过扩展方法调用自定义中间件
app.UseHelloCustomMiddleware();
app.Run();
```

# 第5章 路由 Routing

## 5.1 路由概念

基于HTTP方法和URL调用相应端点的过程称为路由。ASP.NET Core 路由的本质，是一个“从 URL 到控制器方法”的精准匹配过程，由中间件链驱动。

## 5.2 路由机制

```mermaid
graph TD
    A[Client HTTP Request] --> B["HTTP Server (Kestrel)"]
    B --> C[ASP.NET Core Pipeline]
    C --> D{Middleware Pipeline}
    D -->|Authentication| E[Auth Middleware]
    D -->|Routing| F[Routing Middleware]
    D -->|Logging| G[Logging Middleware]
    D -->|CORS| H[CORS Middleware]
    D -->|Error Handling| I[Exception Handling Middleware]

    F --> J[Route Matching Engine]
    J --> K{Matched Route?}
    K -->|Yes| L[Action Selector]
    K -->|No| M[404 Not Found]

    L --> N[Controller & Action Selection]
    N --> O[Model Binding]
    O --> P[Action Execution]
    P --> Q["Result Execution (e.g., JSON, View)"]
    Q --> R[Response Sent to Client]

    M --> S[Response: 404 Not Found]
    S --> T[Client]

    R --> T

    classDef middleware fill:#f9f,stroke:#333,stroke-width:1px;
    classDef route fill:#88f,stroke:#333,stroke-width:1px;
    classDef controller fill:#8f8,stroke:#333,stroke-width:1px;
    classDef response fill:#8ff,stroke:#333,stroke-width:1px;

    class E,F,G,H,I middleware
    class J,K,L,M route
    class N,O,P,Q controller
    class R,S,T response
```

| 模块 | 功能 |
|------|------|
| **Client HTTP Request** | 客户端发起请求（如 `GET /api/users`） |
| **Kestrel** | 内置 ASP.NET Core Web Server，接收 HTTP 请求 |
| **Middleware Pipeline** | 通过 `UseRouting`, `UseAuthentication` 等注册的中间件链 |
| **Routing Middleware** | 核心责任：解析 URL 并匹配路由模板（如 `{controller=Home}/{action=Index}`） |
| **Route Matching Engine** | 比对路由模板与请求路径，确定目标控制器与动作 |
| **Action Selector** | 确定具体调用哪个 Action 方法（支持重载、参数绑定） |
| **Model Binding** | 将 `QueryString`、`FormData`、`Header`、`Body` 绑定到方法参数 |
| **Action Execution** | 执行 Controller 中的方法（如 `return Ok(users)`） |
| **Result Execution** | 生成响应内容（`IActionResult` 由 `OkResult`, `ViewResult` 等处理） |
| **Response Sent** | 返回响应（JSON、HTML、File 等）给客户端 |


## 5.3 使用路由

### 5.3.1 UseEndpoints
```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// 启用路由，并根据传入请求的 URL 路径和 HTTP 方法选择适当的终结点。如果找到匹配的终结点，则执行相关的请求委托。
app.UseRouting();

// 根据上面 UseRouting 中间件选择的终结点执行相应的终结点。如果没有选择任何终结点，则返回 404 Not Found 响应。
app.UseEndpoints(static endpoints =>
{
    endpoints.Map("/hello", async context =>
    {
        await context.Response.WriteAsync("Hello, World!");
    });
    endpoints.MapGet("/goodbye", async context =>
    {
        await context.Response.WriteAsync("Goodbye, World!");
    });
    endpoints.MapPost("/submit", async context =>
    {
        await context.Response.WriteAsync("Form submitted!");
    });
});

app.Run();

```
### 5.3.2 Top Level Route 

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// 启用路由
app.UseRouting();

app.Map("/hello", async context =>
    {
        await context.Response.WriteAsync("Hello, World!");
    });
app.MapGet("/goodbye", async context =>
    {
        await context.Response.WriteAsync("Goodbye, World!");
    });
app.MapPost("/submit", async context =>
   {
       await context.Response.WriteAsync("Form submitted!");
   });

app.Run();

```

## 5.4 路由端点

在ASP.NET Core Runtime执行UseRouting()方法时，已编译的代码中已经包含端点的足够信息。这意味着在已编译的代码中，它已经知道对于哪个URL应该执行哪个端点。当你在应用请求管道中调用UseRouting方法时，它才会识别。

```mermaid
graph LR

 A[Client]

 --> |HTTP Request|B["GetEndPoint()
  returns null"] 
 
--> C["UseRouting()"]

--> D["GetEndPoint()
  returns Endpoint object"]

```

> GetEndPoint()方法返回一个 Microsoft.AspNetCore.Http.Endpoint 类型的实例，该实例表示一个终结点。该实例包含两个重要属性：**DisplayName** 和 **RequestDelegate**。

```csharp
using System.Net.Security;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Use(async (HttpContext context, RequestDelegate next) =>
{
    Microsoft.AspNetCore.Http.Endpoint? endpoint = context.GetEndpoint();
    if (endpoint!=null)
    {
        await context.Response.WriteAsync($"Endpoint Name: {endpoint.DisplayName}\n");
    }
    await next(context);
});

// 启用路由
app.UseRouting();

app.Use(async (HttpContext context, RequestDelegate next) =>
{
    Microsoft.AspNetCore.Http.Endpoint? endpoint = context.GetEndpoint();
    if (endpoint != null)
    {
        await context.Response.WriteAsync($"Endpoint Name: {endpoint.DisplayName}\n");
    }
    await next(context);
});

app.UseEndpoints(endpoints =>
{
    endpoints.MapGet("/map1", async (HttpContext context) =>
    {
        await context.Response.WriteAsync("In Map 1");
    });

    endpoints.MapPost("/map2", async (HttpContext context) =>
    {
        await context.Response.WriteAsync("In Map 2");
    });
});

app.Run(async context =>
{
    await context.Response.WriteAsync($"Request received at {context.Request.Path}");
});
app.Run();

```

## 5.5 路由参数

URL中会变化的任何部分，都称为路由参数。路由参数名称大小写不敏感，但不允许有空格。

```mermaid
graph LR
    A[请求路径: /api/users/1] --> B[尝试匹配路由模板]
    B --> C{"{controller}/{action}/{id}"}
    C -->|匹配成功| D["调用 UsersController.Get(int id)"]
    C -->|失败| E[返回 404]
```

### 5.5.1 路由参数

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// 启用路由
app.UseRouting();

app.UseEndpoints(endpoints =>
{
    // Eg: files/sample.txt
    endpoints.Map("files/{filename}.{extension}", async context =>
    {
        // 获取路由参数值
        string? fileName = Convert.ToString(context.Request.RouteValues["filename"]);
        string? extension = Convert.ToString(context.Request.RouteValues["extension"]);
        await context.Response.WriteAsync($"In Files: {fileName}.{extension}");
    });
});

app.Run(async context =>
{
    await context.Response.WriteAsync($"No Route Matched at {context.Request.Path}");
});
app.Run();

```

### 5.5.2 默认参数

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// 启用路由
app.UseRouting();

app.UseEndpoints(endpoints =>
{
    // Eg:employee/profile/tom
    // 设置路由参数默认值
    endpoints.Map("employee/profile/{employeename=json}", async context =>
    {
        // 获取路由参数值
        string? employeeName = Convert.ToString(context.Request.RouteValues["employeename"]);
        await context.Response.WriteAsync($"In Employee Profile: {employeeName}");
    });
});

app.Run(async context =>
{
    await context.Response.WriteAsync($"No Route Matched at {context.Request.Path}");
});
app.Run();

```

### 5.5.3 可选参数

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// 启用路由
app.UseRouting();

app.UseEndpoints(endpoints =>
{
    // Eg: products/details/
    // 设置路由可选参数值
    endpoints.Map("products/details/{id?}", async context =>
    {
        // 获取路由参数值
        if (context.Request.RouteValues.ContainsKey("id"))
        {
            int id = Convert.ToInt32(context.Request.RouteValues.ContainsKey("id"));
            await context.Response.WriteAsync($"Products Details: {id}");
        }
        else
        {
            await context.Response.WriteAsync($"Products Details: Id Is Not Supplied");
        }
    });

});

app.Run(async context =>
{
    await context.Response.WriteAsync($"No Route Matched at {context.Request.Path}");
});
app.Run();

```

### 5.5.4 路由约束

![2026-03-28-01-52-50](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-28-01-52-50.svg)

#### 5.5.4.1 常规约束

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// 启用路由
app.UseRouting();

app.UseEndpoints(endpoints =>
{
    // Eg:daily-digest-reporte/2020-12-06
    // 路由参数日期时间约束
    endpoints.Map("/daily-digest-report/{date:datetime}", async context =>
    {
        DateTime date = Convert.ToDateTime(context.Request.RouteValues["date"]);
        await context.Response.WriteAsync($"Daily Digest Report for {date.ToShortDateString()}");
    });

    // Eg:products/856D7C80-519C-4D42-8E4F-E93991D73EFC
    // 路由参数GUID约束
    endpoints.Map("products/{proid:guid}", async context =>
    {
        Guid productId = Guid.Parse(context.Request.RouteValues["proid"].ToString());
        await context.Response.WriteAsync($"Product ID: {productId}");
    });

    // Eg:employee/profile/tom
    // 路由参数字符串长度约束
    endpoints.Map("employee/profile/{employeename:alpha:length(4,10)=json}", async context =>
    {
        string? employeeName = Convert.ToString(context.Request.RouteValues["employeename"]);
        await context.Response.WriteAsync($"In Employee Profile: {employeeName}");
    });

    // Eg:sales-report/2024/jan
    // 路由参数正则约束
    endpoints.Map("sales-report/{year:int:min(1900)}/{month:regex(^(apr|jul|oct|jan)$)}", async context =>
    {
        int year = Convert.ToInt32(context.Request.RouteValues["year"]);
        string? month = Convert.ToString(context.Request.RouteValues["month"]);
        if (month=="apr"||month=="jul"||month=="oct"||month=="jan")
        {
            await context.Response.WriteAsync($"Sales Report for: {year}-{month}");
        }
        else
        {
            await context.Response.WriteAsync($"{month} Is Not Allowed For Sales Report.");
        }
    });

});

app.Run(async context =>
{
    await context.Response.WriteAsync($"No Route Matched at {context.Request.Path}");
});

app.Run();

```

#### 5.5.4.2 自定义约束

- 步骤1：创建自定义约束类（实现接口IRouteConstraint）

```csharp
using System.Text.RegularExpressions;

namespace RoutingExample.CustomConstraints
{
    // Eg:sales-report/{year}/{month}
    public class MonthsCustomConstraint : IRouteConstraint
    {
        public bool Match(HttpContext? httpContext, IRouter? route, string routeKey, RouteValueDictionary values, RouteDirection routeDirection)
        {
            // Check if the route value exists for the specified route key
            // 检查指定路由键对应的路由值是否存在。
            if (!values.ContainsKey(routeKey))
            {
                // If the route value does not exist, return false to indicate that the constraint is not satisfied
                // 如果路由值不存在，则返回 false，表示不满足该约束条件。
                return false; 
            }

            Regex regex = new Regex("^(apr|jul|oct|jan)$", RegexOptions.IgnoreCase);
            string? month = Convert.ToString(values[routeKey]);
            if (regex.IsMatch(month))
            {
                // If the month value matches the regex pattern, return true to indicate that the constraint is satisfied
                // 如果月份值匹配正则表达式模式，则返回 true，表示满足该约束条件。
                return true;
            }
            // If the month value does not match the regex pattern, return false to indicate that the constraint is not satisfied
            // 如果月份值不匹配正则表达式模式，则返回 false，表示不满足该约束条件。
            return false;

        }
    }
}

```

- 步骤2：注册自定义约束服务

```csharp
var builder = WebApplication.CreateBuilder(args);

// 注册路由服务
builder.Services.AddRouting(options =>
{
    options.ConstraintMap.Add("monthsRegex", typeof(RoutingExample.CustomConstraints.MonthsCustomConstraint));
});
var app = builder.Build();
```

- 步骤3：使用自定义约束

```csharp
var builder = WebApplication.CreateBuilder(args);

// 注册路由服务
builder.Services.AddRouting(options =>
{
    options.ConstraintMap.Add("monthsRegex", typeof(RoutingExample.CustomConstraints.MonthsCustomConstraint));
});
var app = builder.Build();

// 启用路由
app.UseRouting();

app.UseEndpoints(endpoints =>
{

    // Eg:sales-report/2024/jan
    // 使用自定义路由约束
    endpoints.Map("sales-report/{year:int:min(1900)}/{month:monthsRegex}", async context =>
    {
        int year = Convert.ToInt32(context.Request.RouteValues["year"]);
        string? month = Convert.ToString(context.Request.RouteValues["month"]);
        if (month == "apr" || month == "jul" || month == "oct" || month == "jan")
        {
            await context.Response.WriteAsync($"Sales Report for: {year}-{month}");
        }
        else
        {
            await context.Response.WriteAsync($"{month} Is Not Allowed For Sales Report.");
        }
    });

});

app.Run(async context =>
{
    await context.Response.WriteAsync($"No Route Matched at {context.Request.Path}");
});

app.Run();

```

## 5.6 路由端点优先级别

![2026-03-28-01-53-08](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-28-01-53-08.svg)

## 5.7 WebRoot

默认的WebRoot目录是“wwwroot”，主要用于存放静态文件，你可以自定义该目录名称（此时原wwwroot目录将以虚拟目录的方式继续存在），也可以启用多个WebRoot目录。

![2026-03-31-20-27-19](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-31-20-27-19.svg)

### 5.7.1 重命名wwwroot目录名称

```csharp
var builder = WebApplication.CreateBuilder(new WebApplicationOptions()
{
    WebRootPath = "myroot" // 自定义静态文件的根目录为 myroot
});
var app = builder.Build();

// 启用静态文件中间件，默认会从 wwwroot 文件夹提供静态文件服务
app.UseStaticFiles();
app.MapGet("/", () => "Hello World!");

app.Run();

```

### 5.7.2 启用多个WebRoot目录

```csharp
var builder = WebApplication.CreateBuilder(new WebApplicationOptions()
{
    WebRootPath = "myroot" // 自定义静态文件的根目录为 myroot
});
var app = builder.Build();

// 启用静态文件中间件
app.UseStaticFiles();
app.UseStaticFiles(new StaticFileOptions()
{
    // 配置另一个静态文件目录 mywebroot，并使用 /static 作为访问前缀
    FileProvider = new Microsoft.Extensions.FileProviders.PhysicalFileProvider(Path.Combine(Directory.GetCurrentDirectory(), "mywebroot")), 
    RequestPath = "/static"
});
app.MapGet("/", () => "Hello World!");

app.Run();
```

# 第6章 控制器和操作结果 Controllers & IActionResult

## 6.1 控制器 Controllers

### 6.1.1 基本定义与继承关系

控制器是包含一组操作方法的类（简言之，控制器是操作方法的集合），其中每个操作方法充当一个端点，可以根据特定URL进行请求响应。

![2026-03-30-21-21-45](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-30-21-21-45.svg)

- 控制器是响应 HTTP 请求的类。
- 推荐继承：ControllerBase（轻量，无 View 依赖，适合 API）。
- 继承 Controller 会自动注入 ViewData、TempData 等 MVC 功能（仅用于 Web 应用）。
- 控制器必须是一个Public类。
- 控制器类名应以Controller结尾，或者使用[Controller]特性对该类进行标记，以方便ASP.NET Core将其识别为控制器类。

### 6.1.2 控制器的使用

- 步骤1：创建控制器

```csharp
[Controller]
public class ProductsController : ControllerBase
{
    // actiion methods here
}
```
> 最佳实践：API 项目使用 ControllerBase，Web 应用可考虑 Controller

- 步骤2：注册控制器

```csharp
builder.Services.AddControllers();
```

将所有控制器添加为IServiceCollection中的服务。这样，当特定的端点需要访问它们时，它们就可以被访问。

- 步骤3：启用控制器

```csharp
app.MapControllers();
```

将所有操作方法添加为端点。因此，无需使用UseEndPoints()方法亚将操作方法添加为端点。

### 6.1.3 控制器的责任

- **接收请求**
从请求中提取数据值，例如查询字符串参数、请求体、请求Cookie、请求头等。

- **调用模型**
调用业务逻辑方法。通常，业务操作以“服务”的形式提供。

- **验证**
验证传入请求的详细信息（查询字符串参数、请求体、请求Cookie、请求头等）。

- **准备响应**
选择要发送给客户端的响应类型，并准备响应（操作结果）。

### 6.1.4 控制器的中枢枢纽 ControllerContext

ControllerContext 是 ASP.NET Core 中用于 封装控制器执行上下文信息的类，它为控制器（Controller）提供了当前 HTTP 请求的完整运行环境。它是 ControllerBase 类的属性，由框架在请求处理过程中自动创建并注入。

#### 6.1.4.1 核心职责

| 职责 | 说明 |
|------|------|
|  请求上下文 | 持有当前 `HttpContext`（请求/响应/会话/用户等） |
|  路由信息 | 包含 `RouteData`，可用于获取路由参数、控制器/动作名 |
|  控制器实例 | 指向当前执行的 `Controller` 实例 |
|  模型绑定上下文 | 支持 `ModelBinder`、`ActionDescriptor` 等绑定机制 |
|  跟踪上下文状态 | 用于中间件、异常处理、过滤器、日志等场景 |

#### 6.1.4.2 主要属性（关键字段）

| 属性 | 类型 | 说明 |
|------|------|------|
| `HttpContext` | `HttpContext` | 请求/响应流水线的核心对象 |
| `RouteData` | `RouteData` | 当前请求对应的路由信息（如 `{controller=Home}`, `{action=Index}`） |
| `Controller` | `Controller` | 当前正在执行的控制器实例 |
| `ActionDescriptor` | `ActionDescriptor` | 当前调用的方法（Action）的元数据（如参数、路由模板） |
| `ModelBindingContext` | `ModelBindingContext` | 模型绑定过程的上下文（可自定义绑定逻辑） |

#### 6.1.4.3 一句话总结

ControllerContext 是 ASP.NET Core 中 控制器执行上下文的“中枢枢纽”，承载着 HTTP 请求、路由、控制器实例、动作元数据等关键信息，是实现高级功能（如绑定、过滤、日志、重定向）的基础依赖。

#### 6.1.4.4 使用示例

- 示例1：

```csharp
public class MyController : ControllerBase
{
    public IActionResult Index()
    {
        var routeId = ControllerContext.RouteData.Values["id"];
        var userName = ControllerContext.HttpContext.User.Identity.Name;

        return Ok(new { 
            routeId, 
            userName,
            action = ControllerContext.ActionDescriptor.RouteValues["action"]
        });
    }
}
```

- 示例2：

```csharp
[Controller]
//Eg: bookstore?bookid=101&isloggedin=true
public class HomeController : Controller
{
    [Route("bookstore")]
    public IActionResult Index()
    {
        if (!Request.Query.ContainsKey("bookid"))
        {
            return BadRequest("Book id is not supplied");
        }

        if (string.IsNullOrEmpty(Convert.ToString(Request.Query["bookid"])))
        {
            return BadRequest("Book id is empty");
        }

        int bookid = Convert.ToInt16(ControllerContext.HttpContext.Request.Query["bookid"]);
        if (bookid <= 0)
        {
            return BadRequest("Book id can't be less than or equal to zero");
        }
        if(bookid > 1000)
        {
            return BadRequest("Book id can't be greater than 1000");
        }

        if (Convert.ToBoolean(Request.Query["isloggedin"])==false)
        {
            return StatusCode(401);
        }

        return Content($"Book id is {bookid}");
    }
}
```

## 6.2 操作结果接口 IActionResult

### 6.2.1 操作结果接口是什么

- 所有 Action 方法必须返回 IActionResult。
- 定义 HTTP 响应行为（状态码、内容、头信息）。
- 并非具体类型，而是接口，实际由各种实现类提供。

### 6.2.2 操作结果接口的主要实现类与用途

IActionResult是所有操作结果类的父接口。通过将返回类型指定为IActionResult，你可以返回IActionResult的任何子类型。

![2026-03-31-13-11-00](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-31-13-11-00.svg)

#### 6.2.2.1 成功响应（Success Responses）

| 类型 | 实现类 | 状态码 | 推荐写法 | 长语法示例 | 安全建议 | 适用场景 |
|------|--------|--------|-----------|-------------|------------|------------|
|  数据返回 | `OkObjectResult` | `200 OK` | `return Ok(data);` | `return new OkObjectResult(data);` | 使用 `Ok()` 而非 `new` | 返回操作成功的数据（如 `UserDto`、`List<Product>`） |
|  无内容 | `NoContentResult` | `204 No Content` | `return NoContent();` | `return new NoContentResult();` | 用于无数据返回的操作 | 通常用于 `DELETE /api/users/1` 成功后的响应 |
|  空响应 | `EmptyResult` | `200 OK` | `return new EmptyResult();` | `return new EmptyResult();` |  不推荐使用 | 极少使用，应替换为 `NoContent()` 或 `Ok()` |

#### 6.2.2.2 错误响应（Error Responses）

| 类型 | 实现类 | 状态码 | 推荐写法 | 长语法示例 | 安全建议 | 适用场景 |
|------|--------|--------|-----------|-------------|------------|------------|
|  模型验证失败 | `BadRequestObjectResult` | `400 Bad Request` | `return BadRequest(ModelState);` | `return new BadRequestObjectResult(ModelState);` |  必须传 `ModelState` | 表单字段缺失、类型不匹配（如 `int Age` 传 `"abc"`） |
|  自定义错误 | `ProblemDetailsResult` | `400` / `429` / `500` | `return Problem(title: "Insufficient funds", detail: "Balance: $2.00");` | `return new ProblemDetailsResult(...);` |  使用 `Problem()`，避免返回纯字符串 | 业务规则错误（如库存不足、余额不足） |
|  资源不存在 | `NotFoundResult` | `404 Not Found` | `return NotFound("User not found");` | `return new NotFoundResult();` |  建议提供明确信息 | 通过 ID 查询资源不存在（如 `GET /api/users/999`） |
|  返回对象 | `NotFoundObjectResult` | `404 Not Found` | `return NotFound(new { error = "not found", id });` | `return new NotFoundObjectResult(...);` |  返回结构化数据 | 适合前端解析错误（避免纯字符串） |

#### 6.2.2.3 创建资源（Created）

| 类型 | 实现类 | 状态码 | 推荐写法 | 长语法示例 | 安全建议 | 适用场景 |
|------|--------|--------|-----------|-------------|------------|------------|
|  创建成功 | `CreatedAtRouteResult` | `201 Created` | `return CreatedAtRoute("GetUser", new { id = 1 }, user);` | `return new CreatedAtRouteResult("GetUser", new { id = 1 }, user);` |  必须指定路由名 | 新建资源（如 `POST /api/users` 成功后） |

> 💡 适用场景：客户提交注册表单 → 返回 201 Created + Location: /api/users/123

#### 6.2.2.4 文件响应（File Responses）

| 类型 | 实现类 | 状态码 | 推荐写法 | 长语法示例 | 安全建议 | 适用场景 |
|------|--------|--------|-----------|-------------|------------|------------|
|  物理文件 | `PhysicalFileResult` | `200 OK` | `return PhysicalFile(path, "application/pdf");` | `return new PhysicalFileResult(path, "application/pdf");` | ❗ 必须校验路径 | 从服务器文件夹返回 `PDF` / `DOC` / `IMG` 等静态文件 |
|  内存文件 | `FileContentResult` | `200 OK` | `return File(bytes, "application/pdf", "report.pdf");` | `return new FileContentResult(bytes, "application/pdf", "report.pdf");` |  支持中文文件名 | 从内存生成文件（如报表导出、压缩包） |
|  流式下载 | `FileStreamResult` | `200 OK` | `return File(stream, "application/zip", "large.zip");` | `return new FileStreamResult(stream, "application/zip");` | ⚠️ 使用 `useAsync: true` | 大文件（>50MB）流式传输（如视频、日志、ZIP 压缩） |

#### 6.2.2.5 重定向（Redirect）

| 类型 | 实现类 | 状态码 | 推荐写法 | 长语法示例 | 安全建议 | 适用场景 |
|------|--------|--------|-----------|-------------|------------|------------|
|  本地跳转 | `LocalRedirectResult` | `302 Found` | `return LocalRedirect("/home/index");` | `return new LocalRedirectResult("/home/index");` |  **唯一推荐** | 表单提交成功后，跳转到本域名页面（如“操作成功”页） |
|  跳转 Action | `RedirectToActionResult` | `302 Found` | `return RedirectToAction("Index", "Home");` | `return new RedirectToActionResult("Index", "Home", null);` |  用 `nameof` 避免硬编码 | 跳转到 MVC 控制器中的 Action 方法 |
|  跳转路由 | `RedirectToRouteResult` | `302 Found` | `return RedirectToRoute("UserRoute", new { id = 1 });` | `return new RedirectToRouteResult(...);` | 🎯 适用于复杂路由 | 按路由名跳转（适合路由重构场景） |
|  永久重定向 | `RedirectResult` | `301 Moved Permanently` | `return RedirectPermanent("https://example.com");` | `return new RedirectResult("https://example.com", true);` |  用于永久变更 | 网站迁移、旧域名跳转、SEO 优化场景 |

#### 6.2.2.6 MVC 视图响应（MVC Mode）
| 类型 | 实现类 | 状态码 | 推荐写法 | 长语法示例 | 安全建议 | 适用场景 |
|------|--------|--------|-----------|-------------|------------|------------|
|  完整视图 | `ViewResult` | `200 OK` | `return View("Index", model);` | `return new ViewResult { ViewName = "Index", Model = model };` | 适用于 MVC 模式 | 返回完整页面（含布局、脚本、CSS） |
|  部分视图 | `PartialViewResult` | `200 OK` | `return PartialView("_Card", model);` | `return new PartialViewResult { ViewName = "_Card", Model = model };` |  用于异步组件加载 | AJAX 动态加载部分内容（如评论列表、分页） |

#### 6.2.2.7 认证与授权 

| 类型 | 实现类 | 状态码 | 推荐写法 | 长语法示例 | 安全建议 | 适用场景 |
|------|--------|--------|-----------|-------------|------------|------------|
|  未认证 | `UnauthorizedResult` | `401 Unauthorized` | `return Unauthorized();` | `return new UnauthorizedResult();` |  用于未登录状态 | 用户未登录但意图访问受保护接口 |
|  无权限 | `ForbidResult` | `403 Forbidden` | `return Forbid();` | `return new ForbidResult();` |  用于权限不足 | 已登录但权限不足（如普通用户访问管理员接口） |
| 🔑 身份验证发起 | `ChallengeResult` | `401 Unauthorized` | `return Challenge("Google");` | `return new ChallengeResult("Google");` |  用于 SSO/OAuth 登录流程 | 触发第三方登录（如“用 Google 登录”） |
| 🔐 注销用户 | `SignOutResult` | `200 OK` | `return SignOut("Cookies");` | `return new SignOutResult("Cookies");` |  必须指定方案名 | 用户点击“退出登录”按钮 |

#### 6.2.2.8 通用工具类

| 类型 | 实现类 | 状态码 | 推荐写法 | 长语法示例 | 安全建议 | 适用场景 |
|------|--------|--------|-----------|-------------|------------|------------|
|  纯文本 | `ContentResult` | `200 OK` | `return Content("<h1>Hi</h1>", "text/html");` | `return new ContentResult { ContentType = "text/html", Content = "<h1>Hi</h1>" };` |  用于返回 HTML / XML | 用于 API 文档、动态响应、调试信息 |
| 🔴 自定义状态码 | `StatusCodeResult` | `503`（可自定义） | `return StatusCode(503, "Service Unavailable");` | `return new StatusCodeResult(503);` | ⚠️ 建议搭配 `Problem()` 使用 | 用于服务维护、限流、协议级状态反馈 |

#### 6.2.2.9 总结：IActionResult 选型最佳实践（新增）

| 使用场景 | 推荐实现类 | 写法示例 |
|----------|------------|------------|
| 返回数据 | `Ok(object)` | `return Ok(user);` |
| 删除成功无返回 | `NoContent()` | `return NoContent();` |
| 输入有误 | `BadRequest(ModelState)` | `return BadRequest(ModelState);` |
| 资源不存在 | `NotFound(message)` | `return NotFound("User not found");` |
| 新建资源 | `CreatedAtRoute(...)` | `return CreatedAtRoute("GetUser", new { id = 1 }, user);` |
| 下载文件 | `File(bytes, contentType, fileName)` | `return File(bytes, "application/pdf", "report.pdf");` |
| 跳转页面 | `LocalRedirect("/path")` | `return LocalRedirect("/home/index");` |
| 登录入口 | `Challenge("Google")` | `return Challenge("Google");` |
| 登出操作 | `SignOut("Cookies")` | `return SignOut("Cookies");` |
| 服务不可用 | `StatusCode(503, "Maintenance")` | `return StatusCode(503, "Service is unavailable");` |

## 6.3 示例：常见 IActionResult 实现类的应用

### 6.3.1 ContentResult

**ContentResult** 可以根据指定的MIME类型表示任何类型的响应。MIME类型表示内容的类型，如text/plain,text/html,application/json,application/xml,application/pdf等。

```csharp
return new ContentResult() { Content = "Hello World", ContentType = "text/plain" };
```

或

```csharp
return Content("Hello World", "text/plain");
```

### 6.3.2 JsonResult

**JsonResult** 可以表示为JavaScript对象表示法(JSON)格式的对象。

```csharp
return new JsonResult(new { Message = "Hello World" });
```

或

```csharp
return Json(new { Message = "Hello World" });
```


### 6.3.3 FileResult

**FileResult** 将文件的内容作为响应发送。

#### 6.3.3.1 VirtualFileResult

表示 WebRoot（默认为 'wwwroot'）文件夹中的一个文件（当文件位于 WebRoot 文件夹中时使用）。

```csharp
return new VirtualFileResult("files/test.pdf", "application/pdf");
```

或

```csharp
return File("files/test.pdf", "application/pdf");
```
 
 #### 6.3.3.2 PhysicalFileResult

 表示不必是项目文件夹的一部分的文件（当文件位于WebRoot文件夹之外时使用）

```csharp
return new PhysicalFileResult(@"C:\files\report.pdf", "application/pdf");
```

或

```csharp
return PhysicalFile(@"C:\files\report.pdf", "application/pdf");
```

#### 6.3.3.3 FileContentResult

表示来自 byte[] 的文件（当需要将来自其他数据源的文件或字节数组的一部分作为响应发送时使用）。

```csharp
return new FileContentResult(System.IO.File.ReadAllBytes("files/test.pdf"), "application/pdf");
```

或

```csharp
return File(System.IO.File.ReadAllBytes("files/test.pdf"), "application/pdf");
```

### 6.3.4 StatusCodeResult

StatusCodeResult发送具有指定状态代码的空响应。

#### 6.3.4.1 StatusCodeResult

表示使用指定状态码的响应（在希望将特定 HTTP 状态码作为响应时使用）。

```csharp
return new StatusCodeResult(500);
```

或

```csharp
return StatusCode(500);
```

#### 6.3.4.2 UnauthoriziedResult

表示使用 HTTP 状态码 '401 Unauthorizied' 的响应（在用户未授权（未登录）时使用）。

```csharp
return new UnauthorizedResult();
```

或

```csharp
return Unauthorized();
```

#### 6.3.4.3 BadRequestResult

表示使用 HTTP 状态码 '400 Bad Request' 的响应（在请求值无效（验证错误）时使用）。

```csharp
 return new BadRequestResult();
```

或

```csharp
return BadRequest();
```

4. ***NotFoundResult***

表示使用 HTTP 状态码 '404 Not Found' 的响应（在请求的信息在服务器上不可用时使用）。

```csharp
return new NotFoundResult();
```

或

```csharp
return NotFound();
```

### 6.3.5 RedirectResults

RedirectResult会向浏览器发送HTTP 302或者HTTP 301响应，以重定向到特定的操作或URL。

#### 6.3.5.1 RedirectToActionResult

表示根据操作名称和控制器名称，从当前操作方法重定向到另一个操作方法的响应。
即重定向到当前应用内的另一个 Action 方法。

 - 302 - Found

```csharp
return new RedirectToActionResult("Index", "Home", new { id = 1 });
```

或

```csharp
return RedirectToAction("Index", "Home", new { id = 1 });
```

- 301 - Moved Permanently

```csharp
return new RedirectToActionResult("Index", "Home", new { id = 1 },true);
```

或

```csharp
return RedirectToActionPermanent("Index", "Home", new { id = 1 });
```

#### 6.3.5.2 LocalRedirectResult

表示根据指定的URL，将当前操作方法重定向到另一个操作方法的响应。
即仅允许重定向到本应用内的 URL（防开放重定向漏洞）。

 - 302 - Found

```csharp
return new LocalRedirectResult("/home");
```

或

```csharp
return LocalRedirect("/home");
```

- 301 - Moved Permanently

```csharp
return new LocalRedirectResult("/home",true);
```

或

```csharp
return LocalRedirectPermanent("/home");
```

#### 6.3.5.3 RedirectResult
表示从当前操作方法重定向到另一个URL（可以是同一Web应用程序内部的，也可以是其他Web应用程序的）。
即重定向到任意 URL（可跨域）。

- 302 - Found

```csharp
return new RedirectResult("https://example.com");
```

或

```csharp
return Redirect("https://example.com");
```

- 301 - Moved Permanently

```csharp
return new RedirectResult("https://example.com",true);
```

或

```csharp
return RedirectPermanent("https://example.com");
```

# 第7章 模型绑定 Model Binding

模型绑定的默认检索顺序：模型绑定是 ASP.NET Core 的一项功能，它从 HTTP 请求中读取值，并将这些值作为参数传递给操作方法。当URL与映射到特定操作方法的特定路由匹配时，模型绑定在执行控制器的操作方法之前自动执行，它尝试按表单字段-请求体-路由数据-查询字符串的顺序取值。

![2026-03-31-21-03-08](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-31-21-03-08.svg)

## 7.1 查询字符串 VS 路由数据 

FromRoute和FromQuery的优先级：在不考虑A表单字段和B请求体的情况下（后面介绍），模型绑定首先从C路由数据FromRoute中获取值，然后从D查询字符串FromQuery中获取值，如果特定参数值不存在于路由数据中，则仅从该操作方法参数检索查询字符串的值。

![2026-03-31-22-51-25](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-03-31-22-51-25.svg)

*代码示例*

```csharp
public class HomeController : Controller
{
    [Route("bookstore/{bookid?}/{isloggedin?}")]
    // 查询字符串(默认低优先级)URL示例: bookstore?bookid=101&isloggedin=true
    // 路由数据(默认高优先级)URL示例: bookstore/110/false?bookid=101&isloggedin=true
    public IActionResult Index(int? bookid, bool? isloggedin)
    {
        if (bookid.HasValue == false)
        {
            return BadRequest("Book id is not supplied or empty.");
        }

        if (bookid <= 0)
        {
            return BadRequest("Book id can't be less than or equal to zero");
        }
        if (bookid > 1000)
        {
            return BadRequest("Book id can't be greater than 1000");
        }

        if (isloggedin == false)
        {
            return StatusCode(401);
        }

        return Content($"Book id is {bookid}","text/plain");
    }
}
```

### 7.1.1 自定义检索顺序 

如果特别需要从查询字符串FromQuery而不是从路由数据FromRoute中检索特定参数值，就得使用FromQuery和FromRoute属性。

- [FromQuery]
```csharp
//仅从查询字符串中获取值
public IActionResult ActionMethodName([FromQuery] type parameter){}
```
- [FromRoute]
```csharp
//仅从路由参数中获取值
public IActionResult ActionMethodName([FromRoute] type parameter){}
```

*代码示例*

```csharp
public class HomeController : Controller
{
    [Route("bookstore/{bookid?}/{isloggedin?}")]
    // 查询字符串(默认低优先级)URL示例: bookstore?bookid=101&isloggedin=true
    // 路由数据(默认高优先级)URL示例: bookstore/110/false?bookid=101&isloggedin=true
    public IActionResult Index([FromQuery] int? bookid, [FromQuery] bool? isloggedin)
    {
        if (bookid.HasValue == false)
        {
            return BadRequest("Book id is not supplied or empty.");
        }

        if (bookid <= 0)
        {
            return BadRequest("Book id can't be less than or equal to zero");
        }
        if (bookid > 1000)
        {
            return BadRequest("Book id can't be greater than 1000");
        }

        if (isloggedin == false)
        {
            return StatusCode(401);
        }

        return Content($"Book id is {bookid}","text/plain");
    }
}
```

## 7.2 表单字段 Form Fields

表单字段是模型绑定过程中的第一优先级。通常，当我们在HTML表单中点击提交按钮时，我们会使用这些表单字段。通常这些字段以两种格式之一添加到请求体中，即form-urlencoded和form-data，其中form-urlencoded是默认格式，比较简单，但form-data则比较复杂。

**form-urlencoded和form-data的区别：**

| 特性 | `application/x-www-form-urlencoded` | `multipart/form-data` |
|------|----------------------------------------|------------------------|
| 内容类型 | `application/x-www-form-urlencoded` | `multipart/form-data` |
| 编码方式 | URL编码方式，键值对形式 | 分块（part）方式，每个场字段有明确的头和内容 |
| 是否支持文件传输 |  不支持 |  支持 |
| 是否支持二进制 |  不支持（只能传输文本） |  支持 |
| 数据结构 | 简单的键值对 | 多个字段可以有相同名称，支持内容类型（如 `image/png`） |
| 使用场景 | 不需要文件上传的表单 | 需要上传文件的表单 |
| 传输数据量 | 受URL长度限制 | 无数据限制（使用流式传输） |
| 添加文件字段是否需要特殊处理 |  不需要 |  需要，通常通过 `<input type="file">` 提交 |
| 编码是否兼容ASCII |  只能发送ASCII文本 |  可以发送任意编码的文本和二进制数据（如UTF-8） |

## 7.3 模型类

在 ASP.NET Core 中，模型 Model 是一个表示你希望从请求中接收和/或发送到响应中的数据结构（作为属性）的类。

![2026-04-10-11-18-54](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-04-10-11-18-54.svg)

### 7.3.1 模型验证 Model Validation

执行模型验证时，它会考虑模型类中添加的所有验证属性。作为操作方法的一部分，你可以获取由模型绑定生成的模型对象，以及由模型验证生成的模型状态和验证错误。

![2026-05-10-00-25-45](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-10-00-25-45.svg)

### 7.3.2 模型状态 ModelState

ModelState是ControllerBase的一个属性（ModelStateDictionary类型对象），它保存了从 HTTP 请求中绑定的模型数据的验证状态。在控制器的所有操作方法中都可用，用于检查验证状态。

**ModelState 的关键属性和方法：**

- ModelState.IsValid: 判断模型是否通过所有验证规则。

- ModelState.ErrorCount: 返回错误数量。

- ModelState.Values 或 ModelState.Keys: 获取所有模型字段的验证错误信息。

- ModelState.AddModelError(): 手动为某个字段添加错误信息。

- ModelState.Clear(): 清除所有的模型状态。通常在后续请求中重置错误信息。

- ModelState.ContainsKey("key"): 判断某个字段是否存在验证错误。

*示例代码*

```csharp
using Microsoft.AspNetCore.Mvc;
using ModelValidationsExample.Models;

namespace ModelValidationsExample.Controllers
{
	// 控制器类 HomeController
    public class HomeController : Controller
    {
        [Route("/register")]
        public IActionResult Index(Person person)
        {
            if (!ModelState.IsValid)
            {
                List<string> errorList = new List<string>();
                
                /*
                foreach (var value in ModelState.Values)
                {
                     foreach (var error in value.Errors)
                     {
                         errorList.Add(error.ErrorMessage);
                     }
                 }
                */
                
                // 上述嵌套foreach循环可以简化为以下LINQ语句
				errorList = ModelState.Values.SelectMany(value => value.Errors).Select(error => error.ErrorMessage).ToList();
				
                string errors = string.Join("\n", errorList);
                return BadRequest(errors);
            }
            return Content($"{person}");
        }

    }
}
```

## 7.4 模型属性的验证规则

模型属性的验证规则，亦称为验证特性或验证属性，本质是一组实现了ValidationAttribute特性的自定义特性类。

### 7.4.1 预定义验证规则

```csharp
using System;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;

namespace ModelValidationsExample.Models;

// 模型类 Person
public class Person
{
    [Required(ErrorMessage = "{0} is required")]
    [DisplayName("Person Name")]
    [StringLength(maximumLength: 100, MinimumLength = 3, ErrorMessage = "{0} must be between {2} and {1} characters long")]
    public string? PersonName { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [EmailAddress(ErrorMessage = "{0} is not a valid email address")]
    public string? Email { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [Phone(ErrorMessage = "{0} is not a valid phone number")]
    public string? Phone { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [StringLength(maximumLength: 100, MinimumLength = 6, ErrorMessage = "{0} must be between {2} and {1} characters long")]
    public string? Password { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [Compare("Password", ErrorMessage = "{0} does not match {1}")]
    [Display(Name = "Confirm Password")]
    public string? ConfirmPassword { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [Range(minimum: 0, maximum: 1000, ErrorMessage = "{0} must be between {1} and {2}")]
    public double? Price { get; set; }

    [ValidateNever]
    public int? Size { get; set; }

    public override string ToString()
    {
        return $"Person Object - PersonName: {PersonName}, Email: {Email}, Phone: {Phone}, Password: {Password}, ConfirmPassword: {ConfirmPassword}, Price: {Price}, Size: {Size}";
    }
}

```

**占位符说明：**

- {0}默认表示MemberName，即属性名称本身，如果指定DisplayName，则表示属性的显示名称
- {1}表示验证规则中的第一个参数
- {2}表示验证规则中的第二个参数

### 7.4.2 自定义验证规则

#### 7.4.2.1 自定义单属性验证规则

```csharp
using System
using System.ComponentModel.DataAnnotations;

namespace ModelValidationsExample.CustomValidators;

/// <summary>
/// 自定义验证属性，用于验证年份是否在指定范围内
/// </summary>
public class MinimumYearValidatorAttribute : ValidationAttribute
{
    public int MinimumYear { get; set; } = 1900;
    public string DefaultErrorMessage { get; set; } = "The {0} should not be earlier than January 1, {1}";

    // 无参构造函数
    public MinimumYearValidatorAttribute()
    {

    }

    // 有参构造函数
    public MinimumYearValidatorAttribute(int minimumYear)
    {
        MinimumYear = minimumYear;
    }

    /// <summary>
    /// 继承自基类ValidationAttritube的IsValid方法作为模型验证的一部分会自动调用
    /// </summary>
    /// <param name="value">需要验证的请求中传入的实际属性值</param>
    /// <param name="validationContext">包含验证的附加信息，包括正在验证的属性的引用以及正在验证的模型对象的引用</param>
    /// <returns>return ValidationResult.Success 或者 return new ValidationResult("error message")</returns>
    protected override ValidationResult? IsValid(object? value, ValidationContext validationContext)
    {
        if (value != null)
        {
            if (value is DateTime dateTime)
            {
                if (dateTime.Year < MinimumYear)
                {
                    return new ValidationResult(string.Format(ErrorMessage ?? DefaultErrorMessage, validationContext.DisplayName, MinimumYear));
                }
                else
                {
                    return ValidationResult.Success;
                }
            }
        }
        return null;
    }
}

```

#### 7.4.2.2 自定义多属性验证规则

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using System.Reflection;

namespace ModelValidationsExample.CustomValidators;

public class DateRangeValidatorAttribute : ValidationAttribute
{
    public string OtherPropertyName { get; set; }
    public DateRangeValidatorAttribute(string otherPropertyName)
    {
        OtherPropertyName = otherPropertyName;
    }

    /// <summary>
    /// 比较两个日期
    /// </summary>
    /// <param name="value">需要验证的属性的值</param>
    /// <param name="validationContext.ObjectType">模型类的类型</param>
    /// <param name="validationContext.ObjectInstance">模型类的实例</param>
    /// <param name="validationContext.DisplayName">属性的显示名称</param>
    /// <param name="validationContext.MemberName">属性的名称</param>
    /// <returns></returns>
    protected override ValidationResult? IsValid(object? value, ValidationContext validationContext)
    {
        if (value != null)
        {
            DateTime toDate = (DateTime)value;
            // 在程序运行过程中通过反射动态地获取模型类的属性
            PropertyInfo? OtherProperty = validationContext.ObjectType.GetProperty(OtherPropertyName);
            if (OtherProperty == null)
            {
                return new ValidationResult(string.Format("Invalid other property name: {0}", OtherPropertyName));
            }
            // 通过反射动态获取属性的值
            var fromDate = OtherProperty.GetValue(validationContext.ObjectInstance);
            if (fromDate == null)
            {
                return new ValidationResult("From date is required");
            }
            if (toDate < (DateTime)fromDate)
            {
                return new ValidationResult(string.Format(ErrorMessage ?? "{0} must be after {1}", validationContext.DisplayName, OtherPropertyName));
            }
        }
        return ValidationResult.Success;
    }
}

```

#### 7.4.2.3 自定义针对特定模型类的验证规则

自定义针对特定模型类的验证规则，需要模型类实现IValidatableObject接口的Validate方法。

```csharp
using System;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using ModelValidationsExample.CustomValidators;

namespace ModelValidationsExample.Models;

// 模型类 Person
public class Person : IValidatableObject
{
    [DisplayName("Date of Birth")]
    [Required(ErrorMessage = "{0} is required")]
    //使用自定义验证规则MinmumYearValidator
    [MinimumYearValidator(MinimumYear = 1949, ErrorMessage = "The {0} should not be earlier than January 1, {1}")]
    public DateTime? DateOfBirth { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [DisplayName("From Date")]
    public DateTime? FromDate { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [DisplayName("To Date")]
    //使用自定义验证规则DateRangeValidator
    [DateRangeValidator("FromDate", ErrorMessage = "{0} must be after {1}")]
    public DateTime? ToDate { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    public int? Age { get; set; }

    public override string ToString()
    {
        return $"Person Object - DateOfBirth: {DateOfBirth}, FromDate: {FromDate}, ToDate: {ToDate}, Age: {Age}";
    }

    //自定义特定模型类的属性验证（实现IValidatableObject的Validate方法）
    public IEnumerable<ValidationResult> Validate(ValidationContext validationContext)
    {
        if (DateOfBirth.HasValue == false && Age.HasValue == false)
        {
            yield return new ValidationResult("Either Date of Birth or Age must be provided.", new[] { nameof(DateOfBirth), nameof(Age) });
        }
    }
}
```

## 7.5 Bind和BindNever

### 7.5.1 过滤绑定 Bind

过滤绑定：默认情况下，在模型绑定中，模型类的所有属性都会被绑定，但是，如果你使用Bind并指定要绑定的属性列表，只有这些属性会被包含在绑定中，而其余属性将被跳过。Bind属性的好处是你可以避免过度提交不需要的属性。

```csharp
using Microsoft.AspNetCore.Mvc;
using ModelValidationsExample.Models;

namespace ModelValidationsExample.Controllers
{
	// 控制器类 HomeController
    public class HomeController : Controller
    {
        [Route("/register")]
        //Bind指定模型类属性
        public IActionResult Index([Bind(nameof(Person.PersonName),nameof(Person.Email),nameof(Person.Phone),nameof(Person.Password),nameof(Person.ConfirmPassword))]Person person)
        {
            if (!ModelState.IsValid)
            {
                List<string> errorList = new List<string>();
                
				errorList = ModelState.Values.SelectMany(value => value.Errors).Select(error => error.ErrorMessage).ToList();
				
                string errors = string.Join("\n", errorList);
                return BadRequest(errors);
            }
            return Content($"{person}");
        }

    }
}
```

### 7.5.2 豁免绑定 BindNever

豁免绑定：有时我们需要绑定模型类中除个别属性外的其余所有属性，此时可以在模型类中使用BindNever特性。

```csharp
using System;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;

namespace ModelValidationsExample.Models;

// 模型类 Person
public class Person
{
    [Required(ErrorMessage = "{0} is required")]
    [DisplayName("Person Name")]
    [StringLength(maximumLength: 100, MinimumLength = 3, ErrorMessage = "{0} must be between {2} and {1} characters long")]
    public string? PersonName { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [EmailAddress(ErrorMessage = "{0} is not a valid email address")]
    public string? Email { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [Phone(ErrorMessage = "{0} is not a valid phone number")]
    public string? Phone { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [StringLength(maximumLength: 100, MinimumLength = 6, ErrorMessage = "{0} must be between {2} and {1} characters long")]
    public string? Password { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [Compare("Password", ErrorMessage = "{0} does not match {1}")]
    [Display(Name = "Confirm Password")]
    public string? ConfirmPassword { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [Range(minimum: 0, maximum: 1000, ErrorMessage = "{0} must be between {1} and {2}")]
    public double? Price { get; set; }

	//豁免绑定或者排除绑定
    [ValidateNever]
    public int? Size { get; set; }

    public override string ToString()
    {
        return $"Person Object - PersonName: {PersonName}, Email: {Email}, Phone: {Phone}, Password: {Password}, ConfirmPassword: {ConfirmPassword}, Price: {Price}, Size: {Size}";
    }
}
```

## 7.6 请求体模型绑定 FromBody

当我们主要想接收JSON数据或者XML数据以及其他自定义数据格式时，必须在操作方法的模型参数上使用FromBody属性，以便启用**输入格式化器**将请求体解析为指定的模型对象。

![2026-05-14-22-26-12](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-14-22-26-12.svg)

### 7.6.1 输入格式化程序 Input Formatters

输入格式化器是ASP.NET Core中的内部类，用于将请求体转换或转换为模型对象。例如请求体包含JSON数据且请求头中的内容类型为application/json时，JSON输入格式化器将自动启用，它从请求体读取JSON数据并将其转换为模型对象。同样，如果请求体包含XML数据且请求头中的内容类型为application/xml，则XML序列化输入格式化器将自动启用，然后它读取XML数据将将其转换为模型对象。

![2026-05-14-22-26-27](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-14-22-26-27.svg)

### 7.6.2 JSON序列化输入格式化器

#### 7.6.2.1 启用JSON格式化器

默认情况下，ASP.NET 控制器仅有一种输入格式化器，即JSON输入格式化器，因此无需手动将JSON输入格式化器添加到控制器，它默认就能读取请求体中的JSON数据。

#### 7.6.2.2 JSON数据

```json
{
  "PersonName": "ankium",
  "Email": "sudons@msn.cn",
  "Phone": "15083829025",
  "Password": "123456",
  "Confirmpassword": "123456",
  "price": 188,
  "Size": 1225
}
```

#### 7.6.2.3 JSON解析

```csharp
using Microsoft.AspNetCore.Mvc;
using ModelValidationsExample.Models;

namespace ModelValidationsExample.Controllers
{
	// 控制器类 HomeController
    public class HomeController : Controller
    {
        [Route("/register")]
        // 向模型参数添加FromBody属性，启用JSON输入格式化器以将JSON数据解析为模型对象
        public IActionResult Index([FromBody]Person person)
        {
            if (!ModelState.IsValid)
            {
                List<string> errorList = new List<string>();
                
				errorList = ModelState.Values.SelectMany(value => value.Errors).Select(error => error.ErrorMessage).ToList();
				
                string errors = string.Join("\n", errorList);
                return BadRequest(errors);
            }
            return Content($"{person}");
        }

    }
}
```

#### 7.6.3 XML序列化输入格式化器

如果想要使XML正常工作，即我们要从请求体中读取XML数据，则必须手动为控制器添加XML序列化输入格式化器。

#### 7.6.3.1 启用XML格式化器
```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
// 添加XML序列化格式化器
builder.Services.AddControllers().AddXmlSerializerFormatters();
var app = builder.Build();

app.UseStaticFiles();
app.UseRouting();
app.MapControllers();

app.Run();
```

#### 7.6.3.2 XML数据

```XML
<Person>
  <PersonName>John Doe</PersonName>
  <Email>john.doe@example.com</Email>
  <Phone>123-456-7890</Phone>
  <Password>momo123</Password>
  <ConfirmPassword>momo123</ConfirmPassword>
</Person>
```

#### 7.6.3.3 XML解析

```csharp
using Microsoft.AspNetCore.Mvc;
using ModelValidationsExample.Models;

namespace ModelValidationsExample.Controllers
{
	// 控制器类 HomeController
    public class HomeController : Controller
    {
        [Route("/register")]
        // 向模型参数添加FromBody属性，启用XML输入格式化器以将XML数据解析为模型对象
        public IActionResult Index([FromBody]Person person)
        {
            if (!ModelState.IsValid)
            {
                List<string> errorList = new List<string>();
                
				errorList = ModelState.Values.SelectMany(value => value.Errors).Select(error => error.ErrorMessage).ToList();
				
                string errors = string.Join("\n", errorList);
                return BadRequest(errors);
            }
            return Content($"{person}");
        }

    }
}
```

## 7.7 自定义模型绑定器

当你需要在模型绑定期间执行某些复杂的逻辑时，尤其是对内置数据类型以外的数据类型执行复杂操作时，必须创建自定义模型绑定器 Custom Model Binder。这意味着你将创建自己的模型绑定，而不是使用默认的模型绑定，并且可以在整个项目的多个地方重用它。例如，当用户在请求中提交了名字和姓氏时，我们需要将其连接成一个字符串，即放入PersonName属性中时，或者用户分别提交了年、月、日，我们需要将其组合成一个日期值时，对于这种类型的复杂操作，在实际项目中必须创建自定义的模型绑定器。

### 7.7.1 使用自定义模型绑定器

#### 7.7.1.1 自定义模型类

```csharp
using System;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using ModelValidationsExample.CustomValidators;

namespace ModelValidationsExample.Models;

// 模型类 Person
public class Person
{
    [Required(ErrorMessage = "{0} is required")]
    [DisplayName("Person Name")]
    [StringLength(maximumLength: 100, MinimumLength = 3, ErrorMessage = "{0} must be between {2} and {1} characters long")]
    public string? PersonName { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [EmailAddress(ErrorMessage = "{0} is not a valid email address")]
    public string? Email { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [Phone(ErrorMessage = "{0} is not a valid phone number")]
    public string? Phone { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [StringLength(maximumLength: 100, MinimumLength = 6, ErrorMessage = "{0} must be between {2} and {1} characters long")]
    public string? Password { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [Compare("Password", ErrorMessage = "{0} does not match {1}")]
    [Display(Name = "Confirm Password")]
    public string? ConfirmPassword { get; set; }

    [Required(ErrorMessage = "{0} is required")]
    [Range(minimum: 0, maximum: 1000, ErrorMessage = "{0} must be between {1} and {2}")]
    public double? Price { get; set; }

    [BindNever]
    public int Size { get; set; }

    public override string ToString()
    {
        return $"Person Object - Name: {PersonName}, Email: {Email}, Phone: {Phone}";
    }

}
```

#### 7.7.1.2 自定义模型绑定器

```csharp
using System;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using ModelValidationsExample.Models;

namespace ModelValidationsExample.CustomModelBinders;

public class PersonModelBinder : IModelBinder
{
    public Task BindModelAsync(ModelBindingContext bindingContext)
    {
        // 创建模型对象
        Person person = new Person();

        // FirstName and LastName
        if (bindingContext.ValueProvider.GetValue("FirstName").Length > 0)
        {
            // 在用户提交的请求中可能会有多个同名参数标签，因此需要提取FirstValue
            person.PersonName = bindingContext.ValueProvider.GetValue("FirstName").FirstValue;
            if (bindingContext.ValueProvider.GetValue("LastName").Length > 0)
            {
                person.PersonName += " " + bindingContext.ValueProvider.GetValue("LastName").FirstValue;
            }
        }

        //Email
        if (bindingContext.ValueProvider.GetValue("Email").Length > 0)
        {
            person.Email = bindingContext.ValueProvider.GetValue("Email").FirstValue;
        }

        //Phone
        if (bindingContext.ValueProvider.GetValue("Phone").Length > 0)
        {
            person.Phone = bindingContext.ValueProvider.GetValue("Phone").FirstValue;
        }

        //Password
        if (bindingContext.ValueProvider.GetValue("Password").Length > 0)
        {
            person.Password = bindingContext.ValueProvider.GetValue("Password").FirstValue;
        }

        //ConfirmPassword
        if (bindingContext.ValueProvider.GetValue("ConfirmPassword").Length > 0)
        {
            person.ConfirmPassword = bindingContext.ValueProvider.GetValue("ConfirmPassword").FirstValue;
        }

        //Price
        if (bindingContext.ValueProvider.GetValue("Price").Length > 0)
        {
            person.Price = Convert.ToDouble(bindingContext.ValueProvider.GetValue("Price").FirstValue);
        }

        // 返回模型对象
        bindingContext.Result = ModelBindingResult.Success(person);
        return Task.CompletedTask;
    }
}
```

#### 7.7.1.3 在控制器指定自定义模型绑定器

```csharp
using Microsoft.AspNetCore.Mvc;
using ModelValidationsExample.Models;
using ModelValidationsExample.CustomModelBinders;

namespace ModelValidationsExample.Controllers
{
	// 控制器类 HomeController
    public class HomeController : Controller
    {
        /// <summary>
        /// 通过ModelBinder指定自定义模型绑定器PersonModelBinder，这意味着在运行时一旦收到请求，它将自动调用我们的CustomModelBinder，而不是执行默认或者内置的模型绑定功能。
        /// </summary>
        /// <param name="FromBody">指示参数应从请求正文中读取</param>
        /// <param name="ModelBinder">指示应使用自定义模型绑定器</param>
        /// <param name="BinderType">指定模型绑定器的类型</param>
        /// <param name="PersonModelBinder">自定义模型绑定器</param>
        /// <param name="person">模型对象参数</param>
        /// <returns></returns>
        [Route("/register")]
        public IActionResult Index([FromBody][ModelBinder(BinderType = typeof(PersonModelBinder))] Person person)
        {
            if (!ModelState.IsValid)
            {
                List<string> errorList = new List<string>();
                
				errorList = ModelState.Values.SelectMany(value => value.Errors).Select(error => error.ErrorMessage).ToList();
				
                string errors = string.Join("\n", errorList);
                return BadRequest(errors);
            }
            return Content($"{person}");
        }

    }
}
```

### 7.7.2 模型绑定提供程序

如果我们需要在所有 **使用同一个模型类** 的操作方法中 **使用相同的自定义模型绑定器**，此时可以通过使用绑定器提供程序(Binder Provider)来全局声明它。可以创建一个自定义模型绑定器提供程序，然后返回已经创建的模型绑定器类的类型，这样，只要在操作方法参数中使用了特定类型的模型类，整个项目中都会全局启用此设置。这意味着，任何具有同一个模型类型参数的操作方法都将使用指定的模型绑定器。也就是说，我们不需要在每个操作方法中显式编写模型绑定器[ModelBinder(BinderType=typeof(ModelBinder))]，这才是优势所在。

#### 7.7.2.1 自定义模型绑定器提供程序

```csharp
using System;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ModelBinding.Binders;
using ModelValidationsExample.Models;

namespace ModelValidationsExample.CustomModelBinders;

// 用于处理Person模型绑定的自定义模型绑定提供程序
public class PersonBinderProvider : IModelBinderProvider
{
    // 获取模型绑定器
    public IModelBinder? GetBinder(ModelBinderProviderContext context)
    {
        if (context.Metadata.ModelType==typeof(Person))
        {
            return new BinderTypeModelBinder(typeof(PersonModelBinder));
        }
        return null;
    }
}

```

#### 7.7.2.2 注册模型绑定器提供程序
```csharp
using ModelValidationsExample.CustomModelBinders;

var builder = WebApplication.CreateBuilder(args);

// 注册模型绑定器提供程序
builder.Services.AddControllers(option =>
{
    option.ModelBinderProviders.Insert(0, new PersonBinderProvider());
});
var app = builder.Build();

app.UseStaticFiles();
app.UseRouting();
app.MapControllers();

app.Run();
```

#### 7.7.2.3 模型绑定器提供程序自动工作

```csharp
using Microsoft.AspNetCore.Mvc;
using ModelValidationsExample.Models;
using ModelValidationsExample.CustomModelBinders;

namespace ModelValidationsExample.Controllers
{
	// 控制器类 HomeController
    public class HomeController : Controller
    {
        // 模型绑定器提供程序自动为操作方法中的Person模型类参数全局应用自定义模型绑定器PersonModelBinder
        [Route("/register")]
        public IActionResult Index(Person person)
        {
            if (!ModelState.IsValid)
            {
                List<string> errorList = new List<string>();
                
				errorList = ModelState.Values.SelectMany(value => value.Errors).Select(error => error.ErrorMessage).ToList();
				
                string errors = string.Join("\n", errorList);
                return BadRequest(errors);
            }
            return Content($"{person}");
        }

    }
}
```

## 7.8 集合绑定

使用集合绑定，内置模型绑定与集合一起工作。在实际项目中，当我们想要接收多个值时，例如多个电话号码或者多个电子邮件，都可以使用集合绑定。在模型类的属性中可以使用列表、集合或者数组以接收数据，但在请求参数提交时则需要以数组下标方式提交数据。

### 7.8.1 请求参数数组

```csharp
Hobbies[0]="Listen To Music"
Hobbies[1]="Play Basketball"
```

### 7.8.2 集合绑定属性

```csharp
using System.ComponentModel.DataAnnotations;

namespace ModelValidationsExample.Models;

// 模型类 Person
public class Person
{
    //集合绑定属性
    [Required(ErrorMessage = "{0} is required")]
    public List<string?> Hobbies { get; set; } = new List<string?>();

    public override string ToString()
    {
        return $"Person Object - Hobbies: {string.Join(", ", Hobbies)}";
    }

}
```

## 7.9 请求头模型绑定 FromHeader

![2026-05-14-22-27-02](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-14-22-27-02.svg)

### 7.9.1 读取请求头的传统方式
```csharp
using Microsoft.AspNetCore.Mvc;
using ModelValidationsExample.Models;
using ModelValidationsExample.CustomModelBinders;

namespace ModelValidationsExample.Controllers
{
    public class HomeController : Controller
    {
        [Route("/register")]
        public IActionResult Index(Person person)
        {
            if (!ModelState.IsValid)
            {
                List<string> errorList = new List<string>();

                errorList = ModelState.Values.SelectMany(value => value.Errors).Select(error => error.ErrorMessage).ToList();

                string errors = string.Join("\n", errorList);
                return BadRequest(errors);
            }
            //读取请求头的传统方式
            string? acceptLanguage = ControllerContext.HttpContext.Request.Headers["Accept-Language"];
            return Content($"{person},{acceptLanguage}");
        }

    }
}
```

### 7.9.2 FromHeader属性从请求头中读取值

```csharp
using Microsoft.AspNetCore.Mvc;
using ModelValidationsExample.Models;
using ModelValidationsExample.CustomModelBinders;

namespace ModelValidationsExample.Controllers
{
    public class HomeController : Controller
    {
        // FromHeader属性从请求头中读取值
        [Route("/register")]
        public IActionResult Index(Person person, [FromHeader(Name = "User-Agent")] string? userAgent)
        {
            if (!ModelState.IsValid)
            {
                List<string> errorList = new List<string>();

                errorList = ModelState.Values.SelectMany(value => value.Errors).Select(error => error.ErrorMessage).ToList();

                string errors = string.Join("\n", errorList);
                return BadRequest(errors);
            }
            //读取请求头的传统方式
            string? acceptLanguage = ControllerContext.HttpContext.Request.Headers["Accept-Language"];
            return Content($"{person},{userAgent},{acceptLanguage}");
        }

    }
}
```

# 第8章 视图 Razor 

## 8.1 MVC架构模式

MVC（Model-View-Controller）架构模式是一种将应用程序分为模型（数据处理）、视图（用户界面）和控制器（业务逻辑处理）三个相互分离的部分的设计模式，以实现清晰的职责划分和更好的可维护性。

![2026-05-25-22-17-48](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-17-48.png)

![2026-05-25-22-18-15](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-18-15.png)


### 8.1.1 MVC的职责

![2026-05-25-22-22-42](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-22-42.png)

1. Controller

    - 接收HTTP请求数据
    - 调用业务模型以执行业务逻辑

2. Business Model

    - 接收来自控制器的输入数据
    - 执行诸如从数据库中检索/插入数据等业务操作
    - 将数据库数据发送回控制器

3. Controller

    - 创建ViewModel对象并将其数据填充到其属性中
    - 选择一个视图并调用它，同时将ViewModel的对象传递给视图

4. View

    - 从控制器接收ViewModel对象
    - 访问ViewModel的属性以在HTML代码中渲染数据
    - 视图渲染完成后，渲染后的视图结果将作为响应发送

### 8.1.2 MVC架构模式的优势/目标

![2026-05-25-22-38-17](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-38-17.png)

清晰的职责分离：

- 每个组件（模型、视图和控制器）都只负责一项职责。
- 识别和修复错误将会变得容易。
- 每个组件（模型、视图和控制器）都可以独立开发。
- 在实际应用中，视图和控制器都依赖于模型。模型并不依赖于视图或控制器。这是“干净分离”模式的关键优势之一，这种分离使得模型能够独立构建和测试。
- 单元测试每个单独的组件会更容易。

## 8.2 视图 View

在ASP.NET Core中，视图是一个负责包含设计逻辑和表示逻辑的网页。

![2026-05-25-22-38-55](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-38-55.png)

表示逻辑可以是HTML或C#形式，HTML代码称为客户端代码，C#代码称为服务器端代码。这意味着，在服务器端C#代码执行，视图的结果将作为响应发送到浏览器，然后在客户端浏览器上HTML代码执行。

### 8.2.1 视图的原理

Razor 是 ASP.NET Core 中用于构建网页内容的服务器端视图引擎，它将 C# 代码和 HTML 混合在一起，实现动态网页渲染。它在服务器端编译为 C# 类，执行后返回 HTML 内容给客户端。

![2026-05-25-22-40-30](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-40-30.png)

核心思想是：代码即模板，允许在 HTML 文件中嵌入 C# 代码，实现动态内容的生成。

### 8.2.2 视图的保存路径

Razor 视图通常位于项目的 Views 文件夹下，根据控制器路径自动匹配对应的视图文件。

```csharp
/Views
  /Home
    Index.cshtml
  /Shared
    _Layout.cshtml
    _Partial.cshtml
    _ViewStart.cshtml
    _ViewImports.cshtml
```
- **Index.cshtml**：对应该控制器的默认视图（如 HomeController 的 Index 动作）。
- **Shared 文件夹**：存放可被多个视图复用的共享视图和布局视图（如 _Layout.cshtml）。
- **_ViewStart.cshtml**：用于设置默认的布局文件（用于为同一文件夹中的多个视图指定公共布局视图）。
- **_ViewImports.cshtml**：用于定义命名空间、HTML 帮助器等全局可用的 Razor 语法。


![2026-05-25-23-19-10](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-19-10.png)

![2026-05-25-23-19-32](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-19-32.png)



### 8.2.3 视图的语法

Razor 模板的语法主要是 HTML 混合 C# 代码，使用 **@** 符号进行切换。

**核心语法：**

- **@Model**：访问模型数据
- **@{ ... }**：内联 C# 代码块
- **@using**：引入命名空间
- **@if、@for、@foreach、@for**：条件/循环语句
- **@helper**：定义辅助方法（C# 6 以后不建议使用，可用 Tag Helpers 替代）
- **@section**：定义布局中的内容区块
- **@await**：用于异步调用视图组件或部分视图

![2026-05-25-22-43-04](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-43-04.png)

![2026-05-25-22-43-18](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-43-18.png)

![2026-05-25-22-43-31](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-43-31.png)

![2026-05-25-22-43-47](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-43-47.png)

![2026-05-25-22-44-05](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-44-05.png)

![2026-05-25-22-44-23](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-44-23.png)

![2026-05-25-22-44-47](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-44-47.png)

![2026-05-25-22-45-15](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-45-15.png)

### 8.2.4 从控制器向视图传递数据的方式

#### 8.2.4.1 ViewData

ViewData 是一个字典对象，在接收请求时会自动创建，并在向客户端发送响应前自动删除。它主要用于将控制器中的数据发送到视图。

![2026-05-25-22-45-34](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-45-34.png)

![2026-05-25-22-45-55](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-45-55.png)

![2026-05-25-22-46-13](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-46-13.png)

通过 ViewData 字典传递数据，是动态的。ViewData 只在当前 Action 中有效，生命周期和 View 相同。

```csharp
ViewData["Message"] = "Hello from controller!";
```

#### 8.2.4.2 ViewBag

是 ViewData 的动态属性封装（使用同一个字典集合），更灵活，但不推荐用于复杂数据。

![2026-05-25-22-47-18](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-47-18.png)

![2026-05-25-22-47-30](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-47-30.png)

![2026-05-25-22-47-53](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-47-53.png)

![2026-05-25-22-48-23](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-22-48-23.png)

ViewBag 是 MVC3 新增语法，ViewBag 不再是字典的键值对结构，而是 dynamic 动态类型，它会在程序运行的时候动态解析。

```csharp
ViewBag.Message = "Hello from controller!";
```

#### 8.2.4.3 强类型模型（Model）

使用模型类，并通过 @model 指定类型。

控制器：

```csharp
public IActionResult Index()
{
    var model = new MyModel { Name = "John", Age = 25 };
    return View(model);
}
```

Razor页面:

```HTML
@model MyModel
<h3>@Model.Name</h3>
```

#### 8.2.4.4 TempData

用于短生命周期的临时数据传递，通常用于页面跳转时的回传数据。TempData  的数据至多只能经过一次Controller传递，并且每个元素至多只能被访问一次，访问以后，自动被删除。

```csharp
TempData["Message"] = "Temporary message";
```

#### 8.2.4.5 通过 ViewBag 或 ViewData 的属性进行回传

控制器：

```csharp
public IActionResult Details()
{
    var data = new { Name = "Alice", Age = 28 };
    return View(data);
}
```

Razor页面：

```HTML
<p>Name: @ViewData["Name"]</p>
```

## 8.3 常见视图类型

| 类型                     | 说明                                 | 示例                                            |
| ---------------------- | ---------------------------------- | --------------------------------------------- |
| **页面视图**（Page View）    | 默认视图，用于显示页面内容                      | `Index.cshtml`                                |
| **强类型视图**              | 强类型视图是绑定到指定模型类的视图                  | `PersonModelView.cshtml`                      |
| **共享视图**               | 用于复用部分视图内容，如 `_Partial.cshtml`     | `_Partial.cshtml`                             |
| **布局视图**               | 包含通用结构（如页眉、页脚），其他视图通过 `@layout` 引用 | `_Layout.cshtml`                              |
| **部分视图**（Partial View） | 用于渲染小型模板，通常在页面或布局中嵌入               | `@Html.Partial("_Partial")`                   |
| **视图组件**               | 封装可重用的内容，可独立调用                     | `@await Component.InvokeAsync("MyComponent")` |

### 8.3.1 页面视图

页面视图即控制器中的操作方法所对应的普通视图。

### 8.3.2 强类型视图

强类型视图是绑定到指定模型类的视图。它主要用于在视图中方便地访问**模型对象** 或 **模型集合**。

![2026-05-27-23-50-16](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-27-23-50-16.png)

#### 8.3.2.1 包装模型

![2026-05-25-23-12-51](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-12-51.png)

在ASP.NET Core中，强类型视图只能绑定到单一模型。但有时确实需要在同一视图中访问来自多个模型的数据，此时可以创建一个包含多个模型数据的包装模型。

#### 8.3.2.2 强类型视图的好处

![2026-05-25-23-13-11](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-13-11.png)

1. 在强类型视图中，访问模型属性时您仍然可以获得智能感知，因为 **@model** 指令中已经指定了模型类的类型。 

2. 属性名称在编译时进行检查；在强类型视图中，如果属性拼写错误或不存在，会显示错误信息。 

3. 在强类型视图中，每个视图将只对应一个模型。 

4. 在视图中可以轻松识别正在访问的模型。

#### 8.3.2.3 控制器中调用视图的辅助方法

![2026-05-25-23-13-37](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-13-37.png)

- return View();

```csharp
// View name is the same name as the current action method.
// 视图名称与当前操作方法的名称相同。
return View();
```

- return View(object Model);

```csharp
// View name is the same name as the current action method & the view can be a strongly-typed view to receive the supplied model object.
// 视图名称与当前操作方法的名称相同，并且该视图可以是强类型视图以接收提供的模型对象。
return View(object Model);
```

- return View(string ViewName);

```csharp
// View name is explicitly specified.
// 视图名称已明确指定。
return View(string ViewName);
```

- return View(string ViewName,object Model);

```csharp
// View name is explicitly specified & the view can be a strongly-typed view to receive the supplied model object.
// 视图名称是显式指定的，并且视图可以是强类型视图以接收所提供的模型对象。
return View(string ViewName,object Model);
```

### 8.3.3 共享视图

如果你将视图放置在"Views"文件夹中的"Shared"文件夹里，那么该视图可以从整个应用程序的任何控制器中访问。这意味着该视图成为共享视图。

![2026-05-25-23-19-46](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-19-46.png)

![2026-05-25-23-20-05](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-20-05.png)

### 8.3.4 布局视图

![2026-05-25-23-23-25](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-23-25.png)

在ASP.NET Core中，布局视图是一个负责包含所有视图共用的呈现逻辑的网页。常见于页眉、页脚、侧边栏等。共用内容被放置在布局视图中，并在每个视图中重复使用。建议为所有布局视图添加下划线前缀（区分普通视图），并建议将它们放置在Views的Shared文件夹中（因为Shared文件夹中存在的任何视图都变为全局公共的，这意味着在整个项目中从任何视图全局可访问）。

#### 8.3.4.1 调用布局视图

@RenderBody：RenderBody是一个特殊方法，只能在布局视图内部使用，用于表示视图的实际内容。

#### 8.3.4.2 布局视图中的ViewData

![2026-05-25-23-23-49](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-23-49.png)

![2026-05-25-23-24-04](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-24-04.png)

@ViewData：考虑到视图的调用顺序一般为_ViewImport.cshtml-_ViewStart.cshtml-View.cshtml-_Layout.cshtml，因此ViewData值的传递顺序为控制器——视图——布局视图。

#### 8.3.4.3 动态布局视图

动态布局视图本质是根据条件判断调用哪个布局视图。

```csharp
@{
 ViewData["Title"] = "Search Products";
 if (ViewBag.ProductID != null)
 {
     Layout = "~/Views/Shared/_ProductsLayout.cshtml";
 }
}
```

#### 8.3.4.4 布局视图区域

- 定义布局视图区域

```csharp
@section footer_section
{
    <p>Contact support: 98348734873984734</p>
}
```
- 渲染布局视图区域

```csharp
@RenderSection("footer_section", false)
```
@RenderSection：在布局页面中，呈现名为 footer_section 的区段的内容。

![2026-05-25-23-24-45](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-24-45.png)

#### 8.3.4.5 嵌套布局视图

嵌套布局视图的含义是将一个布局视图应用于另一个布局视图。如布局视图_LayoutA.cshtml和布局视图_LayoutB.cshtml共享应用了主布局视图_MasterLayout.cshtml，此时可以通过如下代码在布局视图_LayoutA.cshtml和布局视图_LayoutB.cshtml中指定主布局视图：

```csharp
@{
    Layout="~/Views/Shared/_MasterLayout.cshtml";
}
```

![2026-05-25-23-24-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-24-58.png)

### 8.3.5 部分视图

部分视图是一个无法由控制器单独调用的 Razor 标记文件（.cshtml），但可以在同一 Web 应用程序中的任何视图中的任何位置调用多次。建议为所有部分视图添加下划线前缀（区分普通视图），并建议将它们放置在Views的Shared文件夹中（因为Shared文件夹中存在的任何视图都变为全局公共的，这意味着在整个项目中从任何视图全局可访问）。

![2026-05-25-23-25-54](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-25-54.png)


#### 8.3.5.1 创建并调用部分视图

![2026-05-25-23-26-31](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-26-31.png)

我们在创建部分视图(部分视图也是一个视图)后，可以通过以下三种方式调用部分视图：

- 方法1:返回内容（以IHtmlContent形式返回HTML内容）到父视图（在运行时，部分视图的内容将成为上级调用视图的一部分），可用变量接收返回内容。

```HTML
@addTagHelper "*, Microsoft.AspNetCore.Mvc.TagHelpers"

<partial name="partial view name" />
```

- 方法2:返回内容（以IHtmlContent形式返回HTML内容）到父视图（在运行时，部分视图的内容将成为上级调用视图的一部分），可用变量接收返回内容。

```csharp
@addTagHelper "*, Microsoft.AspNetCore.Mvc.TagHelpers"

@await Html.PartialAsync("partial view name")
```

- 方法3:RenderPartialAsync方法应该在代码块中调用，但它不是将部分视图的内容返回到父视图，而是直接将内容流式传输到浏览器。对于大规模代码中的性能优化，建议使用RenderPartialAsync方式以调用部分视图，但其返回类型为Void，不可用变量接收返回内容。

```csharp
@addTagHelper "*, Microsoft.AspNetCore.Mvc.TagHelpers"

@{
    await Html.RenderPartialAsync("partial view name");
}
```

#### 8.3.5.2 带有ViewData的部分视图

- 提供默认ViewData对象

![2026-05-25-23-26-45](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-26-45.png)

调用部分视图时，可以使用ViewData对象从视图向部分视图提供数据（类似从控制器向视图传递数据），不同的是，**在视图中调用分部视图时，ASP.NET Core 会自动将现有ViewData对象的副本提供给部分视图**。这意味着修改部分视图中的ViewData对象内容，只会影响该部分视图本身，不会影响父视图的中ViewData对象。

- 提供特定ViewData对象

![2026-05-25-23-27-03](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-27-03.png)

除了提供默认ViewData对象外，还可以在调用部分视图时提供自定义的ViewDataDictionary对象（ViewData的父类），而不是将完整的默认ViewData对象发送到部分视图。

```csharp
@addTagHelper "*, Microsoft.AspNetCore.Mvc.TagHelpers"

@{
 ViewDataDictionary? myViewData = new ViewDataDictionary(ViewData);

 myViewData["ListTitle"] = "Countries";
 myViewData["ListItems"] = new List<string>() {
        "China",
        "Canada",
        "USA",
        "Germany",
        "India"
      };
}

@* Render partial view with ViewData *@
<div class="box">
 <partial name="_ListPartialView" view-data="myViewData" />
</div>

@* Alternative way to render partial view *@
@{
 await Html.RenderPartialAsync("_ListPartialView", myViewData);
}
```


#### 8.3.5.3 强类型部分视图

![2026-05-25-23-27-32](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-27-32.png)

强类型部分视图是绑定到指定模型类的部分视图。因此，它能够获得强类型视图的所有优点。这意味着，部分视图与特定的模型类或者模型类列表紧密耦合，以便它可以在运行时接收模型类的对象。

- partial标签助手

```csharp
@using PartialViewsExample.Models

<h1>Home</h1>

@{
    ListModel listModel = new ListModel();
    listModel.ListTitle = "Countries";
    listModel.ListItems = new List<string>()
    {
    "USA",
    "Canada",
    "Japan",
    "Germany",
    "India"
    };
}
<partial name="_ListPartialView" model="listModel"></partial>

```

- RenderPartialAsync方法

```csharp
@using PartialViewsExample.Models

<h1>About</h1>

@{
    ListModel listModel = new ListModel();
    listModel.ListTitle = "Programming Languages";
    listModel.ListItems = new List<string>()
    {
    "Java",
    "C#",
    "Python"
    };
    @* 调用部分视图，传递模型 *@
    await Html.RenderPartialAsync("_ListPartialView", listModel);
}

```

#### 8.3.5.4 部分视图结果 PartialViewResult

![2026-05-25-23-27-56](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-27-56.png)

通常，从控制器返回部分视图以响应来自浏览器的异步请求。PartialViewResult 可以表示部分视图的内容。通常用于通过浏览器发起异步请求（XMLHttpRequest / fetch 请求）将部分视图的内容获取到浏览器中。当你想从服务器加载额外内容或附加内容时，可以使用此技术。

- 模型ListModel

```csharp
namespace PartialViewsExample.Models
{
 public class ListModel
 {
    public string ListTitle { get; set; } = "";
    public List<string> ListItems { get; set; } = new List<string>();
 }
}

```

- 控制器HomeController

```csharp
using Microsoft.AspNetCore.Mvc;
using PartialViewsExample.Models;

namespace PartialViewsExample.Controllers
{
  public class HomeController : Controller
  {
    [Route("/")]
    public IActionResult Index()
    {
      return View();
    }

    [Route("programming-languages")]
    public IActionResult ProgrammingLanguages()
    {
      ListModel listModel = new ListModel() {
        ListTitle = "Programming Languages List",
        ListItems = new List<string>() { 
          "Python",
          "C#",
          "Go"
        }
      };

      return PartialView("_ListPartialView", listModel);
    }
  }
}

```

- 部分视图_ListPartialView.cshtml

```csharp
@using PartialViewsExample.Models
@model ListModel

<div class="list-container">
 <h3>@Model.ListTitle</h3>
 <ul class="list">
  @foreach (string item in Model.ListItems)
  {
   <li>@item</li>
  }
 </ul>
</div>
```

- 按需请求并加载部分视图的普通视图Index.cshtml

```csharp
@{
 Layout = "~/Views/Shared/_Layout.cshtml";
}

<h1>Home</h1>

<button class="button button-blue-back" type="button" id="button-load">Load Programming Languages</button>

<div class="box programming-languages-content">

</div>

<script>
    document.querySelector("#button-load").addEventListener("click", async function() {
       var response = await fetch("programming-languages");
       var languages = await response.text();
       document.querySelector(".programming-languages-content").innerHTML = languages;
    });
</script>
```

- 布局视图_Layout.cshtml

```csharp
<!DOCTYPE html>

<html>
<head>
 <meta name="viewport" content="width=device-width" />
 <title>@ViewBag.Title</title>
 <link href="~/StyleSheet.css" rel="stylesheet" />
</head>
<body>
 <div class="container">
  <div class="navbar">
   <div class="navbar-brand">Asp.Net Core Demo App</div>
   <ul>
    <li><a href="~/">Home</a></li>
    <li><a href="~/about">About</a></li>
   </ul>
  </div>
 </div>
 <div class="page-content">
  @RenderBody()
 </div>
</body>
</html>

```

### 8.3.6 视图组件

部分视图仅涉及UI渲染，意味着在部分视图中放置一些可重用的HTML代码，即呈现逻辑，可以随时调用。但当你想将一些额外的编程逻辑与UI逻辑合并时，视图组件就是你的选择。你可以通过@await Component.InvokeAsync(“view component name”)方法在任何其他视图中的任何位置调用视图组件。

![2026-05-25-23-29-52](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-29-52.png)

- 定义方式：通过继承 ViewComponent 类以定义视图组件类，必须实现InvokeAsync("组件名")方法。就像控制器类通常以Controller后缀名结尾一样，视图组件类通常以ViewComponent名称结尾或者应用[ViewComponent]特性，二者必选其一。

- 文件结构：视图组件类通常放置在 ViewComponents 文件夹中，与之对应的部分视图通常放在 Views/Shared/Components/组件名/Default.cshtml 或 Views/控制器名/Components/组件名/Default.cshtml

- 优势：可复用、独立、易于测试和维护

#### 8.3.6.1 创建并调用视图组件

![2026-05-25-23-30-07](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-30-07.png)

![2026-05-25-23-30-20](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-30-20.png)

- 创建视图组件类GridViewComponent.cs

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ViewComponentsExample.ViewComponents
{
  public class GridViewComponent : ViewComponent
  {
    public async Task<IViewComponentResult> InvokeAsync()
    {
      // invoked a partial view Views/Shared/Components/Grid/Default.cshtml
      // 视图组件对应的部分视图的默认名称是Default.cshtml，如果修改了相应部分视图的名称，则在调用视图组件时需要特定指定
      return View("Sample"); 
    }
  }
}

```

- 创建视图组件对应的部分视图Sample.cshtml

```csharp
<div class="box">
    <h3>Grid</h3>
    <table class="table w-100">
        <thead>
            <tr>
                <th>Sl. No</th>
                <th>Name</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td>One</td>
            </tr>
            <tr>
                <td>2</td>
                <td>Two</td>
            </tr>
        </tbody>
    </table>

</div>
```

- 调用视图组件的普通视图Index.cshtml

```csharp
@addTagHelper "*, Microsoft.AspNetCore.Mvc.TagHelpers"
@addTagHelper "*, ViewComponentsExample"

@* Invoke the Grid view component *@
@await Component.InvokeAsync("Grid")

@* Invoke the Grid view component using tag helper *@
<vc:grid />

```

#### 8.3.6.2 带有ViewData的视图组件

视图组件类可以将 ViewData 对象共享给与之对应的部分视图（也称为视图组件视图），但该ViewData对象独立于控制器和普通视图的ViewData对象（原理相同，对象数据不同）

![2026-05-25-23-30-41](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-30-41.png)

- 模型类PersonGridModel.cs

```csharp
namespace ViewComponentsExample.Models
{
  public class Person
  {
    public string? PersonName { get; set; }
    public string? JobTitle { get; set; }
  }

  public class PersonGridModel
  {
    public string GridTitle { get; set; } = string.Empty;
    public List<Person> Persons { get; set; } = new List<Person>();
  }
}

```

- 控制器类HomeController.cs

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ViewComponentsExample.Controllers
{
  public class HomeController : Controller
  {
    [Route("/")]
    public IActionResult Index()
    {
      return View();
    }
  }
}

```

- 视图组件类GridViewComponent.cs

```csharp
using Microsoft.AspNetCore.Mvc;
using ViewComponentsExample.Models;

namespace ViewComponentsExample.ViewComponents
{
  public class GridViewComponent : ViewComponent
  {
    public async Task<IViewComponentResult> InvokeAsync()
    {
      PersonGridModel personGridModel = new PersonGridModel()
      {
        GridTitle = "Persons List",
        Persons = new List<Person>() {
          new Person() { PersonName = "John", JobTitle = "Manager" },
          new Person() { PersonName = "Jones", JobTitle = "Asst. Manager" },
          new Person() { PersonName = "William", JobTitle = "Clerk" },
        }
      };
      ViewData["Grid"] = personGridModel;
      return View("Sample"); //invoked a partial view Views/Shared/Components/Grid/Sample.cshtml
    }
  }
}

```

- 视图组件对应的部分视图Sample.cshtml

```csharp
@using ViewComponentsExample.Models

<div class="box">
    <h3>@ViewBag.Grid.GridTitle</h3>
    <table class="table w-100">
        <thead>
            <tr>
                <th>Sl. No</th>
                <th>Name</th>
            </tr>
        </thead>
        <tbody>
            @foreach (Person person in ViewBag.Grid.Persons)
            {
                <tr>
                    <td>@person.PersonName</td>
                    <td>@person.JobTitle</td>
                </tr>
            }
        </tbody>
    </table>
</div>
```

- 调用视图组件的普通视图Index.cshtml

```csharp

@addTagHelper "*, Microsoft.AspNetCore.Mvc.TagHelpers"
@addTagHelper "*, ViewComponentsExample"

<h1>Home</h1>

@* Invoke the Grid view component *@
@await Component.InvokeAsync("Grid")

@* Invoke the Grid view component using tag helper *@
<vc:grid />

```

#### 8.3.6.3 强类型视图组件

![2026-05-25-23-31-11](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-31-11.png)

正如你可以将视图或部分视图设置为与特定模型类绑定的强类型视图一样，你也可以将视图组件设置为强类型视图组件（本质是视图组件对应的部分视图与特定模型类紧密绑定），以便视图组件类可以向相应的部分视图提供模型对象，然后视图组件的部分视图接收模型对象并在UI中打印它。如果你想向视图组件的部分视图传递一个模型对象，可以使用强类型视图组件它，但如果传递的松散的字符串或者整数，则可以使用ViewData或者ViewBag。

- 模型类PersonGridModel.cs

```csharp
namespace ViewComponentsExample.Models
{
  public class Person
  {
    public string? PersonName { get; set; }
    public string? JobTitle { get; set; }
  }

  public class PersonGridModel
  {
    public string GridTitle { get; set; } = string.Empty;
    public List<Person> Persons { get; set; } = new List<Person>();
  }
}

```

- 控制器类HomeController.cs

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ViewComponentsExample.Controllers
{
  public class HomeController : Controller
  {
    [Route("/")]
    public IActionResult Index()
    {
      return View();
    }
  }
}

```

- 视图组件类GridViewComponent.cs

```csharp
using Microsoft.AspNetCore.Mvc;
using ViewComponentsExample.Models;

namespace ViewComponentsExample.ViewComponents
{
  public class GridViewComponent : ViewComponent
  {
    public async Task<IViewComponentResult> InvokeAsync()
    {
      PersonGridModel personGridModel = new PersonGridModel()
      {
        GridTitle = "Persons List",
        Persons = new List<Person>() {
          new Person() { PersonName = "John", JobTitle = "Manager" },
          new Person() { PersonName = "Jones", JobTitle = "Asst. Manager" },
          new Person() { PersonName = "William", JobTitle = "Clerk" },
        }
      };
      // 使用模型对象替代ViewData
      return View("Sample", personGridModel); //invoked a partial view Views/Shared/Components/Grid/Default.cshtml
    }
  }
}

```

- 视图组件对应的部分视图Sample.cshtml

```csharp
@using ViewComponentsExample.Models
@model PersonGridModel

<div class="box">
    <h3>@Model.GridTitle</h3>
    <table class="table w-100">
        <thead>
            <tr>
                <th>Sl. No</th>
                <th>Name</th>
            </tr>
        </thead>
        <tbody>
            @foreach (Person person in Model.Persons)
            {
                <tr>
                    <td>@person.PersonName</td>
                    <td>@person.JobTitle</td>
                </tr>
            }
        </tbody>
    </table>
</div>
```

- 调用视图组件的普通视图Index.cshtml

```csharp

@addTagHelper "*, Microsoft.AspNetCore.Mvc.TagHelpers"
@addTagHelper "*, ViewComponentsExample"

<h1>Home</h1>

@* Invoke the Grid view component *@
@await Component.InvokeAsync("Grid")

@* Invoke the Grid view component using tag helper *@
<vc:grid />

```

#### 8.3.6.4 带参数的视图组件

![2026-05-25-23-31-23](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-31-23.png)

![2026-05-25-23-31-45](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-31-45.png)

在父视图中通过@await Component.InvokeAsync("view component name",new {param1=value1,param2=valu2,...})调用视图组件时，可以提供一个或多个参数，这些参数可以被视图组件的InvokeAsync方法接收，以进一步传递到视图组件对应的部分视图中予以打印或显示。

- 模型类PersonGridModel.cs

```csharp
namespace ViewComponentsExample.Models
{
  public class Person
  {
    public string? PersonName { get; set; }
    public string? JobTitle { get; set; }
  }

  public class PersonGridModel
  {
    public string GridTitle { get; set; } = string.Empty;
    public List<Person> Persons { get; set; } = new List<Person>();
  }
}

```

- 控制器HomeController.cs

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ViewComponentsExample.Controllers
{
  public class HomeController : Controller
  {
    [Route("/")]
    public IActionResult Index()
    {
      return View();
    }
  }
}

```

- 视图组件类GridViewComponent

```csharp
using Microsoft.AspNetCore.Mvc;
using ViewComponentsExample.Models;

namespace ViewComponentsExample.ViewComponents
{
  public class GridViewComponent : ViewComponent
  {
    public async Task<IViewComponentResult> InvokeAsync(PersonGridModel grid)
    {
      return View("Sample", grid); //invokes a partial view Views/Shared/Components/Grid/Sample.cshtml
    }
  }
}

```

- 视图组件对应的部分视图Sample.cshtml

```csharp
@using ViewComponentsExample.Models
@model PersonGridModel

<div class="box">
    <h3>@Model.GridTitle</h3>
    <table class="table w-100">
        <thead>
            <tr>
                <th>Sl. No</th>
                <th>Name</th>
            </tr>
        </thead>
        <tbody>
            @foreach (Person person in Model.Persons)
            {
                <tr>
                    <td>@person.PersonName</td>
                    <td>@person.JobTitle</td>
                </tr>
            }
        </tbody>
    </table>
</div>

```

- 调用视图组件并传递参数的普通视图Index.cshtml

```csharp

@addTagHelper "*, Microsoft.AspNetCore.Mvc.TagHelpers"
@addTagHelper "*, ViewComponentsExample"
@using ViewComponentsExample.Models

@{
   ViewBag.Title = "Home";
}

<h1>Home</h1>
@{
   PersonGridModel personGridModel = new PersonGridModel()
   {
      GridTitle = "Persons",
      Persons = new List<Person>()
        {
            new Person() { PersonName = "John", JobTitle = "Manager" },
            new Person() { PersonName = "Jones", JobTitle = "Asst. Manager" },
            new Person() { PersonName = "William", JobTitle = "Clerk" }
        }
   };
}

@* Invoke the Grid view component *@
@await Component.InvokeAsync("Grid", new
{
   grid = personGridModel
})

@{
    PersonGridModel personGridModel2 = new PersonGridModel()
    {
        GridTitle = "Employees",
        Persons = new List<Person>()
        {
            new Person() { PersonName = "Sarath", JobTitle = "Developer" },
            new Person() { PersonName = "Srinivas", JobTitle = "UI Developer" },
            new Person() { PersonName = "Varun", JobTitle = "Analyst" }
        }
    };
}

@* Invoke the Grid view component using tag helper *@
<vc:grid grid="personGridModel2" />

```

#### 8.3.6.5 视图组件结果 ViewComponentResult

![2026-05-25-23-31-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-25-23-31-58.png)

和部分视图结果类似，有时你希望通过JavaScript异步请求以编程方式按需调用并加载视图组件，这可以通过从控制器操作方法返回视图组件结果来实现。在实际项目中，当你想按需加载某些内容（而非打开页面时加载），可以使用此技术。

执行流程是：1浏览器发出异步请求；2对应请求URL的控制器操作方法执行；3操作方法调用视图组件(根据需求传递参数)；4视图组件接收参数并执行；5视图组件将数据共享至其对应的部分视图；6部分视图渲染UI后作为响应体返回到浏览器；6浏览器在相同现有视图中的某处显示它。

- 模型类PersonGridModel.cs

```csharp
namespace ViewComponentsExample.Models
{
  public class Person
  {
    public string? PersonName { get; set; }
    public string? JobTitle { get; set; }
  }

  public class PersonGridModel
  {
    public string GridTitle { get; set; } = string.Empty;
    public List<Person> Persons { get; set; } = new List<Person>();
  }
}

```

- 控制器HomeController.cs

```csharp
using Microsoft.AspNetCore.Mvc;
using ViewComponentsExample.Models;

namespace ViewComponentsExample.Controllers
{
  public class HomeController : Controller
  {
    [Route("/")]
    public IActionResult Index()
    {
      return View();
    }

    [Route("friends-list")]
    public IActionResult LoadFriendsList()
    {
      PersonGridModel personGridModel = new PersonGridModel()
      {
        GridTitle = "Friends",
        Persons = new List<Person>()
        {
            new Person() { PersonName = "Mia", JobTitle = "Developer" },
            new Person() { PersonName = "Emma", JobTitle = "UI Designer" },
            new Person() { PersonName = "Avva", JobTitle = "QA" }
        }
      };

      return ViewComponent("Grid", new { grid = personGridModel });
    }
  }
}

```

- 视图组件类GridViewComponent

```csharp
using Microsoft.AspNetCore.Mvc;
using ViewComponentsExample.Models;

namespace ViewComponentsExample.ViewComponents
{
  public class GridViewComponent : ViewComponent
  {
    public async Task<IViewComponentResult> InvokeAsync(PersonGridModel grid)
    {
      return View("Sample", grid); //invokes a partial view Views/Shared/Components/Grid/Sample.cshtml
    }
  }
}

```

- 视图组件对应的部分视图Sample.cshtml

```csharp
@using ViewComponentsExample.Models
@model PersonGridModel

<div class="box">
    <h3>@Model.GridTitle</h3>
    <table class="table w-100">
        <thead>
            <tr>
                <th>Sl. No</th>
                <th>Name</th>
            </tr>
        </thead>
        <tbody>
            @foreach (Person person in Model.Persons)
            {
                <tr>
                    <td>@person.PersonName</td>
                    <td>@person.JobTitle</td>
                </tr>
            }
        </tbody>
    </table>
</div>

```

- 按需请求并调用视图组件的普通视图Index.cshtml

```csharp
@{
    ViewBag.Title = "Home";
}

<h1>Home</h1>

<button class="button button-blue-back" id="load-friends-button">Load Friends</button>

<div id="list">

</div>
<script>
    document.querySelector("#load-friends-button").addEventListener("click", async function () {
        var response = await fetch("friends-list", { method: "GET" });
        var responseBody = await response.text();
        document.querySelector("#list").innerHTML = responseBody;
    });
</script>

```

# 第9章 依赖注入 Dependency Injection

- DIP 是一个设计原则，它决定了如何设计系统结构。

- IoC 是一个架构思想，它描述了程序控制流程的转移。

- DI 是一个实现方式，用于实现 IoC 的具体手段。

> DI 是实现 IoC 的一种方式，而 DIP 是指导我们如何设计代码的更高层次原则。

## 9.1 服务 Services

业务逻辑：与实际客户业务特定领域相关的逻辑被称为业务逻辑，也称为业务模型，它包括业务计算、业务验证以及调用数据层，通常将其放置在服务中（服务不等于数据层，数据层是一个单独的层或单独的类，我们经常在服务中调用它）。简而言之，在表现层和数据层之间，我们想要执行的与客户业务领域相关的任何流程，都被称为业务逻辑。

![2026-05-29-23-39-05](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-29-23-39-05.png)

服务：从定义上讲，服务是数据层或者领域与表现层之间的抽象层。在服务的下方，有数据访问或实际领域，在服务的上方，有表现层（包括控制器、视图和相应的模型）。

![2026-05-29-23-39-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-29-23-39-58.png)

通常情况下，业务逻辑是在控制器中调用（直接在控制器中编写业务逻辑不是良好的编程实践），且应该使用一个称为服务类的单独类（这更有利于单元测试）。至于服务类，你可以将其放置在同一个Web应用程序中，也可以将其分离到一个单独的类为库中（推荐做法）。

## 9.2 依赖倒置原则（Dependency Inversion Principle, DIP）

### 9.2.1 直接依赖

依赖问题：高层模块依赖底层模块，这意味着两者之间耦合紧密。

- 开发更高层模块的开发者应等到开发更低层模块的开发完成后。

- 下层模块的任何更改都会影响上层模块的变化。

- 需要大量代码更改才能替换为其他低层模块。

- 难以测试单个模块，而不会影响或测试其他模块。

![2026-05-30-00-11-09](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-30-00-11-09.png)

![2026-05-30-00-11-22](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-30-00-11-22.png)

![2026-05-30-00-11-38](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-30-00-11-38.png)


### 9.2.2 依赖倒置

**依赖倒置原则(DIP)** 是面向对象设计中 SOLID 原则之一，它主张：

- 高层模块不应依赖于低层模块；

- 两者都应该依赖于抽象（接口或抽象类）。

![2026-05-30-00-11-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-30-00-11-58.png)

![2026-05-30-00-12-10](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-30-00-12-10.png)

![2026-05-30-00-12-24](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-05-30-00-12-24.png)

## 9.3 控制反转（Inversion of Control, IoC）

**控制反转（IOC）** 是一种设计模式，它的核心思想是：控制流程的职责从应用程序转移到框架或容器。

换句话说，控制流程（比如对象的创建、生命周期、调用）不再由程序员手动控制，而是交给某个外部框架或容器（如 ASP.NET Core 的 DI 容器）来管理。

![2026-06-01-21-49-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-21-49-58.png)

![2026-06-01-21-50-11](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-21-50-11.png)

![2026-06-01-21-50-23](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-21-50-23.png)

## 9.4 依赖注入（Dependency Injection, DI）

**依赖注入(DI)** 是一种实现控制反转的具体方式。

它的核心思想是：将对象的依赖项通过参数传递进来，而不是在对象内部硬编码。

依赖注入是一种设计模式，它让对象创建它的依赖项由外部提供，而不是自己创建。这使得对象更加灵活、可测试，并且更容易解耦。

![2026-06-01-21-59-13](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-21-59-13.png)

![2026-06-01-21-59-30](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-21-59-30.png)

![2026-06-01-21-59-41](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-21-59-41.png)

![2026-06-01-21-59-54](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-21-59-54.png)

## 9.5 方法注入 FromServices

在 ASP.NET Core 中：

DIP：我们通过定义接口（如 IUserService）来实现它。

IoC：ASP.NET Core 使用内置的 IoC 容器来管理对象的生命周期和创建。

DI：我们使用 依赖注入（Constructor Injection） 来将依赖项传入 Controller 或 Services。

依赖注入可以选择构造函数注入（更正式和常见），也可以选择方法注入（使用不多）。假设我认为服务实例仅对特定方法需要，而非同一类的所有方法，在这种情况下，我们可以将服务注入到特定方法中。

![2026-06-01-22-11-40](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-22-11-40.png)

## 9.6 Transient、Scoped、Singleton

依赖注入中的服务生命周期表示该服务对象应在何时创建以及IOC容器应在何时销毁该对象（在依赖注入中，IOC容器或DI容器负责创建服务对象以及释放它们）。在 ASP.NET Core 的依赖注入（DI）系统中，Transient、Scoped、Singleton 是三种常见的服务生命周期（Service Lifetime），用来控制注册的服务在何处创建和销毁。

![2026-06-01-22-23-31](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-22-23-31.png)

![2026-06-01-22-23-43](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-22-23-43.png)

![2026-06-01-22-23-54](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-22-23-54.png)

## 9.7 服务范围 Service Scope

默认情况下，每当应用程序运行，ASP.NET Core中会自动创建一个**根作用域**，并且对于每个请求，ASP.NET Core都会创建一个新的作用域，称之为**请求作用域**，并且在同一个请求作用域内，还可以创建**子作用域**。

![2026-06-01-22-57-01](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-22-57-01.png)

作用域的意义：代表作用域服务Scoped以及瞬态服务Transient的生命周期。

瞬态服务Transient在每次注入时都会实例化，在同一个作用域结束时被释放。但可以通过IServiceScopeFactory.CreateScope()方法，在同一个请求作用域内创建一个或多个子作用域。

子作用域的创建时机：创建了一个可释放的服务（实现了IDisposable接口），在使用完毕后，服务应尽快被释放。如数据库连接，它应该在打开后，一旦工作完成，数据库连接就应该关闭。

```csharp
using Microsoft.AspNetCore.Mvc;
using Services;
using ServiceContracts;

namespace DIExample.Controllers
{
  public class HomeController : Controller
  {
    private readonly ICitiesService _citiesService;
    private readonly IServiceScopeFactory _serviceScopeFactory;

    //constructor
    public HomeController(ICitiesService citiesService, IServiceScopeFactory serviceScopeFactory)
    {
      _citiesService = citiesService;
      _serviceScopeFactory = serviceScopeFactory;
    }


    [Route("/")]
    public IActionResult Index()
    {
      List<string> cities = _citiesService.GetCities();

      ViewBag.InstanceId_CitiesService_1 = _citiesService.ServiceInstanceId;

      //创建子作用域
      using (IServiceScope scope = _serviceScopeFactory.CreateScope())
      {
        //Inject CitiesService
        ICitiesService citiesService = scope.ServiceProvider.GetRequiredService<ICitiesService>();
        //DB work

        ViewBag.InstanceId_CitiesServicece_InScope = citiesService.ServiceInstanceId;
      } //end of scope; it calls CitiesService.Dispose()

      return View(cities);
    }
  }
}

```

## 9.8 AddTransient()、AddScoped()、AddSingleton()

### 9.8.1 注册服务的传统方式

通常，我们通过创建ServiceDescriptor类的新对象并使用Add方法将服务添加到服务集合中。

```csharp
builder.Services.Add(new ServiceDescriptor(
  typeof(ICitiesService),
  typeof(CitiesService),
  ServiceLifetime.Scoped
));
```

### 9.8.2 注册服务的简化方式

```csharp
builder.Services.AddTransient<ICitiesService,CitiesService>();
builder.Services.AddScoped<ICitiesService,CitiesService>();
builder.Services.AddSingleton<ICitiesService,CitiesService>();
```

![2026-06-01-23-14-35](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-23-14-35.png)

## 9.9 视图注入

在ASP.NET Core中，视图会被编译为对应的类（继承自预定义类Razor）。正如我们可以将服务注入到控制器或者其他服务类中一样，也可以将服务注入到视图中。通过在视图中使用@inject指令即可实现。

![2026-06-01-23-22-07](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-23-22-07.png)

## 9.10 DI最佳实践

在实现依赖注入时，应该遵循某些最佳实践，同时避免一些不良做法。

![2026-06-01-23-34-34](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-23-34-34.png)

![2026-06-01-23-34-53](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-23-34-53.png)

![2026-06-01-23-35-13](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-23-35-13.png)

![2026-06-01-23-35-28](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-23-35-28.png)

## 9.11 Autofac

**[Autofac](https://autofac.readthedocs.io/en/latest/getting-started/index.html)** 是一个开源项目，它是ASP.NET Core内置IOC容器的替代方案，相比内置IOC容器，Autofac提供了增强的功能。

### 9.11.1 Autofac增强功能：

![2026-06-01-23-48-38](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-01-23-48-38.png)

### 9.11.2 Autofac基本用法

- Programs.cs

```csharp
using Autofac;
using Autofac.Extensions.DependencyInjection;
using ServiceContracts;
using Services;

var builder = WebApplication.CreateBuilder(args);

//用Autofac替换内置依赖注册容器
builder.Host.UseServiceProviderFactory(new AutofacServiceProviderFactory());

builder.Services.AddControllersWithViews();

//将服务添加到Autofac容器内
builder.Host.ConfigureContainer<ContainerBuilder>(containerBuilder =>
{
  //containerBuilder.RegisterType<CitiesService>().As<ICitiesService>().InstancePerDependency(); //AddTransient

  containerBuilder.RegisterType<CitiesService>().As<ICitiesService>().InstancePerLifetimeScope(); //AddScoped

  //containerBuilder.RegisterType<CitiesService>().As<ICitiesService>().SingleInstance(); //AddSingleton
});

var app = builder.Build();

app.UseStaticFiles();
app.MapControllers();

app.Run();

```

- HomeController.cs

```csharp
using Autofac;
using Microsoft.AspNetCore.Mvc;
using ServiceContracts;

namespace DIExample.Controllers
{
  public class HomeController : Controller
  {
    private readonly ICitiesService _citiesService;
    private readonly ILifetimeScope _lifeTimeScope;

    //constructor
    public HomeController(ICitiesService citiesService, ILifetimeScope serviceScopeFactory)
    {
      _citiesService = citiesService;
      _lifeTimeScope = serviceScopeFactory;
    }


    [Route("/")]
    public IActionResult Index()
    {
      List<string> cities = _citiesService.GetCities();
      ViewBag.InstanceId_CitiesService = _citiesService.ServiceInstanceId;

      using (ILifetimeScope scope = _lifeTimeScope.BeginLifetimeScope())
      {
        //Inject CitiesService
        ICitiesService citiesService = scope.Resolve<ICitiesService>();
        //DB work

        ViewBag.InstanceId_CitiesService_InScope = citiesService.ServiceInstanceId;
      } //end of scope; it calls CitiesService.Dispose()

      return View(cities);
    }
  }
}

```

# 第10章 环境 Environments

应用程序运行的系统称为环境，ASP.NET Core内置了三个环境：Development、Staging、Production。

![2026-06-05-20-25-42](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-05-20-25-42.png)

## 10.1 配置环境

默认情况下，每当创建一个新的ASP.NET Core Web应用程序时，它会自动创建一个名为launchSettings.json的文件，该文件包含应用程序的运行时配置文件，以便使用其中任何一个来运行应用程序。根据需要，我们可以在launchSettings.json文件中指定内置环境名称或者自定义环境名称。

![2026-06-05-20-25-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-05-20-25-58.png)

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:59834",
      "sslPort": 0
    }
  },
  "profiles": {
    "EnvironmentsExample": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5273",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Beta"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}

```

## 10.2 使用环境

### 10.2.1 在启动设置中使用环境

你可以使用app.Environment的只读属性读取当前工作环境，类型为IWebHostEnvironment。

![2026-06-05-20-51-51](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-05-20-51-51.png)

![2026-06-05-20-46-34](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-05-20-46-34.png)

![2026-06-05-20-46-45](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-05-20-46-45.png)

![2026-06-05-20-46-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-05-20-46-58.png)

![2026-06-05-20-47-09](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-05-20-47-09.png)

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();

var app = builder.Build();

if (app.Environment.IsDevelopment() || app.Environment.IsStaging() || app.Environment.IsEnvironment("Beta"))
{
  app.UseDeveloperExceptionPage();
}

app.UseStaticFiles();
app.MapControllers();

app.Run();

```

### 10.2.2 在控制器中使用环境

在控制器或者其它服务中访问当前工作环境，可以注入一个预定义的服务，称为IWebHostEnvironment。通过该服务实例，我们可以像在Program.cs文件中的app.Environment一样访问当前工作环境。

![2026-06-05-20-56-45](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-05-20-56-45.png)

```csharp
using Microsoft.AspNetCore.Mvc;

namespace EnvironmentsExample.Controllers
{
  public class HomeController : Controller
  {
    private readonly IWebHostEnvironment _webHostEnvironment;

    //constructor
    public HomeController(IWebHostEnvironment webHostEnvironment)
    {
      _webHostEnvironment = webHostEnvironment;
    }

    [Route("/")]
    public IActionResult Index()
    {
      ViewBag.CurrentEnviornment = _webHostEnvironment.EnvironmentName;
      return View();
    }
  }
}

```

### 10.2.3 环境标签助手

ASP.NET 视图可以在特定环境中显示额外内容或隐藏现有内容。对此，我们可以通过使用一个预定义的标记帮助器environment，它有include和exclude选项。

![2026-06-05-21-03-34](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-05-21-03-34.png)

```HTML
@addTagHelper “*, Microsoft.Asp.NetCore.Mvc.TagHelpers”

@{
    ViewBag.Title = "Home";
}

<h1>Home</h1>
<div class="box">
    Environment: @ViewBag.CurrentEnviornment
</div>

<environment include="Development">
    <button class="button button-blue-back">Button only for Development Environment</button>
</environment>

<environment exclude="Development">
    <button class="button button-green-back">Button only for Except in Development Environment</button>
</environment>

```

### 10.2.4 进程级环境

launchSettings.json文件仅用于开发服务器，在预发布服务器或生产服务器中，一般不会部署这个文件。因此，在开发机器以外的环境中（如预发布服务器或生产服务器），可以通过命令指定环境变量：

![2026-06-05-21-12-59](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-05-21-12-59.png)

```bash
dotnet run --no-launch-profile #禁用launchSettings.json文件

$Env:ASPNETCORE_ENVIRONMENT="Staging" #PowerShell命令

set ASPNETCORE_ENVIRONMENT="Staging" #PowerShell以外的常规命令提示符的命令
```

# 第11章 配置与 HTTP Client

## 11.1 配置基础

ASP.NET Core 有一个称为配置设置的系统，用于存储常量键值对，这些键值对可以从同一应用程序中的任何文件的任何位置读取。

![2026-06-12-22-49-12](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-12-22-49-12.png)

常见配置源有如下几种：appsettings.json、环境变量、文件配置、内存配置、密钥管理器等。

![2026-06-12-22-52-32](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-12-22-52-32.png)

### 11.1.1 appsettings.json

![2026-06-12-22-49-27](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-12-22-49-27.png)

- appsettings.json文件

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "MyKey": "MyValue from appsettings.json updated",
  "weatherapi":
  {
    "ClientID": "ClientID from appsettings.json",
    "ClientSecret":  "ClientSecret from appsettings.json"
  }
}
```

读取appsettings.json文件中的配置值，主要用到IConfiguration接口的方法。

![2026-06-12-23-17-35](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-12-23-17-35.png)

#### 11.1.1.1 在主程序中使用IConfiguration

在主程序Program.cs中读取appsettings.json的配置(键不区分大小写),可以使用app.Configuration["Key"]或者app.Configuration.GetValue<T>("Key",[Default value])以读取配置值。

![2026-06-12-23-17-10](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-12-23-17-10.png)

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();

var app = builder.Build();

app.UseStaticFiles();
app.Map("/", async context =>
{
  await context.Response.WriteAsync(app.Configuration["mykEY"] + "\n");

  await context.Response.WriteAsync(app.Configuration.GetValue<string>("MyKey") + "\n");

  await context.Response.WriteAsync(app.Configuration.GetValue<int>("x", 10) + "\n");

});

app.MapControllers();

app.Run();

```

#### 11.1.1.2 在控制器中使用IConfiguration

在控制器方法中注入IConfiguration对象后，可以像在主程序中一样读取配置值。

![2026-06-12-23-27-20](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-12-23-27-20.png)

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ConfigurationExample.Controllers
{
  public class HomeController : Controller
  {
    //private field
    private readonly IConfiguration _configuration;

    //constructor
    public HomeController(IConfiguration configuration)
    {
      _configuration = configuration;
    }

    [Route("/")]
    public IActionResult Index()
    {
      ViewBag.MyKey = _configuration["MyKey"];
      ViewBag.MyAPIKey = _configuration.GetValue("MyAPIKey", "the default key");

      return View();
    }
  }
}

```

### 11.1.2 分层配置

分层配置就是当前键对应的不再是简单值，而是另一个包含一组键值对的json对象。读取分层配置的方法是Configuration["主键:子键"]，其中用冒号分隔主键和子键。

![2026-06-12-23-57-27](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-12-23-57-27.png)

另一种读取分层配置的方式是Configuration.GetSection(string key)方法，其返回IConfigurationSection对象。

![2026-06-12-23-57-41](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-12-23-57-41.png)

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ConfigurationExample.Controllers
{
  public class HomeController : Controller
  {
    //private field
    private readonly IConfiguration _configuration;

    //constructor
    public HomeController(IConfiguration configuration)
    {
      _configuration = configuration;
    }

    [Route("/")]
    public IActionResult Index()
    {
      //ViewBag.ClientID = _configuration["weatherapi:ClientID"];
      //ViewBag.ClientSecret = _configuration.GetValue("weatherapi:ClientSecret", "the default client secret");

      IConfigurationSection wetherapiSection = _configuration.GetSection("weatherapi");

      ViewBag.ClientID = wetherapiSection["ClientID"];

      ViewBag.ClientSecret = wetherapiSection["ClientSecret"];

      return View();
    }
  }
}

```

### 11.1.3 选项模式

选项模式完全"关于指定你想要从配置中读取的特定属性"。

例如，在你的配置源中有10个属性（即10个键值对），但你只想精确的需要其中一两个，将它们指定为类属性就称为选项模式。

为了实现这一点，你将创建一个具有相同属性的模型类（即选项类），属性名称与键相同，只有这些特定键的值会被加载到这些属性中，其余的则不会。在这种情况下，选项类应该是一个非抽象类，具有无参构造函数，并且所有绑定属性应该是可读写的公共属性，字段不会被绑定（意味着即使你在选项类中创建了一个或多个字段，这些字段也会被忽略）。

![2026-06-12-23-57-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-12-23-57-58.png)

![2026-06-12-23-58-11](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-12-23-58-11.png)

- 创建模型类WeatherApiOptions

```csharp
namespace ConfigurationExample
{
  public class WeatherApiOptions
  {
    public string? ClientID { get; set; }
    public string? ClientSecret { get; set; }
  }
}

```

![2026-06-14-21-12-43](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-14-21-12-43.png)


- 使用Get<T>()方法

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ConfigurationExample.Controllers
{
  public class HomeController : Controller
  {
    //private field
    private readonly IConfiguration _configuration;

    //constructor
    public HomeController(IConfiguration configuration)
    {
      _configuration = configuration;
    }

    [Route("/")]
    public IActionResult Index()
    {
      //Get: Loads configuration values into a new Options object
      //Get: 将配置值加载到新选项类对象中
      WeatherApiOptions options = _configuration.GetSection("weatherapi").Get<WeatherApiOptions>();

      ViewBag.ClientID = options.ClientID;

      ViewBag.ClientSecret = options.ClientSecret;

      return View();
    }
  }
}
```

- 使用Bind(object instance)方法

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ConfigurationExample.Controllers
{
  public class HomeController : Controller
  {
    //private field
    private readonly IConfiguration _configuration;

    //constructor
    public HomeController(IConfiguration configuration)
    {
      _configuration = configuration;
    }

    [Route("/")]
    public IActionResult Index()
    {
      //Get: Loads configuration values into a new Options object
      //Get: 将配置值加载到新选项类对象中
      //WeatherApiOptions options = _configuration.GetSection("weatherapi").Get<WeatherApiOptions>();

      //Bind: Loads configuration values into existing Options object
      //Bind: 将配置值加载到现有选项类对象中。
      WeatherApiOptions options = new WeatherApiOptions();
      _configuration.GetSection("weatherapi").Bind(options);

      ViewBag.ClientID = options.ClientID;
      ViewBag.ClientSecret = options.ClientSecret;

      return View();
    }
  }
}

```

### 11.1.4 将配置作为服务

与其在选项模式中创建选项类WeatherApiOptions的新对象，不如将其作为服务注入， 这样会更好。

![2026-06-13-00-05-29](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-13-00-05-29.png)

![2026-06-13-00-05-44](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-13-00-05-44.png)

- Program.cs

```csharp
using ConfigurationExample;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();

//Supply an object of WeatherApiOptions (with 'weatherapi' section) as a service
builder.Services.Configure<WeatherApiOptions>(builder.Configuration.GetSection("weatherapi"));

var app = builder.Build();

app.UseStaticFiles();

app.MapControllers();

app.Run();

```

- HomeController.cs

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Options;

namespace ConfigurationExample.Controllers
{
  public class HomeController : Controller
  {
    //private field
    private readonly WeatherApiOptions _options;

    //constructor
    public HomeController(IOptions<WeatherApiOptions> weatherApiOptions)
    {
      _options = weatherApiOptions.Value;
    }

    [Route("/")]
    public IActionResult Index()
    {
      ViewBag.ClientID = _options.ClientID;
      ViewBag.ClientSecret = _options.ClientSecret;

      return View();
    }
  }
}

```

- Index.cshtml

```HTML
<!DOCTYPE html>
<html>
    <head>
        <title>Configuration Demo</title>
        <meta charset="utf-8" />
        <link href="~/StyleSheet.css" rel="stylesheet" />
    </head>
    <body>
        <div class="container">
            <h1>Home</h1>

            <div class="box">
                <div>@ViewBag.ClientID</div>
                <div>@ViewBag.ClientSecret</div>
            </div>
        </div>

    </body>
</html>

```

### 11.1.5 环境特定配置

appsettings.json文件在不同环境下拥有特定的配置文件，其优先级并不相同。当launchSettings.json中的环境为"ASPNETCORE_ENVIRONMENT": "Development"时，则在加载appsettings.json文件中的配置后加载appsettings.Development.json文件中的配置，如果两个文件中具有同名配置，则后加载的优先级更高。同理appsettings.Staging.json和appsettings.Production.json亦是如此。

![2026-06-13-00-10-37](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-13-00-10-37.png)

### 11.1.6 机密管理器

将敏感数据存储在项目配置文件中并不是安全选择，因为这些配置文件经常会随源代码推送到版本控制系统中（如GitHub），那样的话，存储在些配置文件中的敏感信息将被其他开发者看到。因此，某些敏感配置数据应该存储在项目源代码之外的本地位置。微软针对此问题的解决方案是机密管理器。在.NET Core中，你可以使用机密管理器将敏感信息存储在项目源代码之外的配置中。

**机密管理器仅在开发者模式下工作**，

> 用户机密文件保存路径：

- Windows系统 C:\Users\UserName\AppData\Roaming\Microsoft\UserSecrets\UserSecretsId\secrets.json

- Linux系统 /home/UserName/.microsoft/usersecrets/UserSecretsId/secrets.json

![2026-06-13-00-17-37](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-13-00-17-37.png)

![2026-06-13-00-17-48](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-13-00-17-48.png)

![2026-06-13-00-18-00](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-13-00-18-00.png)

- 创建用户机密文件

```bash
dotnet user-secrets init
```

- 在用户机密中存储配置数据

建议在Windows PowerShell或者Developer PowerShell in VS中采用命令的方式设置用户机密文件中的配置数据，不推荐直接编辑用户机密文件。

```bash
# dotnet user-secrets set "key" "value"
dotnet user-secrets set "weatherapi:ClientID" "ClientID from user-secrets"
dotnet user-secrets set "weatherapi:ClientSecret" "ClientSecret from user-secrets"
```

- 查看用户机密列表

```bash
dotnet user-secrets list
```

### 11.1.7 环境变量配置

在生产服务器上，你不会有Visual Studio或任何其他开发相关工具。你只能访问终端，你需要从终端窗口在生产服务器上调用你的应用程序，在这种情况下，你可以将敏感数据作为环境变量存储在生产服务器的配置中，因为你在终端窗口中设置的环境变量只能在同一终端窗口内访问，面不能从同一机器上的其他终端窗口访问。这样，它是将配置设置存储在环境变量中的一种安全方式。

![2026-06-13-00-19-21](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-13-00-19-21.png)

![2026-06-13-00-19-32](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-13-00-19-32.png)

在Windows PowerShell或者Developer PowerShell in VS以及Linux系统的pwsh(默认bash无法配置$Env环境变量)中设置环境变量(进程级环境)的方式：

```bash

# $Env:ParentKey__ChildKey="value"
$Env:weatherapi__ClientID="ClientID from environment variables"
$Env:weatherapi__ClientSecret="ClientSecret from environment variables"
# dotnet run --no-launch-profile
```

当我们在开发环境以外的机器上（如预发布服务器或者生产服务器上）运行应用程序时，可以将配置设置为环境变量。Linux系统刻要将bash切换到pwsh。

### 11.1.8 自定义JSON配置

有时，因为配置数量增加，我们不想在同一个appsettings.json文件中写入太多配置设置，此时，我们可以将常见或者相关的配置设置分组为一个单独的json文件。

自定义配置文件具有最高优先级，因为它是在加载所有默认配置设置后最近加载的。对于中小型应用程序，通常很少使用自定义json文件作为配置源。

![2026-06-13-00-22-18](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-13-00-22-18.png)


- 创建自定义JSON配置文件

```json
{
  "weatherapi":
  {
    "ClientID": "ClientID from MyOwnConfig.json",
    "ClientSecret": "ClientSecret from MyOwnConfig.json"
  }
}

```

- 加载自定义JSON配置文件

```csharp
using ConfigurationExample;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();

//Supply an object of WeatherApiOptions (with 'weatherapi' section) as a service
builder.Services.Configure<WeatherApiOptions>(builder.Configuration.GetSection("weatherapi"));

//Load MyOwnConfig.json
builder.Configuration.AddJsonFile("MyOwnConfig.json", optional: true, reloadOnChange: true);

var app = builder.Build();

app.UseStaticFiles();

app.MapControllers();

app.Run();

```

## 11.2 HTTPClient

当你想从ASP.NET Core Web应用程序连接到其他外部RESTful Web服务时，你有一个预定义的类叫做HttpClient。它是System.Net.HTTP命名空间中的一个预定义类，用于向服务器发送HTTP请求并从同一服务器获取响应。这意味着浏览器向服务器发送请求，而运行在服务器上的.NET应用程序充当客户端，它创建HttpClient类的对象，它可以向外部Web服务发送另一个HTTP请求，并最终获取响应。

![2026-06-18-01-12-22](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-18-01-12-22.png)

### 11.2.1 IHttpClientFactory简介

![2026-06-18-01-14-02](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-18-01-14-02.png)

IHttpClientFactory是一个接口，它提供一个CreateClient()方法用于创建HttpClient类的实例。它由一个预定义类DefaultHttpClientFactory实现。

使用IHttpClientFactoryr的好处是：我们不必创建自己的HttpClient实例，而是将依赖此IHttpClientFactory的支持，一旦任务完成（读取响应完成），IHttpClientFactory自动负责处理或者关闭与服务器的连接。而如果我们不使用HttpClientFactory，那么必须手动关闭与服务器的连接。

### 11.2.2 HttpClient常见属性和方法

![2026-06-18-01-14-17](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-18-01-14-17.png)

### 11.2.3 HttpClient示例代码

我们需要将HttpClient服务作为服务集合的一部分添加，然后预定义的HttpClient服务可用并可以在整个应用程序中的任何类中注入。

```csharp
builder.Services.AddHttpClient();
```

```csharp
using StocksApp.ServiceContracts;
using System.Text.Json;

namespace StocksApp.Services
{
 public class FinnhubService : IFinnhubService
 {
  private readonly IHttpClientFactory _httpClientFactory;
  private readonly IConfiguration _configuration;

  public FinnhubService(IHttpClientFactory httpClientFactory, IConfiguration configuration)
  {
   _httpClientFactory = httpClientFactory;
   _configuration = configuration;
  }

  public async Task<Dictionary<string, object>?> GetStockPriceQuote(string stockSymbol)
  {
    //创建HttpClient对象
   using (HttpClient httpClient = _httpClientFactory.CreateClient())
   {
    //Http请求消息HttpRequestMessage
    HttpRequestMessage httpRequestMessage = new HttpRequestMessage() { 
     RequestUri = new Uri($"https://finnhub.io/api/v1/quote?symbol={stockSymbol}&token={_configuration["FinnhubToken"]}"),
     Method = HttpMethod.Get
    };

    //Http响应消息HttpResponseMessage
    HttpResponseMessage httpResponseMessage = await httpClient.SendAsync(httpRequestMessage);

    //流式处理Http响应消息
    Stream stream = httpResponseMessage.Content.ReadAsStream();

    StreamReader streamReader= new StreamReader(stream);

    //将响应流读取为字符串文本
    string response = streamReader.ReadToEnd();

    //反序列化JSON数据为C#字典对象(即上步读取的字符串文本)

    Dictionary<string, object>? responseDictionary = JsonSerializer.Deserialize<Dictionary<string, object>>(response);

    if (responseDictionary == null)
     throw new InvalidOperationException("No response from finnhub server");

    if (responseDictionary.ContainsKey("error"))
     throw new InvalidOperationException(Convert.ToString(responseDictionary["error"]));

    return responseDictionary;
   }
  }
 }
}

```

# 第12章 单元测试 xUnit

xUnit 是一个流行的 .NET 单元测试框架，广泛用于 C# 项目中的自动化测试。它是 .NET Core 和 .NET Framework 中的首选单元测试工具之一。下面我将以 ASP.NET Core 项目为背景，为你整理归纳 xUnit 单元测试 的核心知识点、使用方法以及常见注意事项。

![2026-06-22-21-19-09](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-06-22-21-19-09.png)

## 12.1 xUnit 单元测试简介

xUnit 是一个基于 .NET 的单元测试框架，它与 .NET Core 有原生支持，不需要额外的 NuGet 包安装（除了 xunit 和 xunit.Abstractions），并且与 Visual Studio 和 Visual Studio Code 集成良好。

> 主要特点

- 简洁、现代的语法
- 支持并行测试
- 更轻量，没有 TestFixture、Assert.AreEqual 等旧框架的遗留特性
- 集成到 Visual Studio Test Explorer，方便查看和运行测试
- 支持 理论测试（Theory） 和 特性测试（Fact）

## 12.2 如何在 ASP.NET Core 项目中使用 xUnit

安装必要的 NuGet 包

```bash
dotnet add test YourProject.Tests xunit
dotnet add test YourProject.Tests xunit.runner.visualstudio
dotnet add test YourProject.Tests xunit.core
dotnet add test YourProject.Tests Microsoft.NET.Test.Sdk
```

或者在 VS 中通过 NuGet 安装。

## 12.3 xUnit的基本用法

### 12.3.1 被测试方法示例

```csharp

using System;
using System.Collections.Generic;
using System.Text;

namespace CRUDTest
{
    internal class MyMath
    {
        public int Add(int a, int b)
        {
            int c = a + b;
            return c;
        }
    }
}

```

### 12.3.2 测试方法示例

```csharp
namespace CRUDTest
{
    public class UnitTest1
    {
        [Fact]
        public void Test1()
        {
            // Arrange
            MyMath myMath = new MyMath();
            int a = 5;
            int b = 6;
            int expected = 11;
            // Act
            int actual = myMath.Add(a, b);
            // Assert
            Assert.Equal(expected, actual);

        }
    }
}

```

测试方法通常通过[Fact]特性进行标记，且一个测试方法的执行通常包含以下三个步骤：

- 准备【Arrange】

- 执行【Act】

- 断言【Assert】

## 12.4 xUnit 中常用的断言方法

| 断言方法 | 说明 | 示例 |
|----------|------|------|
| `Assert.Equal(expected, actual)` | 比较两个值是否相等 | `Assert.Equal(5, calc.Add(2, 3))` |
| `Assert.NotEqual(expected, actual)` | 比较两个值是否不相等 | `Assert.NotEqual(6, calc.Add(2, 3))` |
| `Assert.True(condition)` | 检查条件是否为 `true` | `Assert.True(calc.IsEven(4))` |
| `Assert.False(condition)` | 检查条件是否为 `false` | `Assert.False(calc.IsEven(5))` |
| `Assert.NotNull(obj)` | 检查对象是否不为 `null` | `Assert.NotNull(calc)` |
| `Assert.Null(obj)` | 检查对象是否为 `null` | `Assert.Null(user)` |
| `Assert.Throws<TException>(action)` | 验证某个操作是否抛出指定异常 | `Assert.Throws<ArgumentException>(() => calc.DivideByZero())` |
| `Assert.Same(expected, actual)` | 检查两个对象是否是同一个实例 | 使用较少，通常用 `Assert.Equal` |
| `Assert.Collection(actual, expected)` | 检查集合是否包含各元素 | `Assert.Collection(result, new[] {1, 2, 3})` |
| `Assert.Single(collection)` | 验证集合是否仅有 1 个元素 | `Assert.Single(list)` |
| `Assert.Empty(collection)` | 验证集合是否为空 | `Assert.Empty(list)` |
| `Assert.HasItem(collection, item)` | 验证集合是否包含某个元素 | `Assert.HasItem(list, 2)` |

## 12.5 xUnit 项目练习 CRUD

本项目的主要目的是通过CRUD项目学习单元测试xUnit！

### 12.5.1 添加国家

![2026-09-20-20-19-08](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-19-08.png)

![2026-09-20-20-19-20](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-19-20.png)

### 12.5.2 获取所有国家

![2026-09-20-20-19-41](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-19-41.png)

![2026-09-20-20-19-51](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-19-51.png)

### 12.5.3 根据国家ID获取国家

![2026-09-20-20-20-01](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-20-01.png)

![2026-09-20-20-20-11](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-20-11.png)

### 12.5.4 添加人员

![2026-09-20-20-21-47](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-21-47.png)

![2026-09-20-20-21-57](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-21-57.png)

### 12.5.5 根据人员ID获取人员

![2026-09-20-20-22-11](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-22-11.png)

![2026-09-20-20-22-20](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-22-20.png)

### 12.5.6 获取所有人员

![2026-09-20-20-22-31](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-22-31.png)

![2026-09-20-20-22-41](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-22-41.png)

### 12.5.7 获取筛选后的人员

![2026-09-20-20-22-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-22-58.png)

![2026-09-20-20-23-08](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-23-08.png)

### 12.5.8 获取排序后的人员

![2026-09-20-20-23-22](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-23-22.png)

### 12.5.9 更新人员

![2026-09-20-20-23-35](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-23-35.png)

![2026-09-20-20-23-46](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-23-46.png)

### 12.5.10 删除人员

![2026-09-20-20-24-01](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-24-01.png)

![2026-09-20-20-24-13](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-20-20-24-13.png)

## 12.6 属性路由 Attribute Routing

在 ASP.NET Core 中，属性路由（Attribute Routing） 是一种用于定义端点路由的机制，允许你在 Controller Action 方法 上直接使用属性来指定路由路径。你可以在控制器或动作方法上使用 [Route] 或 [ApiController] 属性（结合 [Route]）来定义请求的 URL 路径。这种方式 直接将路由信息添加到控制器或方法上。它允许你为控制器和动作方法定义更细粒度的路由规则，支持多种路由方式（如 GET、POST、PUT 等），并且可以定义多个路由路径。

![2026-10-11-21-19-37](https://cdn.jsdelivr.ne/gh/ankium/mindnotes@assets/bags/2026-10-11-21-19-37.jpg)

![2026-10-11-21-20-12](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-11-21-20-12.jpg)

### 12.6.1 路由令牌 Route Tokens

在控制器或者操作方法中应用属性路由时，可以使用路由令牌来自动获取控制器和操作方法的名称，而不是手动编写。

![2026-10-11-21-20-24](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-11-21-20-24.jpg)

### 12.6.2 属性路由示例代码

```csharp
using Microsoft.AspNetCore.Mvc;
using ServiceContracts;
using ServiceContracts.DTO;
using ServiceContracts.Enums;

namespace CRUDExample.Controllers
{
    [Route("[controller]")] //对Persons控制器应用属性路由（路由令牌）
    public class PersonsController : Controller
    {
        // Private field
        private readonly IPersonsService _personsService;
        private readonly ICountriesService _countriesService;

        // Constructor
        public PersonsController(IPersonsService personsService, ICountriesService countriesService)
        {
            _personsService = personsService;
            _countriesService = countriesService;
        }

        [Route("index")] //对Index方法应用属性路由
        [Route("/")]
        public IActionResult Index(string searchBy, string? searchString, string sortBy = nameof(PersonResponse.PersonName), SortOrderOptions sortOrder = SortOrderOptions.ASC)
        {

            //Search
            ViewBag.SearchFields = new Dictionary<string, string>()
            {
                {nameof(PersonResponse.PersonName),"Person Name"},
                {nameof(PersonResponse.Email),"Email"},
                {nameof(PersonResponse.DateOfBirth),"Date Of Birth"},
                {nameof(PersonResponse.Gender),"Gender"},
                {nameof(PersonResponse.CountryID),"Country"},
                {nameof(PersonResponse.Address),"Address"},
            };
            List<PersonResponse> persons = _personsService.GetFilteredPersons(searchBy, searchString);
            ViewBag.CurrentSearchBy = searchBy;
            ViewBag.CurrentSearchString = searchString;

            //Sort

            List<PersonResponse> sortedPersons = _personsService.GetSortedPersons(persons, sortBy, sortOrder);
            ViewBag.CurrentSortBy = sortBy;
            ViewBag.CurrentSortOrder = sortOrder.ToString();
            return View(sortedPersons); //Views/Persons/Index.cshtml
        }

        // Executes when the user clicks on "Create Person" hyperlink (while opening the create view)
        [Route("[action]")] //对Create方法应用属性路由（路由令牌）
        [HttpGet]
        public IActionResult Create()
        {
            List<CountryResponse> countries = _countriesService.GetAllCountries();
            ViewBag.Countries = countries;
            return View();
        }

        [Route("[action]")] //对Create方法应用属性路由（路由令牌）
        [HttpPost]
        public IActionResult Create(PersonAddRequest personAddRequest)
        {
            if (!ModelState.IsValid)
            {
                List<CountryResponse> countries = _countriesService.GetAllCountries();
                ViewBag.Countries = countries;

                ViewBag.Errors = ModelState.Values.SelectMany(v => v.Errors).Select(e => e.ErrorMessage).ToList();
                return View();
            }

            // Call the service method
            PersonResponse personResponse = _personsService.AddPerson(personAddRequest);

            // Navigate to Index action method (it makes another request to "persons/index")
            return RedirectToAction("Index", "Persons");
        }
    }
}

```
# 第13章 标签助手 Tag Helpers

## 13.1 标签助手简介

在 ASP.NET Core 中，Tag Helpers 是一种在 HTML 中使用类似 XML 的标签来生成服务器端代码的工具。它们让开发者用更接近 HTML 的方式编写 Razor 语法，并且支持了大量常用功能，如表单、链接、表单控件、导航、Bootstrap 集成等。

ASP.NET Core 从 2.0 版本开始将 Tag Helpers 纳入为默认功能，并在后续的版本中持续增强。

标签助手可以在视图中作为HTML标签或HTML属性调用，它们为现有HTML标签的属性提供值，或生成新的HTML标签。

![2026-09-29-21-19-54](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-29-21-19-54.png)

## 13.2 Tag Helpers 的作用

![2026-09-29-21-24-46](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-29-21-24-46.png)

| 作用 | 说明 |
|------|------|
| **HTML 转义控制** | 可以减少 HTML 转义的风险，**直接在 HTML 中插入 C# 代码**，而不用担心输出是否安全。 |
| **增强可读性** | 通过使用类似于 HTML 标签的格式编写代码，让 HTML 的语义更明确，**增强 HTML 与 C# 的可读性与用途分离**。 |
| **替代传统 HTML 注释** | 原先在 Razor 中使用 `@{ ... }` 代码块嵌入 HTML，Tag Helpers 提供了**更直观和更简洁的方式**处理 HTML 元素的属性。 |
| **构建动态 HTML 元素** | 通过在 HTML 标签中使用标签助手（Tag Helper），可以**动态地设置元素的属性、事件、样式、类等**。 |
| **统一的前端绑定** | 与 C# 的模型绑定、数据绑定功能集成非常紧密，简化了表单交互、数据展示等操作。


## 13.3 内置 Tag Helpers

![2026-09-29-21-21-40](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-29-21-21-40.png)

![2026-09-29-21-22-30](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-09-29-21-22-30.png)

![2026-10-12-23-24-18](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-12-23-24-18.jpg)

![2026-10-12-23-24-28](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-12-23-24-28.jpg)

![2026-10-12-23-24-38](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-12-23-24-38.jpg)

![2026-10-12-23-24-47](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-12-23-24-47.jpg)

![2026-10-12-23-29-00](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-12-23-29-00.jpg)

![2026-10-12-23-29-10](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-12-23-29-10.jpg)

以下是 ASP.NET Core 8.0 中默认内置的 Tag Helpers，并列出了它们对应的传统 HTML 标签和功能。

| Tag Helper | 对应 HTML 标签 | 功能说明 |
|------------|----------------|----------|
| `asp-action` | `<a>`、`<form>`、`<input>`等 | 指定 Action 名称（如：`<a asp-action="Index">Home</a>`） |
| `asp-controller` | `<a>`、`<form>`、`<input>`等 | 指定 Controller 名称（如：`<a asp-controller="Home" asp-action="Index">Home</a>`） |
| `asp-area` | `<a>`、`<form>`等 | 指定 Area 名称（如：`<a asp-area="Admin" asp-controller="Home" asp-action="Index">Admin Home</a>`） |
| `asp-route-*` | `<a>`、`<form>`、`<input>`等 | 用于构建路由参数（如：`<a asp-route-id="123">Details</a>`） |
| `asp-include` | `<script>`、`<style>`等 | 简化共享资源（如：`<script asp-include="script.js">`） |
| `asp-append-version` | `<script>`、`<style>`等 | 添加缓存 Busting 版本参数用于资源加载（如：版本号 `v1.0.0`） |
| `asp-page` | `<a>`、`<form>`等 | 指定 Razor Pages 的路径（用于 Razor Pages 项目） |
| `asp-page-handler` | `<a>`、`<form>`等 | 指定 Razor Pages 的处理程序（如：`?handler=Edit`） |
| `asp-route` | `<a>`、`<form>`等 | 设置路由名称（如：`asp-route-name="MyRouteName"`） |
| `asp-for` | `<input>`、`<textarea>`、`<select>`等 | 绑定到 Model 的属性（如：`<input asp-for="Model.Name">`） |
| `asp-items` | `<select>`、`<ul>`等 | 绑定到下拉列表的集合（如：`<select asp-items="Model.OPTIONS">`） |
| `asp-select` | `<select>` | 简化 select 标签绑定（如：`<select asp-select="Model.SelectedOption">`） |
| `asp-validation-for` | `<input>`、`<textarea>`等 | 显示模型验证错误（如：`<input asp-validation-for="Model.Name">`） |
| `asp-validation-summary` | `<div>` | 显示所有验证错误信息（如：`<div asp-validation-summary="All"></div>`） |
| `asp-require` | `<input>`等 | 表单验证（如：`<input asp-require="true">`） |
| `asp-enum` | `<select>` | 绑定到枚举（如：`<select asp-enum="Model.EnumProperty">`） |
| `asp-route-value` | `<a>`等 | 设置路由值（如：`<a asp-route-value="123">View Details</a>`） |
| `asp-route-url` | `<a>`等 | 设置路线的 URL（用于 JavaScript 中的动态路由） |
| `asp-intro` | `<span>` | 用于校验富文本编辑器（如：Quill）的引入 |
| `asp-connection-string` | `<connectionStrings>` | 简化对 `appsettings.json` 中 connection strings 的引用 |
| `asp-localized` | `<label>`、`<span>`等 | 简化区域化内容（如：`<span asp-localized="MyKey"></span>`） |
| `asp-query-builder` | `<input>` | 构建查询字符串或参数（如：`<input asp-query-builder="MyQuery">`） |
| `asp-verify` | `<input>` | 用于校验表单内容是否符合验证规则（如：`<input asp-verify="MyModel.Name">`） |
| `asp-blazor-route` | `<a>` | 用于 Blazor 的路由（如：`<a asp-blazor-route="MyComponent">`） |
| `asp-remember-me` | `<input>` | 用于登录表单的“记住我”复选框（如：`<input asp-remember-me="true">`） |


## 13.4 常见 Tag Helpers 与 HTML 标签的对比

Razor Page 项目中常使用的 Tag Helpers

| Tag Helper | 对应 HTML 标签 | 功能说明 |
|------------|----------------|----------|
| `asp-page` | `<a>`、`<form>`等 | 指向 Razor Page 的路径（相对于 `Pages/`目录） |
| `asp-page-handler` | `<a>`、`<form>`等 | 指定 Razor Page 的处理程序（如 `?handler=Edit`） |
| `asp-route-*` | `<a>`、`<form>`等 | 为 Razor Page 设置路由参数 |
| `asp-for` | `<input>`、`<textarea>`、`<select>`等 | 将 HTML 控件绑定到 model 的属性 |
| `asp-validation-for` | `<input>`、`<textarea>`、`<select>`等 | 显示与 model 属性相关的验证错误 |
| `asp-validation-summary` | `<div>` | 显示所有 model 的验证错误 |
| `asp-enum` | `<select>` | 枚举绑定 |
| `asp-items` | `<select>` | 绑定数据集合（如：`IEnumerable<SelectListItem>`） |
| `asp-include` | `<script>`、`<style>`等 | 包含外部资源（如：脚本、样式文件） |
| `asp-append-version` | `<script>`、`<style>`等 | 添加缓存 busting 版本号（如：`v1.0.0`） |
| `asp-connection-string` | `<connectionStrings>` | 获取 `appsettings.json` 中的连接字符串 |
| `asp-localized` | `<label>`、`<span>`等 | 获取本地化字符串（需要 `Microsoft.AspNetCore.Localization` 包） |
| `asp-route` | `<a>`、`<form>`等 | 为 Razor Page 设置路由名称（用于构建 Url） |

**说明**

- Tag Helpers 的核心是 强化 Razor 语法，将其与 HTML 结合使用，让开发者更直观地处理动态内容。
- 有些 Tag Helpers 是专门为某些场景设计（如 Blazor、JavaScript 等）。
- 如果你想自定义 Tag Helpers，可以通过 Razor Tag Helpers Provider 或 自定义 Tag Helper 类实现。

## 13.5 自定义 Tag Helpers

开发人员也可以自定义 Tag Helpers 来增强 HTML 标签的功能，支持自定义行为、属性、组件等。

- 定义 Tag Helpers

```csharp
[HtmlHelper]
public class MyCustomTagHelper : TagHelper
{
    [HtmlAttributeName("my-attr")]
    public string MyProperty { get; set; }

    public override void Process(TagHelperContext context, TagHelperOutput output)
    {
        output.TagName = "span";
        output.Content.SetContent($"Custom: {MyProperty}");
    }
}
```
- 使用 Tag Helpers

```HTML
<my-tag my-attr="Hello World"> </my-tag>
```

## 13.7 客户端验证 Client Side Validations

### 13.7.1 ASP.NET Core 客户端验证概述

在 ASP.NET Core 中，客户端验证（Client-Side Validation）是一种帮助开发者在用户提交表单之前，在浏览器端进行输入校验的技术。它能显著提高用户体验，避免不必要的服务器端请求，减少网络负载。

客户端验证通常通过 JavaScript 脚本实现，主要由 jQuery Validation 和 asp-validation 标签帮助器支持。在基于模型的 Razor 页面（Razor Pages）和 MVC 项目中广泛使用。

**核心目的**

- 在用户点击提交按钮之前，立即校验表单中的输入字段是否符合模型的要求。
- 提供即时反馈（如错误提示），帮助用户更正错误。
- 如果验证失败，阻止表单提交，并显示错误信息。

### 13.7.2 客户端验证的步骤

![2026-10-12-22-59-42](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-12-22-59-42.jpg)

**客户端验证由以下几个部分组成：**

| 组件 | 说明 |
|------|------|
| **Model Validation** | 通过数据注解（Data Annotations）定义模型中的校验规则 |
| **asp-validation-for** | 用于显示字段的验证错误 |
| **asp-validation-summary** | 用于显示所有验证错误的汇总 |
| **jquery.validate.min.js** | 使用的 JavaScript 库（通过 `Microsoft.AspNetCore.Mvc.DataAnnotations` 和 `Microsoft.AspNetCore.Mvc.Razor.Extensions` 引入） |
| **asp-for** | 绑定控件的值到模型属性 |
| **Validation attributes** | 如 `[Required]`, `[StringLength]` 等 |
| **Remote Attribute** | 可用于对输入项进行异步验证 |


# 第14章 EntityFramework Core

## 14.1 EFCore简介

EntityFramework Core是ASP.NET Core中用于数据库连接的轻量级、可扩展、跨平台框架。

![2026-10-01-20-25-42](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-01-20-25-42.png)

![2026-10-01-20-26-08](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-01-20-26-08.png)

### 14.1.1 EFCore的优势和劣势

![2026-10-01-20-26-28](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-01-20-26-28.png)

| **特性** | **优势** | **劣势** |
|----------|----------|----------|
| **开发效率** | 用 C# 代码操作数据库，避免编写大量 SQL 查询，提高开发速度。 | 对复杂 SQL 查询支持有限，无法完全取代原生 SQL。 |
| **代码可维护性** | 模型与数据库结构解耦，代码更易维护。 | 模型若是反向生成（如 Database First），可能不够灵活和可读。 |
| **数据库迁移** | `Add-Migration` 与 `Update-Database` 命令实现简单的版本控制和数据库更新。 | 对于已有数据库，需要谨慎使用 `Scaffold-DbContext`，否则容易引起模型和数据库不一致。 |
| **LINQ 支持** | 支持使用 C# LINQ 查询，更安全、更易读。 | 性能不如原生 SQL，尤其在大规模数据处理时。 |
| **跨数据库支持** | 支持多种数据库（如 SQL Server、MySQL、PostgreSQL 等）。 | 某些数据库特定功能可能需要额外配置或插件。 |
| **对象关系映射（ORM）** | 将对象模型与数据库表自动绑定，简化数据操作。 | 对于复杂的数据库结构（如存储过程、视图）映射不够直观。 |
| **内置缓存和性能优化** | 支持查询缓存、连接池等机制，优化性能。 | 需要手动优化，否则可能产生性能问题（如 N+1 查询）。 |
| **与 ASP.NET Core 无缝集成** | 提供自动依赖注入、异步操作、模型注册等支持。 | 较多配置和生命周期管理要求。 |
| **灵活性** | 可通过数据注解和 Fluent API 定制模型映射。 | 对精简的数据库设计需额外努力。 |
| **可扩展性** | 支持拦截器、值生成器、自定义查询等高级功能。 | 需要一定的专业技术背景来有效利用这些扩展。 |
| **轻量级** | 相比 EF，EF Core 更轻量、性能更好。 | 需要开发者具备一定的 ORM 理解和编码习惯。 |
| **团队协作友好** | 模型与数据库文档化，便于多人协作开发。 | 对于 SQL 专家团队，可能不适用。 |
| **适合快速开发** | 适合 MVP（Minimum Viable Product）项目，快速构建和迭代。 | 对于数据量极大或性能敏感的场景，不如原生数据库操作。 |
| **简化 SQL 注入风险** | 使用 LINQ 查询避免 SQL 注入问题。 | 无法完全避免，尤其涉及动态 SQL 场景。 |

> Entity Framework Core 提供了高效的数据库操作方式，适合大多数中型及小型 ASP.NET Core 应用，但在高性能或高度定制 SQL 的场景中需谨慎使用或结合原生 SQL。

## 14.2 EFCore开发模式

EF Core 常用 Code First 模式：先定义实体类，再通过 EF Core 自动生成数据库表结构。也支持 Database First 模式，从已有数据库生成实体类和上下文。

1. Database First（数据库优先） 模式是先创建数据库，再使用 EF Core 从数据库中反向生成模型代码。

2. Code First（代码优先） 模式是 先创建模型类，再自动生成数据库表结构。

![2026-10-01-20-27-13](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-01-20-27-13.png)

![2026-10-01-20-27-31](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-01-20-27-31.png)

### 14.2.1 两种模式如何选择

| 场景 | 推荐模式 | 说明 |
|------|----------|------|
|  **已有数据库，不会频繁变更** | **Database First** | 适合企业级项目、现有系统集成或后端服务，开发速度较快，结构稳定性强 |
|  **快速开发、新项目** | **Code First** | 适合开发阶段不明确、模型需要快速迭代的项目，结构更灵活可控 |
|  **需要高度自定义数据库结构（如表名、列名、索引等）** | **Code First** | 你可以在代码中配置 EF 如何映射表结构，而不是依赖自动反向生成 |
|  **使用了存储过程、视图或复杂的SQL操作** | **Database First** | EF Core 能很好地处理复杂SQL结构，比如自定义视图、存储过程 |
|  **团队中只有数据库专家** | **Database First** | 如果你团队中擅长 SQL，但对 C# Entity Framework 不熟悉，这个模式更适合 |
|  **团队熟悉 C#、面向对象设计** | **Code First** | 适合现代开发中的“前端-后端-数据库”分工协作模式，开发更高效 |
|  **需要对映射和关系进行高度控制** | **Code First** | 使用 Fluent API 配置实体关系、索引、约束、值生成器等 |
|  **想要使用 Code First 的迁移机制** | **Code First** | 便于代码部署和版本管理 |

## 14.3 使用EFCore

### 14.3.1 准备模型数据

 - Person模型类

 ```csharp
using System;
using System.ComponentModel.DataAnnotations;

namespace Entities
{
  /// <summary>
  /// Person domain model class
  /// </summary>
  public class Person
  {
    [Key]
    public Guid PersonID { get; set; }

    [StringLength(40)] //nvarchar(40)
    public string? PersonName { get; set; }

    [StringLength(40)]
    public string? Email { get; set; }

    public DateTime? DateOfBirth { get; set; }

    [StringLength(10)]
    public string? Gender { get; set; }

    //uniqueidentifier
    public Guid? CountryID { get; set; }

    [StringLength(200)]
    public string? Address { get; set; }

    //bit
    public bool ReceiveNewsLetters { get; set; }
  }
}

 ```

 - Country模型类

 ```csharp
using System.ComponentModel.DataAnnotations;

namespace Entities
{
  /// <summary>
  /// Domain Model for Country
  /// </summary>
  public class Country
  {
    [Key]
    public Guid CountryID { get; set; }

    public string? CountryName { get; set; }
  }
}

 ```
### 14.3.2 引入NuGet包

```powershell
Install-Package Microsoft.EntityFrameworkCore.SqlServer -ProjectName Entities -Version 10.0.14
Install-Package Microsoft.EntityFrameworkCore.Tools -ProjectName Entities -Version 10.0.14
```


### 14.3.3 创建自定义DbContext上下文类

![2026-10-01-21-05-16](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-01-21-05-16.png)

DbContext绑定到特定的数据库，而DbSet绑定到特定的表。

![2026-10-01-21-08-25](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-01-21-08-25.png)

自定义的DbContext上下文类必须继承自Microsoft.EntityFrameworkCore.DbContext类。

```csharp
using System;
using System.Collections.Generic;
using Microsoft.EntityFrameworkCore;

namespace Entities
{
  public class PersonsDbContext : DbContext
  {
    //通过DbSet将模型类绑定到对应的数据库表（一般用复数）
    public DbSet<Country> Countries { get; set; }
    public DbSet<Person> Persons { get; set; }

    //重写OnModelCreating()方法
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
      base.OnModelCreating(modelBuilder);
      //可自定义数据库表名
      modelBuilder.Entity<Country>().ToTable("Countries");
      modelBuilder.Entity<Person>().ToTable("Persons");
    }
  }
}

```

### 14.3.4 注册DbContext服务

![2026-10-02-19-10-33](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-02-19-10-33.png)

在启动项目的Program.cs文件中将DbContext添加为服务。

```csharp
builder.Services.AddDbContext<PersonsDbContext>(options => {
  options.UseSqlServer();
});
```

### 14.3.5 连接字符串

#### 14.3.5.1 Connection String in appsettings.json

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings":
  {
    "DefaultConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=PersonsDatabase;Integrated Security=True;Connect Timeout=30;Encrypt=False;TrustServerCertificate=False;ApplicationIntent=ReadWrite;MultiSubnetFailover=False"
  }
}

```

#### 14.5.3.2 AddDbContext with Connection String

```csharp
using ServiceContracts;
using Services;
using Microsoft.EntityFrameworkCore;
using Entities;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();

//add services into IoC container
builder.Services.AddSingleton<ICountriesService, CountriesService>();
builder.Services.AddSingleton<IPersonsService, PersonsService>();

//Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=PersonsDatabase;Integrated Security=True;Connect Timeout=30;Encrypt=False;TrustServerCertificate=False;ApplicationIntent=ReadWrite;MultiSubnetFailover=False

builder.Services.AddDbContext<PersonsDbContext>(options => {
  options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection"));
});

var app = builder.Build();

if (builder.Environment.IsDevelopment())
{
  app.UseDeveloperExceptionPage();
}

app.UseStaticFiles();
app.MapControllers();

app.Run();

```

### 14.3.6 种子数据

默认情况下，我们根据模型类创建的数据库表是空的，但通常我们希望向表中添加一些初始数据，称之为种子数据。使用ModelBuilder.Entity<ModelClass>().HasData(entityOjbect)方法，你可以提供相应的实体对象，当数据库最初创建时，该对象数据将以行记录的方式被插入到数据库表中。

![2026-10-02-19-24-22](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-02-19-24-22.png)

#### 14.3.6.1 准备种子数据

- Country模型类绑定数据库表的种子数据

```json
[{"CountryID":"14629847-905a-4a0e-9abe-80b61655c5cb","CountryName":"Philippines"},
{"CountryID":"56bf46a4-02b8-4693-a0f5-0a95e2218bdc","CountryName":"Thailand"},
{"CountryID":"12e15727-d369-49a9-8b13-bc22e9362179","CountryName":"China"},
{"CountryID":"8f30bedc-47dd-4286-8950-73d8a68e5d41","CountryName":"Palestinian Territory"},
{"CountryID":"501c6d33-1bbe-45f1-8fbd-2275913c6218","CountryName":"China"}]
```

- Person模型类绑定数据库表的种子数据

```json
[
  {
    "PersonID": "c03bbe45-9aeb-4d24-99e0-4743016ffce9",
    "PersonName": "Marguerite",
    "Email": "mwebsdale0@people.com.cn",
    "DateOfBirth": "1989-08-28",
    "Gender": "Female",
    "CountryID": "56bf46a4-02b8-4693-a0f5-0a95e2218bdc",
    "Address": "4 Parkside Point",
    "ReceiveNewsLetters": false
  },
  {
    "PersonID": "c3abddbd-cf50-41d2-b6c4-cc7d5a750928",
    "PersonName": "Ursa",
    "Email": "ushears1@globo.com",
    "DateOfBirth": "1990-10-05",
    "Gender": "Female",
    "CountryID": "14629847-905a-4a0e-9abe-80b61655c5cb",
    "Address": "6 Morningstar Circle",
    "ReceiveNewsLetters": false
  },
  {
    "PersonID": "c6d50a47-f7e6-4482-8be0-4ddfc057fa6e",
    "PersonName": "Franchot",
    "Email": "fbowsher2@howstuffworks.com",
    "DateOfBirth": "1995-02-10",
    "Gender": "Male",
    "CountryID": "14629847-905a-4a0e-9abe-80b61655c5cb",
    "Address": "73 Heath Avenue",
    "ReceiveNewsLetters": true
  },
  {
    "PersonID": "d15c6d9f-70b4-48c5-afd3-e71261f1a9be",
    "PersonName": "Angie",
    "Email": "asarvar3@dropbox.com",
    "DateOfBirth": "1987-01-09",
    "Gender": "Male",
    "CountryID": "12e15727-d369-49a9-8b13-bc22e9362179",
    "Address": "83187 Merry Drive",
    "ReceiveNewsLetters": true
  },
  {
    "PersonID": "89e5f445-d89f-4e12-94e0-5ad5b235d704",
    "PersonName": "Tani",
    "Email": "ttregona4@stumbleupon.com",
    "DateOfBirth": "1995-02-11",
    "Gender": "Gender",
    "CountryID": "56bf46a4-02b8-4693-a0f5-0a95e2218bdc",
    "Address": "50467 Holy Cross Crossing",
    "ReceiveNewsLetters": false
  },
  {
    "PersonID": "2a6d3738-9def-43ac-9279-0310edc7ceca",
    "PersonName": "Mitchael",
    "Email": "mlingfoot5@netvibes.com",
    "DateOfBirth": "1988-01-04",
    "Gender": "Male",
    "CountryID": "8f30bedc-47dd-4286-8950-73d8a68e5d41",
    "Address": "97570 Raven Circle",
    "ReceiveNewsLetters": false
  },
  {
    "PersonID": "29339209-63f5-492f-8459-754943c74abf",
    "PersonName": "Maddy",
    "Email": "mjarrell6@wisc.edu",
    "DateOfBirth": "1983-02-16",
    "Gender": "Male",
    "CountryID": "12e15727-d369-49a9-8b13-bc22e9362179",
    "Address": "57449 Brown Way",
    "ReceiveNewsLetters": true
  },
  {
    "PersonID": "ac660a73-b0b7-4340-abc1-a914257a6189",
    "PersonName": "Pegeen",
    "Email": "pretchford7@virginia.edu",
    "DateOfBirth": "1998-12-02",
    "Gender": "Female",
    "CountryID": "12e15727-d369-49a9-8b13-bc22e9362179",
    "Address": "4 Stuart Drive",
    "ReceiveNewsLetters": true
  },
  {
    "PersonID": "012107df-862f-4f16-ba94-e5c16886f005",
    "PersonName": "Hansiain",
    "Email": "hmosco8@tripod.com",
    "DateOfBirth": "1990-09-20",
    "Gender": "Male",
    "CountryID": "12e15727-d369-49a9-8b13-bc22e9362179",
    "Address": "413 Sachtjen Way",
    "ReceiveNewsLetters": true
  },
  {
    "PersonID": "cb035f22-e7cf-4907-bd07-91cfee5240f3",
    "PersonName": "Lombard",
    "Email": "lwoodwing9@wix.com",
    "DateOfBirth": "1997-09-25",
    "Gender": "Male",
    "CountryID": "8f30bedc-47dd-4286-8950-73d8a68e5d41",
    "Address": "484 Clarendon Court",
    "ReceiveNewsLetters": false
  },
  {
    "PersonID": "28d11936-9466-4a4b-b9c5-2f0a8e0cbde9",
    "PersonName": "Minta",
    "Email": "mconachya@va.gov",
    "DateOfBirth": "1990-05-24",
    "Gender": "Female",
    "CountryID": "501c6d33-1bbe-45f1-8fbd-2275913c6218",
    "Address": "2 Warrior Avenue",
    "ReceiveNewsLetters": true
  },
  {
    "PersonID": "a3b9833b-8a4d-43e9-8690-61e08df81a9a",
    "PersonName": "Verene",
    "Email": "vklussb@nationalgeographic.com",
    "DateOfBirth": "1987-01-19",
    "Gender": "Female",
    "CountryID": "501c6d33-1bbe-45f1-8fbd-2275913c6218",
    "Address": "9334 Fremont Street",
    "ReceiveNewsLetters": true
  }
]
```

#### 14.3.6.2 使用种子数据

```csharp
using System;
using System.Collections.Generic;
using Microsoft.EntityFrameworkCore;

namespace Entities
{
  public class PersonsDbContext : DbContext
  {
    //为Db上下文配置数据库提供程序
    public PersonsDbContext(DbContextOptions options) : base(options)
    {
    }

    public DbSet<Country> Countries { get; set; }
    public DbSet<Person> Persons { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
      base.OnModelCreating(modelBuilder);

      modelBuilder.Entity<Country>().ToTable("Countries");
      modelBuilder.Entity<Person>().ToTable("Persons");

      //Seed to Countries
      string countriesJson = System.IO.File.ReadAllText("countries.json");
      List<Country> countries = System.Text.Json.JsonSerializer.Deserialize<List<Country>>(countriesJson);

      foreach (Country country in countries)
        modelBuilder.Entity<Country>().HasData(country);


      //Seed to Persons
      string personsJson = System.IO.File.ReadAllText("persons.json");
      List<Person> persons = System.Text.Json.JsonSerializer.Deserialize<List<Person>>(personsJson);

      foreach (Person person in persons)
        modelBuilder.Entity<Person>().HasData(person);
    }
  }
}

```

### 14.3.7 数据迁移Migration

![2026-10-02-19-33-56](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-02-19-33-56.png)

#### 14.3.7.1 创建迁移

迁移，也称为代码优先迁移，是对数据库的命令，用于创建表或对现有表结构进行更改。使用迁移需要在包管理器控制台中运行一个小命令：

```bash
Add-Migration Initial
```

#### 14.3.7.2 运行迁移

Add-Migration会为迁移生成C#代码。为了运行迁移，你将运行另一个命令:

```bash
Update-Database -Verbose
```
在控制台中，你可以看到针对数据库生成并执行的所有SQL脚本。 最终结果是，数据库连同表以及初始数据已创建。

## 14.4 EFCore 中的 CRUD 操作及其原理

> EF Core 的 CRUD 操作本质上是通过 LINQ 查询语法将实体变更映射为 SQL 语句的执行，并通过 SaveChanges() 或 SaveChangesAsync() 提交变更到数据库。

### 14.4.1 CRUD 操作方式（以 Controller 为例）

1. Create（新增）

![2026-10-16-20-22-31](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-16-20-22-31.png)

```csharp
public class PostController : Controller
{
    private readonly YourDbContext _context;

    public PostController(YourDbContext context)
    {
        _context = context;
    }

    [HttpPost]
    public IActionResult Create(Post post)
    {
        _context.Posts.Add(post); // 添加实体对象
        _context.SaveChanges();   // 保存变更到数据库

        return RedirectToAction("Index");
    }
}
```

2. Read（读取）

![2026-10-16-20-23-00](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-16-20-23-00.png)

```csharp
public IActionResult Index()
{
    var posts = _context.Posts.ToList(); // 从数据库查询所有数据
    return View(posts);
}
```

3. Update（更新）

![2026-10-16-20-23-44](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-16-20-23-44.png)

```csharp
[HttpPost]
public IActionResult Edit(int id, Post updatedPost)
{
    var existingPost = _context.Posts.Find(id); // 查找原始记录
    if (existingPost == null)
        return NotFound();

    _context.Entry(existingPost).State = EntityState.Modified; // 设置为修改状态
    _context.SaveChanges(); // 保存变更

    return RedirectToAction("Index");
}
```

4. Delete（删除）

![2026-10-16-20-24-46](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-16-20-24-46.png)

```csharp
public IActionResult Delete(int id)
{
    var post = _context.Posts.Find(id);
    if (post == null)
        return NotFound();

    _context.Posts.Remove(post); // 回收实体对象
    _context.SaveChanges(); // 保存变更

    return RedirectToAction("Index");
}
```

### 14.4.2 EFCore 中 CRUD 的实现原理

![2026-10-16-20-25-35](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-16-20-25-35.png)

#### 14.4.2.1 Entity Framework Core 是“延迟加载”的 ORM 软件

EF Core 在查询数据库时，通常是 延迟加载（Lazy Loading）或 贪婪加载（Eager Loading）的形式执行，具体在 Query 时才会发起数据库请求。

#### 14.4.2.2 关键概念：Entity State 和 Change Tracker

EF Core 使用 ChangeTracker 来追踪实体的状态（如 Added, Modified, Unchanged, Deleted），在 SaveChanges() 时统一提交这些状态变更到数据库。

实体状态（Entity State）：

| 状态 | 说明 | 操作 |
|------|------|------|
| `Added` | 实体是新添加的 | 使用 `.Add()` 方法 |
| `Modified` | 实体被修改过，但未保存 | 使用 `.Update()` 方法或 `.State = EntityState.Modified` |
| `Unchanged` | 不需要保存的默认状态 | 默认，非手动操作状态 |
| `Deleted` | 实体被标记为删除 | 使用 `.Remove()` 方法 |

#### 14.4.2.3 数据库上下文（DbContext）的核心功能：

提供数据库连接（Database 属性）
管理 ChangeTracker 以追踪变更状态
提供 DbSet<TEntity> 以操作集合
提供 SaveChanges() 方法来持久化变更

> EF Core 使用 Change Tracker 来追踪哪些实体被修改、添加或删除，避免重复查询，并减少数据库交互的次数。

#### 14.4.2.4 查询（Read）
EF Core 通过 LINQ 预约查询（在 DbSet 上），会根据你的查询语法生成 SQL 语句。

```csharp
var result = _context.Posts.Where(p => p.Author == "John").ToList();
```

> ToList() 是触发数据库查询的关键，EF Core 会优化查询 SQL 并返回结果。

#### 14.4.2.5 保存变更（SaveChanges）

SaveChanges() 方法会将 Change Tracker 中记录的变更执行 SQL 操作。
实际上会调用 SaveChangesAsync()，并通过一个异步机制将变更提交到数据库。
执行的 SQL 操作取决于实体的状态：
- Added → INSERT
- Modified → UPDATE
- Deleted → DELETE

### 14.4.3 CRUD 的边界情况和注意事项

| 场景 | 说明 | 建议 |
|------|------|------|
| 使用 `Find()` 查询记录 | 快速查询，但如果记录不存在，会返回 `null` | 安全使用 `Find()` 时应判断 `null` |
| 使用 `Add()` 新增 | 实体未被加入数据库，只是进入 Change Tracker | 保存前需考量实体数据完整性 |
| 使用 `Update()` 更新 | 有些情况下可能需要你自己手动设置属性，然后再调用 `SaveChanges()` | `Update()` 仅适用于已有的实体 |
| 使用 `Remove()` 删除 | 安全删除某条记录 | 通常建议通过业务逻辑判断删除合理性 |
| 异步操作 | 使用 `SaveChangesAsync()`（推荐） | 可提高并发性能和响应速度 |

### 14.4.4 EF Core 的三层结构

为了清晰区分 CRUD 的职责和数据访问逻辑，通常会使用三层架构：


前端（Controller）     用户接口
│
├── 业务逻辑层 (Service)
│   └── 调用 DbContext 进行 CRUD 操作
│
└── 数据访问层 (DbContext)
   └── 管理实体模型和数据库交互


你的 DbContext 通常封装好了数据访问的逻辑，而不是直接暴露在 Controller 中。

## 14.5 EF 存储过程 Stored Procedures

存储过程（Stored Procedure） 是预编译的 SQL 代码集合，存储在数据库中，并能被应用程序调用。

它允许你将复杂的业务逻辑放在数据库中执行，从而减少客户端的处理量、提高性能、增强安全性，并支持参数化查询、事务控制等功能。

![2026-10-31-21-55-39](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-10-31-21-55-39.png)

> 如果你想执行多个或者复杂的数据库操作，这意味着你希望一次数据库调用执行多个SQL语句，那么在数据库中创建存储过程是最佳选择。因为使用存储过程，你会打包，意味着你将多个SQL语句组合成一个存储过程，然后你将从应用程序源代码中通过一次数据库调用调用它。

### 14.5.1 EF Core 中存储过程的作用

![2026-11-06-11-04-09](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-06-11-04-09.png)

| **作用** | **说明** |
|----------|----------|
| **提升性能** | 将复杂的逻辑封装到数据库，减少网络传输的数据量 |
| **封装业务逻辑** | 使数据库层面的逻辑更加独立和可重用 |
| **增强安全性** | 减少直接使用 SQL 语句的可能性，避免 SQL 注入风险 |
| **支持多个数据库** | EF Core 支持多种数据库，存储过程是通用的数据库特性 |
| **简化 API 设计** | 可以将存储过程映射为 C# 方法，提升应用程序的可阅读性 |
| **执行复杂操作** | 例如执行多表Join、批量更新、数据计算等 |

### 14.5.2 存储过程在 EF Core 中的实现原理

| **原理** | **说明** |
|----------|----------|
| **数据库存储** | 存储过程存储在数据库中，通过 SQL 调用 |
| **EF Core 通过 ADO.NET 调用** | EF Core 所有操作底层都基于 ADO.NET，支持调用存储过程 |
| **与 LINQ 松散关联** | EF Core 无法直接将存储过程映射为 LINQ 查询，但可以通过 `FromSqlRaw` 或 `FromSqlInterpolated` 进行调用 |
| **支持输入输出参数** | 可通过定义参数标识（如 `@ParamName`）来调用带参数的存储过程 |
| **事务机制** | EF Core 支持与数据库事务协同工作，实现原子性操作 |


### 14.5.3 如何创建存储过程？（以 SQL Server 为例）

![2026-11-06-10-47-24](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-06-10-47-24.png)

1. 创建存储过程（SQL Server）

```SQL
CREATE PROCEDURE GetCustomersByCity
    @City NVARCHAR(50)
AS
BEGIN
    SELECT * FROM Customers WHERE City = @City;
END
```

2. 创建返回多个结果的存储过程

```SQL
CREATE PROCEDURE MultipleResults
AS
BEGIN
    SELECT * FROM Customers;
    SELECT * FROM Orders;
END
```

### 14.5.4 如何在 EF Core 中使用存储过程

EF Core 支持使用存储过程进行数据操作，主要分为两种使用方式：

1. 调用存储过程（不通过 DDL，直接调用）

在 EF Core 中可以直接调用存储过程，使用 FromSqlRaw 或 FromSqlInterpolated 方法。

**示例1：** 调用无参数的存储过程

```csharp
var result = _context.MyStoredProcedure().FromSqlRaw("EXEC MyStoredProc").ToList();
```

> 你必须在 OnModelCreating 中对存储过程进行映射才能调用

**示例2：** 调用有参数的存储过程

```csharp
var result = _context.MyStoredProcedure().FromSqlRaw("EXEC MyStoredProc @Param1 = {0}, @Param2 = {1}", "val1", "val2").ToList();
```

> 注意事项：

- 先执行存储过程（没有返回的 insert/delete）使用 .ExecuteSqlRaw() 方法
- 有返回结果的存储过程，使用 .FromSqlRaw() 或 .FromSqlInterpolated() 来映射执行结果
- 参数名必须和数据库中一致
- 你需要提供一个 映射的类（DTO） 用于接受返回结果


2. 映射存储过程的返回结果（需定义实体或 DTO）

如果存储过程返回数据，你需要定义一个 IQueryable 的 DbSet，或者让 EF Core 自动映射到某个实体

**示例：** 在 OnModelCreating 中映射存储过程

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);

    modelBuilder.Entity<StoredProcResult>()
        .HasNoKey()
        .ToSqlQuery("EXEC GetCustomerData @CustomerId = {0}",
            "CustomerId");

    modelBuilder.Entity<StoredProcResult>()
        .HasNoKey()
        .ToView("StoredProcResult");
}
```

> 注意：ToSqlQuery 用于映射带参数的存储过程，ToView 类似于视图，但允许你使用 FromSqlRaw 调用。

### 14.5.5 类型映射（即返回结果如何映射到 C# 对象）

EF Core 支持将查询结果映射到多个 C# 类型，具体方法如下：

1. 调用存储过程返回多种类型对象

```csharp
var result1 = _context.Database.ExecuteSqlRaw("EXEC InsertData @Id={0}, @Name={1}", 1, "Test");
var result2 = _context.Customers.FromSqlRaw("EXEC GetCustomers @CustomerId={0}", 1).ToList();
```

2. 返回复杂结构（如匿名对象）

```csharp
var result = _context.Database.FromSqlRaw<CustomersData>("EXEC GetCustomerData @CustomerId = {0}", 1).ToList();
```

> 你可以在 EF Core 查询中 使用 FromSqlRaw 直接地将存储过程的返回结果映射到 C# 对象。

## 14.6 Fluent API

在 ASP.NET Core 中，Fluent API 是 Entity Framework Core (EF Core) 提供的一种强大的配置方式，用于在代码中 显式地定义模型与数据库之间的映射关系，而不是依赖 Data Annotations（数据注解） 或手动编写 OnModelCreating 方法。

### 14.6.1 什么是 Fluent API？

Fluent API 是使用 C# 代码配置 Entity Framework Core 的方式，替代传统的属性注解（如 [Required]、[MaxLength] 等）。

它提供了一种更 灵活、可维护 和 类型安全 的模型配置方法，尤其适合复杂的映射需求或当团队不想在模型类中使用注解时。

### 14.6.2 Fluent API 的作用

|  作用 |  说明 |
|--------|--------|
| **定义实体映射** | 明确指定实体类与数据库表的映射关系 |
| **配置属性行为** | 设置字段名称、主键、是否可为 null、约束等 |
| **定义关系（导航属性）** | 配置一对多、多对多、一对一等关系 |
| **自定义数据库架构** | 控制数据库物理结构，如索引、唯一约束等 |
| **不依赖注解** | 提供更清晰的模型配置，无需在模型类上添加额外的属性 |
| **支持类型安全** | 由于是 C# 代码，调用链更加清晰，便于维护和验证 |

### 14.6.3 使用方式

Fluent API 的配置通常在 DbContext 类的 OnModelCreating(ModelBuilder modelBuilder) 方法中完成。

![2026-11-06-19-39-21](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-06-19-39-21.png)

![2026-11-06-19-39-48](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-06-19-39-48.png)

### 14.6.4 基本用法示例

**示例 1：设置实体的表名和字段名（不使用注解）**

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Employee>()
        .ToTable("Employees")       // 表名
        .Property(e => e.Name)
        .HasColumnName("Fullname"); // 字段名
}
```

**示例 2：设置主键（典型用法）**

```csharp
modelBuilder.Entity<Employee>()
    .HasKey(e => e.Id);
```

**示例 3：设置主键长度（如使用 GUID）**

```csharp
modelBuilder.Entity<Employee>()
    .Property(e => e.Id)
    .HasConversion(v => Guid.Parse(v), v => v.ToString())
    .HasColumnName("EmployeeGuidId");
```

**示例 4：定义一对一关系**

```csharp
modelBuilder.Entity<Employee>()
    .HasOne(e => e.Profile)
    .WithOne(p => p.Employee)
    .HasForeignKey<Profile>(p => p.EmployeeId)
    .OnDelete(DeleteBehavior.Cascade);
```

**示例 5：定义一对多关系**

```csharp
modelBuilder.Entity<Customer>()
    .HasMany(c => c.Orders)
    .WithOne(o => o.Customer)
    .HasForeignKey(o => o.CustomerId);
```

**示例 6：配置索引与唯一约束**

```csharp
modelBuilder.Entity<Employee>()
    .HasIndex(e => e.Email)
    .IsUnique(); // 设置唯一索引
```

**示例 7：设置字段为可为 null（默认 EF 会根据类型自动配置）**

```csharp
modelBuilder.Entity<Employee>()
    .Property(e => e.Email)
    .IsRequired(false); // 明确设置字段可为 null
```

### 14.6.5 Fluent API 的优势

|  优势 |  说明 |
|--------|--------|
| **可读性更高** | 配置规则集中写在 `OnModelCreating` 中，不会分散在多个类中 |
| **可维护性更强** | 适合团队开发，统一风格，避免在实体类中混入配置逻辑 |
| **更加灵活** | 可以配置非常复杂的映射规则，超出属性注解的能力范围 |
| **避免冲突** | 当注解和 Fluent API 冲突时，Fluent API 会**覆盖注解配置** |
| **支持类型安全配置** | 使用 C# 代码确保配置的正确性，避免拼写错误 |
| **适合 CI/CD 或自动化构建** | 显式的代码配置比注解更易于测试和回归检查 |

### 14.6.6 Fluent API 与 Data Annotations 的差异

|  类型 |  Fluent API |  Data Annotations（属性） |
|--------|---------------|-----------------------------|
| **配置方式** | 使用 C# 方法 | 使用属性标记 |
| **可读性** | 集中且清晰 | 分散在模型类中 |
| **灵活性** | 更强，支持更复杂规则 | 相对有限 |
| **是否覆盖注解** |  覆盖 |  被注解覆盖 |
| **类型安全** |  类型安全 |  需要字符串拼写（可能出错） |
| **适合的场景** | 复杂的映射、大型项目、团队协作 | 简单的配置、快速开发 |


### 14.6.7 使用场景建议

|  场景 |  建议使用 Fluent API |
|--------|-------------------------|
| 需要复杂的映射规则（如自定义字段名、索引、约束） |  推荐 |
| 团队不希望模型类中混入各种注解 |  推荐 |
| 需要更灵活、可维护的配置方式 |  推荐 |
| 希望避免属性注解冲突 |  推荐 |
| 想让模型类更加干净简洁 |  推荐 |

### 14.6.8 注意事项

1. Fluent API 在 OnModelCreating 中定义，不能出现在 OnConfiguring 中。
2. Fluent API 配置会覆盖 Data Annotations，如果不想被覆盖，可以使用 Ignored 标记。
3. 配置顺序有讲究，通常应按照实体定义的顺序来配置，以免关系映射出错。
4. 配置既可以基于实体类，也可以基于字段或导航属性。


### 14.6.9 何时应该使用 Fluent API？

|  场景 |  是否应该使用 Fluent API |
|--------|----------------------------|
| 仅使用基本配置 |  无必要 |
| 数据库表名与实体类名不同 |  是 |
| 需要设置特定约束（如 Unique Constraint、Index）|  是 |
| 需要设置非数据库字段（如 `Id` 与 `GuidId` 映射） |  是 |
| 需要定义复杂对象关系（如查询、逆向关系、多对多） |  是 |

### 14.6.10 总结

|  特点 |  说明 |
|--------|--------|
| **语法简洁明了** | `modelBuilder.Entity(...).Property(...).HasColumnName(...)` |
| **支持关系配置** | 可以配置一对多、多对多、一对一关系 |
| **类型安全** | 使用 C# 代码而不是字符串注解 |
| **更灵活和强大** | 特别适合复杂映射和团队协作 |
| **可统一管理配置逻辑** | 而非分散在实体类中 |
| **与 Data Annotations 灵活搭配** | 可以同时使用注解和 Fluent API 来配置模型 |


**示例代码总结**

```csharp
public class EmployeeContext : DbContext
{
    public DbSet<Employee> Employees { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        modelBuilder.Entity<Employee>()
            .ToTable("Employees")                
            .Property(e => e.Name)
            .HasColumnName("Fullname");

        modelBuilder.Entity<Employee>()
            .HasOne(e => e.Profile)
            .WithOne(p => p.Employee)
            .HasForeignKey<Profile>(p => p.EmployeeId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

> Fluent API 是 Entity Framework Core 推荐的模型配置方式之一，适合需要精确控制模型映射、不希望模型类中混入注解、或者配置更复杂的数据库结构时使用。


## 14.7 EFCore中的表关系

EF Core 的 Fluent API 关系配置，核心是在 OnModelCreating 方法中，通过 HasOne / HasMany 等链式方法，精确控制实体间的导航属性、外键和删除行为。它主要用来覆盖 EF Core 的默认约定，实现更精细的控制。

![2026-11-06-20-19-50](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-06-20-19-50.png)

![2026-11-06-20-20-51](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-06-20-20-51.png)

![2026-11-06-20-21-57](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-06-20-21-57.png)

### 14.7.1 核心套路

Fluent API 的关系配置都在 DbContext 的 OnModelCreating() 方法里，基本模式是：

```csharp
HasXXX(...).WithYYY(...).HasForeignKey(...).IsRequired()...
```

- HasOne / HasMany：描述当前实体这一端的关系

- WithOne / WithMany：描述对方那一端的关系

- HasForeignKey：指定外键属性

- IsRequired：是否必填（决定外键是否可空）

### 14.7.2 关系配置

#### 14.7.2.1 一对多关系 (One-to-Many)

这是最常见的关系。配置时，通常从“依赖实体”（即“多”端）开始，或者从“主体实体”（即“一”端）开始也可以。

**场景：** 一个 User 有多个 Order。

```csharp
// 方式一：从“多”端（Order）开始配置（推荐）
modelBuilder.Entity<Order>()
    .HasOne(o => o.User)          // Order 拥有一个 User
    .WithMany(u => u.Orders)      // User 拥有多个 Order
    .HasForeignKey(o => o.UserId); // 指定 Order 上的外键

// 方式二：从“一”端（User）开始配置
modelBuilder.Entity<User>()
    .HasMany(u => u.Orders)
    .WithOne(o => o.User)
    .HasForeignKey(o => o.UserId);
```

**关键点：**

- HasForeignKey 指定外键属性，必须位于“多”端（这里是 Order.UserId）。

- 如果 WithMany() 不带参数，表示“一”端没有对应的集合导航属性。

- 如果关系是必需的（外键不可为空），可以链式调用 .IsRequired()；如果是可选的，外键属性应定义为可空类型（如 int?）。

#### 14.7.2.2 一对一关系 (One-to-One)

配置一对一关系时，必须明确谁是主体（Principal），谁是依赖（Dependent），外键放在依赖实体上。

**场景：** 一个 User 对应一个 Profile。

```csharp
modelBuilder.Entity<User>()
    .HasOne(u => u.Profile)           // User 拥有一个 Profile
    .WithOne(p => p.User)             // Profile 拥有一个 User
    .HasForeignKey<Profile>(p => p.UserId); // 外键在 Profile 上
```

**关键点：**

- 必须使用泛型版的 HasForeignKey<Profile> 来明确指定依赖实体的类型，因为 EF Core 有时无法自动推断。

- 依赖实体的外键属性通常也是它的主键，或者需要在该属性上建立唯一约束。

#### 14.7.2.3 多对多关系 (Many-to-Many)

EF Core 5 及以上版本原生支持多对多关系，无需手动创建连接实体。

**场景：** Student 和 Course 是多对多关系。

1. 简单配置（自动生成连接表）

```csharp
modelBuilder.Entity<Student>()
    .HasMany(s => s.Courses)
    .WithMany(c => c.Students);
```

EF Core 会自动创建一个名为 StudentCourse 的连接表，包含 StudentsId 和 CoursesId 两个外键。

2. 自定义连接表

如果需要指定表名、列名或添加额外属性，可以使用 UsingEntity。

```csharp
modelBuilder.Entity<Student>()
    .HasMany(s => s.Courses)
    .WithMany(c => c.Students)
    .UsingEntity<Dictionary<string, object>>(
        "StudentCourse", // 自定义连接表名
        j => j.HasOne<Course>().WithMany().HasForeignKey("CourseId"),
        j => j.HasOne<Student>().WithMany().HasForeignKey("StudentId")
    );
```

UsingEntity 提供了丰富的重载，用于配置连接表的各个方面。

#### 14.7.2.4 删除行为 (OnDelete)

使用 OnDelete 方法并传入 DeleteBehavior 枚举，可以控制删除主体实体时，依赖实体的行为。

**常用选项：**

- Cascade (级联删除)：删除主体时，自动删除依赖实体。非空外键的一对多关系默认启用此行为。

- Restrict (限制)：如果存在依赖实体，则阻止删除主体。

- SetNull (置空)：将依赖实体的外键设置为 null（要求外键可空）。

**示例：** 禁止级联删除，改为限制删除。

```csharp
modelBuilder.Entity<Department>()
    .HasOne(d => d.Administrator)
    .WithMany()
    .OnDelete(DeleteBehavior.Restrict);
```

#### 14.7.2.5 其他实用配置

- **自引用关系：** 配置指向同一实体的导航属性。例如，Category 的父子结构。

```csharp
modelBuilder.Entity<Category>()
    .HasOne(c => c.Parent)
    .WithMany(c => c.Children)
    .HasForeignKey(c => c.ParentId);
```

- **配置结构：** 建议将每个实体的配置逻辑放在独立的 IEntityTypeConfiguration<T> 类中，然后在 OnModelCreating 里通过 modelBuilder.ApplyConfigurationsFromAssembly(...) 批量加载，以保持代码整洁。

## 14.8 EF 异步操作

![2026-11-10-23-22-35](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-10-23-22-35.png)

## 14.9 文件导出

### 14.9.1 导出为PDF文件

![2026-11-10-23-19-51](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-10-23-19-51.png)

#### 14.9.1.1 安装Rotativa的NuGet包

**方式一**：使用 .NET CLI（推荐）

在解决方案根目录或任意路径下执行以下命令，将 <你的项目路径> 替换为实际的项目文件路径（如 src/MyProject/MyProject.csproj）：

```bash
cd 你的项目路径
dotnet package add Rotativa.AspNetCore --version 1.5.0
```


如果当前终端已经定位在目标项目目录下，可以简写为：

```bash
cd 你的项目路径
dotnet package add EPPlus --version 8.7.2
```

该命令会将指定版本的 EPPlus 包引用添加到项目文件中，并自动还原依赖。

**方式二**：使用 Visual Studio 包管理器控制台

在 Visual Studio 中打开“包管理器控制台”，通过 -ProjectName 参数指定目标项目：

```powershell
Install-Package Rotativa.AspNetCore -Version 1.5.0 -ProjectName <你的项目名称>
```

此命令同样支持精确指定版本和项目。

**方式三**：手动编辑项目文件

如果你的项目使用 PackageReference 格式（现代 .NET 项目默认使用），也可以直接编辑目标项目的 .csproj 文件，在 <ItemGroup> 节点内添加：

```xml
<PackageReference Include="Rotativa.AspNetCore" Version="1.5.0" />
```

保存后 Visual Studio 或 dotnet restore 会自动还原该包。

#### 14.9.1.2 配置wkhtmltopdf

**核心依赖关系**

Rotativa 在运行时，会调用 wkhtmltopdf.exe（Windows）或对应的二进制文件（Linux）来实际执行 HTML 到 PDF 的转换工作。如果找不到这个可执行文件，Rotativa 将无法工作。

下载地址：[Rotativa](https://wkhtmltopdf.org/downloads.html)

**部署时的关键点**

为了让 Rotativa 正常运行，你需要确保 wkhtmltopdf 可执行文件被正确放置：

默认路径：Rotativa（特别是 ASP.NET Core 版本）默认会在网站根目录下寻找一个名为 Rotativa 的文件夹(wwwroot/Rotativa)，并期望可执行文件就在里面。

自定义路径：如果不想用默认文件夹，可以在启动配置时通过 RotativaConfiguration.Setup(env, "你的相对路径") 来指定包含可执行文件的具体目录。

文件完整性：除了主程序 wkhtmltopdf.exe，通常还需要将同目录下的相关依赖文件（如 wkhtmltox.dll 以及特定的 VC++ 运行库 dll）一并复制过去，以防止在服务器环境出现缺失报错。


**在Program主程序中配置**

```csharp
Rotativa.AspNetCore.RotativaConfiguration.Setup(builder.Environment.WebRootPath, "Rotativa");
```

#### 14.9.1.3 创建PDF视图

在 Rotativa 中引用 CSS 文件时，需要使用绝对路径（或者能够被 wkhtmltopdf 解析的完整 URL），否则在服务器部署后，相对路径很容易失效，导致样式丢失。

**为什么需要绝对路径**

Rotativa 底层依赖 wkhtmltopdf 渲染页面。当它处理相对路径（如 ~/Content/site.css）时，需要一个明确的基准 URL 来定位文件。在本地开发环境（IIS Express）下可能碰巧能解析，但发布到 IIS 服务器后，由于工作目录或身份验证权限的变化，相对路径往往会解析失败，从而无法加载 CSS。

**解决方案**

- 使用服务器物理路径（ASP.NET MVC / .NET Framework）

如果你使用的是传统的 ASP.NET MVC，可以通过 Server.MapPath 将虚拟路径转换为服务器上的物理绝对路径。这是社区中验证过能有效解决服务器端样式丢失的方法。

```csharp
<link href="@Server.MapPath("~/Content/bootstrap.min.css")" rel="stylesheet" />
```

这种方法能确保 wkhtmltopdf 直接通过文件系统路径找到 CSS 文件。

- 使用完整的 HTTP/HTTPS URL（通用）

如果物理路径不方便，或者你使用的是 ASP.NET Core，另一种可靠的方式是在 <link> 标签中构造完整的绝对 URL。

```csharp
<link href="@($"{Context.Request.Scheme}://{Context.Request.Host}/css/site.css")" rel="stylesheet" />
```

注意：这要求 wkhtmltopdf 能够访问该 URL 地址（即服务器需要能解析自身的域名或 IP，且没有防火墙拦截内部请求）。

**视图代码**

```html
@model IEnumerable<PersonResponse>
@{
    Layout = null;
}

@*在 Rotativa 中引用 CSS 文件时，需要在 <link> 标签中构造完整的绝对 URL*@
@* <link rel="stylesheet" href="@("http://" + Context.Request.Host.ToString() + "/StyleSheet.css")" /> *@
<link href="@($"{Context.Request.Scheme}://{Context.Request.Host}/Stylesheet.css")" rel="stylesheet" />

<h1>Persons</h1>

<table class="table w-100 mt">
    <thead>
        <tr>
            <th>Person Name</th>
            <th>Email</th>
            <th>Date Of Birth</th>
            <th>Age</th>
            <th>Gender</th>
            <th>Country</th>
            <th>Address</th>
            <th>Receive News Letters</th>
        </tr>
    </thead>
    <tbody>
        @foreach (PersonResponse person in Model)
        {
            <tr>
                <td style="width:15%">@person.PersonName</td>
                <td style="width:15%">@person.Email</td>
                <td style="width:15%">@person.DateOfBirth?.ToString("yyyy-MM-dd")</td>
                <td style="width:10%">@person.Age</td>
                <td style="width:10%">@person.Gender</td>
                <td style="width:10%">@person.Country</td>
                <td style="width:10%">@person.Address</td>
                <td style="width:10%">@person.ReceiveNewsLetters</td>
            </tr>
        }
    </tbody>
</table>
```

**补充排查建议**

如果使用了绝对路径后 CSS 依然不生效，可以检查以下两点：

- 身份验证：如果你的站点启用了 Windows 身份验证，wkhtmltopdf 可能没有权限读取 CSS 文件。需要在 web.config 中为样式文件所在的目录（如 content 文件夹）添加 <allow users="*" /> 授权规则。

- 打包与压缩：如果你使用了 ASP.NET 的 Bundling 功能，默认情况下会忽略 .min.css 文件。可以尝试在 BundleConfig 中加入 bundles.IgnoreList.Clear();，或者直接引用未压缩的原始 CSS 文件进行测试。

#### 14.9.1.4 控制器调用方法

```csharp
[Route("[controller]")]
public class PersonsController : Controller
{
    [Route("[action]")]
    public async Task<IActionResult> ExportToPDF()
    {
        List<PersonResponse> persons = await _personsService.GetAllPersons();
        return new ViewAsPdf("ExportToPDF", persons,ViewData)
        {
            FileName = "Persons.pdf",
            PageMargins = new Rotativa.AspNetCore.Options.Margins(10, 10, 10, 10),
            PageOrientation = Rotativa.AspNetCore.Options.Orientation.Landscape,
            PageSize = Rotativa.AspNetCore.Options.Size.A4
        };
    }
}
```

#### 14.9.1.5 视图链接激活功能

```html
<div class="flex-1">
    <a asp-controller="Persons" asp-action="ExportToPDF" class="ml">Export to PDF</a>
</div>
```

### 14.9.2 导出为CSV文件

![2026-11-10-23-20-09](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-10-23-20-09.png)

#### 14.9.2.1 安装CsvHelper的NuGet包

```bash
cd 你的项目路径
dotnet package add CsvHelper --version 27.2.1
```

#### 14.9.2.2 接口服务

- **定义接口**

```csharp
/// <summary>
/// Returns a MemoryStream containing all persons in CSV format
/// </summary>
/// <returns>MemoryStream containing CSV data of all persons</returns>
Task<MemoryStream> GetPersonsCSV();
```

- **实现接口一**

![2026-11-10-23-20-39](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-10-23-20-39.png)

![2026-11-10-23-20-54](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-10-23-20-54.png)

```csharp
public async Task<MemoryStream> GetPersonsCSV()
{
    MemoryStream memoryStream = new MemoryStream();
    StreamWriter streamWriter = new StreamWriter(memoryStream);
    CsvWriter csvWriter = new CsvWriter(streamWriter, CultureInfo.InvariantCulture, leaveOpen: true);

    csvWriter.WriteHeader<PersonResponse>(); //PersonID,PersonName,...
    csvWriter.NextRecord();

    List<PersonResponse> persons = _db.Persons
    .Include("Country")
    .Select(temp => temp.ToPersonResponse()).ToList();

    await csvWriter.WriteRecordsAsync(persons);
    //1,abc,....

    memoryStream.Position = 0;
    return memoryStream;
}
```

- **实现接口二（改进）**

![2026-11-10-23-21-05](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-10-23-21-05.png)

```csharp
public async Task<MemoryStream> GetPersonsCSV()
{
    MemoryStream memoryStream = new MemoryStream();
    StreamWriter streamWriter = new StreamWriter(memoryStream);

    CsvConfiguration csvConfiguration = new CsvConfiguration(CultureInfo.InvariantCulture)
    {
        HasHeaderRecord = true,
        Delimiter = ","
    };

    CsvWriter csvWriter = new CsvWriter(streamWriter,csvConfiguration);
    csvWriter.WriteField(nameof(PersonResponse.PersonName));
    csvWriter.WriteField(nameof(PersonResponse.Email));
    csvWriter.WriteField(nameof(PersonResponse.DateOfBirth));
    csvWriter.WriteField(nameof(PersonResponse.Age));
    csvWriter.WriteField(nameof(PersonResponse.Gender));
    csvWriter.WriteField(nameof(PersonResponse.Country));
    csvWriter.WriteField(nameof(PersonResponse.Address));
    csvWriter.WriteField(nameof(PersonResponse.ReceiveNewsLetters));
    csvWriter.NextRecord();

    List<PersonResponse> allPersons = _db.Persons.Include("Country").Select(temp => temp.ToPersonResponse()).ToList();
    foreach (PersonResponse person in allPersons)
    {
        csvWriter.WriteField(person.PersonName);
        csvWriter.WriteField(person.Email);
        if (person.DateOfBirth.HasValue)
        {
            csvWriter.WriteField(person.DateOfBirth.Value.ToString("yyyy-MM-dd"));
        }
        else
        {
            csvWriter.WriteField(string.Empty);
        }
        csvWriter.WriteField(person.Age);
        csvWriter.WriteField(person.Gender);
        csvWriter.WriteField(person.Country);
        csvWriter.WriteField(person.Address);
        csvWriter.WriteField(person.ReceiveNewsLetters);
        csvWriter.NextRecord();
        csvWriter.Flush();
    }

    memoryStream.Position = 0;
    return memoryStream;
}
```

#### 14.9.2.3 控制器调用方法

```csharp
[Route("[controller]")]
public class PersonsController : Controller
{
    [Route("[action]")]
    public async Task<IActionResult> ExportToCSV()
    {
        MemoryStream memoryStream = await _personsService.GetPersonsCSV();
        return File(memoryStream, "application/octet-stream", "Persons.csv");
    }
}
```

#### 14.9.2.4 视图链接激活功能

```html
<div class="flex-1">
    <a asp-controller="Persons" asp-action="ExportToCSV" class="ml">Export to CSV</a>
</div>
```

### 14.9.3 导出为Excel文件

![2026-11-10-23-21-25](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-10-23-21-25.png)

#### 14.9.3.1 安装EPPlus的NuGet包

```bash
cd 你的项目路径
dotnet package add EPPlus --version 8.7.2
```

#### 14.9.3.2 许可证配置

##### 14.9.3.2.1 Via Code

EPPlus 8 在商业场景下需要设置许可证。自 5 版本起，使用时必须显式设置 ExcelPackage.LicenseContext，否则可能抛出异常。非商业用途可参考官方说明配置 SetNonCommercialPersonal 或 SetNonCommercialOrganization。

**EPPlus 8（最新版）**

配置方式变为使用 License 静态属性，且非商业使用需声明身份：

```csharp

// 商业用途：填入购买的密钥
ExcelPackage.License.SetCommercial("你的商业许可证密钥");

// 非商业用途：填入个人姓名或组织名称
ExcelPackage.License.SetNonCommercialPersonal("你的名字");
// 或 ExcelPackage.License.SetNonCommercialOrganization("组织名");

```

注意：非商业模式下，EPPlus 会占用工作簿的“注释”和“标签”字段来写入许可信息。

**EPPlus 5 / 6 / 7（旧版）**

配置方式为简单的枚举值：

```csharp
ExcelPackage.LicenseContext = LicenseContext.Commercial; // 商业
// 或
ExcelPackage.LicenseContext = LicenseContext.NonCommercial; // 非商业

```

##### 14.9.3.2.2 Via appSettings.json

```json
{
    {
    "EPPlus": {
        "ExcelPackage": {
            "License": "Commercial:<Your License Key here>" //The license context used
            }
        }
    }
}
```

##### 14.9.3.2.3 Via app/web.config

```xml
<appSettings>
    <!--The license context used-->
    <add key="EPPlus:ExcelPackage.License" value="NonCommercialPersonal:Your Name" /> //..or use "NonCommercialOrganization:Your Organizations name" 
</appSettings>
```

##### 14.9.3.2.4 Set the environment variable 'EPPlusLicenseContext'

This might be the easiest way of configuring this. Just as above, set the variable EPPlusLicense.
这可能是一种最简单的配置方法。正如上面所述，设置变量 EPPlusLicense。

#### 14.9.3.3 接口服务

- **定义接口**

```csharp
/// <summary>
/// Returns persons data in Excel format as a MemoryStream
/// </summary>
/// <returns>Returns persons data in Excel format</returns>
Task<MemoryStream> GetPersonsExcel();
```

- **实现接口**

```csharp
public async Task<MemoryStream> GetPersonsExcel()
{
    MemoryStream memoryStream = new MemoryStream();
    // Set the Non-commercial license context for EPPlus
    ExcelPackage.License.SetNonCommercialPersonal("ankium");
    using (ExcelPackage excelPackage = new ExcelPackage(memoryStream))
    {
        ExcelWorksheet worksheet = excelPackage.Workbook.Worksheets.Add("Persons");
        // Add header row
        worksheet.Cells[1, 1].Value = nameof(PersonResponse.PersonName);
        worksheet.Cells[1, 2].Value = nameof(PersonResponse.Email);
        worksheet.Cells[1, 3].Value = nameof(PersonResponse.DateOfBirth);
        worksheet.Cells[1, 4].Value = nameof(PersonResponse.Age);
        worksheet.Cells[1, 5].Value = nameof(PersonResponse.Gender);
        worksheet.Cells[1, 6].Value = nameof(PersonResponse.Country);
        worksheet.Cells[1, 7].Value = nameof(PersonResponse.Address);
        worksheet.Cells[1, 8].Value = nameof(PersonResponse.ReceiveNewsLetters);
        // Apply formatting to header row
        using (ExcelRange headerCells = worksheet.Cells[1, 1, 1, 8])
        {
            headerCells.Style.Font.Bold = true;
            headerCells.Style.Fill.PatternType = OfficeOpenXml.Style.ExcelFillStyle.Solid;
            headerCells.Style.Fill.BackgroundColor.SetColor(System.Drawing.Color.LightGray);
        }
        // Add data rows
        List<PersonResponse> allPersons = _db.Persons.Include("Country").Select(temp => temp.ToPersonResponse()).ToList();
        int rowIndex = 2;
        foreach (PersonResponse person in allPersons)
        {
            worksheet.Cells[rowIndex, 1].Value = person.PersonName;
            worksheet.Cells[rowIndex, 2].Value = person.Email;
            if (person.DateOfBirth.HasValue)
            {
                worksheet.Cells[rowIndex, 3].Value = person.DateOfBirth.Value.ToString("yyyy-MM-dd");
            }
            else
            {
                worksheet.Cells[rowIndex, 3].Value = string.Empty;
            }
            worksheet.Cells[rowIndex, 4].Value = person.Age;
            worksheet.Cells[rowIndex, 5].Value = person.Gender;
            worksheet.Cells[rowIndex, 6].Value = person.Country;
            worksheet.Cells[rowIndex, 7].Value = person.Address;
            worksheet.Cells[rowIndex, 8].Value = person.ReceiveNewsLetters;
            rowIndex++;
        }
        // Auto-fit columns for better visibility
        worksheet.Cells[worksheet.Dimension.Address].AutoFitColumns();
        // Save the Excel package to the memory stream
        await excelPackage.SaveAsync();
    }
    // Reset the position of the memory stream to the beginning
    memoryStream.Position = 0;
    return memoryStream;
}
```

#### 14.9.3.4 控制器调用方法

```csharp
[Route("[controller]")]
public class PersonsController : Controller
{
    [Route("[action]")]
    public async Task<IActionResult> ExportToExcel()
    {
        MemoryStream memoryStream = await _personsService.GetPersonsExcel();
        return File(memoryStream, "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", "Persons.xlsx");
    }
}
```

#### 14.9.3.5 视图链接激活功能

```html
<div class="flex-1">
    <a asp-controller="Persons" asp-action="ExportToExcel" class="ml">Export to Excel</a>
</div>
```

## 14.10 Excel 文件上传

### 14.10.1 安装NuGet包Microsoft.AspNetCore.Http

```bash
cd 你的接口项目路径
dotnet package add Microsoft.AspNetCore.Http --version 2.3.14
cd 你的实现接口项目路径
dotnet package add EPPlus --version 8.7.2
```

### 14.10.2 接口服务

- **定义接口**

此处，接口参数IFormFile来自于NuGet包Microsoft.AspNetCore.Http。

```csharp
/// <summary>
/// Uploads countries from an excel file.
/// </summary>
/// <param name="file">The Excel file containing country data to upload.</param>
/// <returns>The number of countries successfully uploaded.</returns>
Task<int> UploadCountriesFromExcelFile(IFormFile file);
```

- **实现接口**

此处，使用ExcelPackage需要安装NuGet包EPPlus。

```csharp
public async Task<int> UploadCountriesFromExcelFile(IFormFile file)
{
    MemoryStream memoryStream = new MemoryStream();
    await file.CopyToAsync(memoryStream);
    int countriesAddedCount = 0;

    // Set the Non-commercial license context for EPPlus
    ExcelPackage.License.SetNonCommercialPersonal("ankium");
    using (ExcelPackage excelPackage = new ExcelPackage(memoryStream))
    {
        ExcelWorksheet worksheet = excelPackage.Workbook.Worksheets[0];
        int rowCount = worksheet.Dimension.Rows;
        for (int row = 2; row <= rowCount; row++)
        {
            string countryName = worksheet.Cells[row, 1].Value?.ToString()?.Trim() ?? string.Empty;
            if (!string.IsNullOrWhiteSpace(countryName) &&
                !_db.Countries.ToList().Any(temp => string.Equals(temp.CountryName, countryName, StringComparison.OrdinalIgnoreCase)))
            {
                Country country = new Country
                {
                    //CountryID = Guid.NewGuid(),
                    CountryName = countryName
                };
                _db.Countries.Add(country);
                await _db.SaveChangesAsync();
                countriesAddedCount++;
            }
        }
    }
    return countriesAddedCount;
}
```

### 14.10.3 控制器调用方法

```csharp
using Microsoft.AspNetCore.Mvc;
using ServiceContracts;

namespace CRUDExample.Controllers
{
    [Route("controller")]
    public class CountriesController : Controller
    {
        private readonly ICountriesService _countriesService;
        public CountriesController(ICountriesService countriesService)
        {
            _countriesService = countriesService;
        }

        [HttpGet]
        [Route("action")]
        public IActionResult UploadFromExcel()
        {
            return View();
        }

        [HttpPost]
        [Route("action")]
        public async Task<IActionResult> UploadFromExcel(IFormFile excelFile)
        {
            if (excelFile == null || excelFile.Length == 0)
            {
                ViewBag.Message = "Please select an Excel file.";
                return View();
            }

            if(!Path.GetExtension(excelFile.FileName).Equals(".xlsx",StringComparison.OrdinalIgnoreCase))
            {
                ViewBag.Message = "Invalid file format. Please upload an Excel file with .xlsx extension.";
                return View();
            }

            int uploadedCount = await _countriesService.UploadCountriesFromExcelFile(excelFile);
            ViewBag.Message = $"{uploadedCount} countries uploaded successfully.";
            return View();
        }

    }
}

```

### 14.10.4 上传视图 HttpGet

对应控制器中的HttpGet操作方法

```html
<ul>
    <li>
        <a asp-controller="Countries" asp-action="UploadFromExcel">Upload Countries from Excel</a>
    </li>
</ul>
```

### 14.10.5 上传视图 HttpPost

对应控制器中的HttpPost操作方法

```html
@{
    ViewBag.Title = "Upload from Excel";
}

<h2>Upload Countries from Excel</h2>

<div class="w-50">
    <form method="post" enctype="multipart/form-data" asp-controller="Countries" asp-action="UploadFromExcel">
        @*ExcelFile*@
        <div class="form-field flex">
           <div class="w-25">
             <label class="form-label pt">Select Excel File</label>
           </div>
            <div class="flex-1">
                <input type="file" class="form-input" id="excelFile" name="excelFile" accept=".xlsx,.xls" />
                <div class="text-red">@ViewBag.ErrorMessage</div>
                <div class="text-green">@ViewBag.Message</div>
            </div>
        </div>

        <div class="form-field flex">
            <div class="w-25"></div>
            <div class="flex-1">
                <button type="submit" class="button button-green-back">Upload</button>
            </div>
        </div>
    </form>
</div>
```

# 第15章 单元测试进阶 Advanced Unit Testing 

## 15.1 单元测试最佳实践 Best Practices of Unit Tests

在 C# 单元测试中，遵循 最佳实践 可以有效提高测试的可维护性、可读性和可靠性，同时提升代码质量、可测试性（Testability） 和团队协作效率。

![2026-11-17-19-37-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-17-19-37-58.png)

![2026-11-17-19-38-15](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-17-19-38-15.png)

**单元测试最佳实践规则**

- 隔离/独立运行：与任何其他依赖项（如文件系统或者数据库）分离

- 一次测试一个方法：单个测试用例中不应测试多个方法

- 无序执行：可按任意顺序执行

- 快速：测试应耗时很少（几毫秒）

- 可重复性：测试可以重复运行，但如果实际源代码没有变化，则应给出相同的结果

- 及时性：编写测试用例所花费的时间不应超过编写被测试代码所需的时间

## 15.2 模拟 DbContext

![2026-11-17-20-11-08](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-17-20-11-08.png)

![2026-11-17-20-11-18](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-17-20-11-18.png)

![2026-11-17-20-11-28](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-17-20-11-28.png)

**示例代码**

```csharp

using System;
using System.Collections.Generic;
using System.Text;
using Entities;
using Microsoft.EntityFrameworkCore;
using ServiceContracts;
using ServiceContracts.DTO;
using Services;
using System.Threading.Tasks;
using EntityFrameworkCoreMock;
using Moq;

namespace CRUDTest
{
    public class CountriesServiceTest
    {
        private readonly ICountriesService _countriesService;

        // Constructor to initialize the CountriesService instance
        public CountriesServiceTest()
        {
            // Create a mock DbContext using EntityFrameworkCoreMock
            DbContextMock<ApplicationDbContext> dbContextMock = new DbContextMock<ApplicationDbContext>(new DbContextOptionsBuilder<ApplicationDbContext>().Options);

            // Create a mock DbSet for Countries
            var countriesInitialData = new List<Country>() { };
            dbContextMock.CreateDbSetMock(temp => temp.Countries, countriesInitialData);

            // Get the mock DbContext object from the DbContextMock
            ApplicationDbContext dbContext = dbContextMock.Object;

            // Use the mock DbContext to create an instance of CountriesService
            _countriesService = new CountriesService(dbContext);
        }
    }
}

```

## 15.3 AutoFixture

在几乎每个单元测试用例中，经常做同一件事情：我们尝试创建一个带有假数据的虚拟模型对象。

为了减少手动创建模型对象的开销，如果有一个库能自动用假数据或测试数据填充模型对象，那会更好。

这正是AutoFixture的作用。

AutoFixture是一个第三方库或包，它能轻松创建模型对象并在其中填充假数据。

![2026-11-17-21-16-33](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-17-21-16-33.png)

![2026-11-17-21-16-46](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-17-21-16-46.png)

![2026-11-17-21-27-04](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-17-21-27-04.png)

**手动创建模型对象的示例代码**

```csharp
using Entities;
using EntityFrameworkCoreMock;
using Microsoft.EntityFrameworkCore;
using ServiceContracts;
using ServiceContracts.DTO;
using ServiceContracts.Enums;
using Services;
using System;
using System.Collections.Generic;
using System.Text;
using System.Threading.Tasks;
using Xunit;
using Xunit.Abstractions;

namespace CRUDTest
{
    public class PersonsServiceTest
    {
        // private fields
        private readonly IPersonsService _personsService;
        private readonly ICountriesService _countriesService;
        private readonly ITestOutputHelper _testOutputHelper;

        // constructor
        public PersonsServiceTest(ITestOutputHelper testOutputHelper)
        {
            // Create a mock DbContext using EntityFrameworkCoreMock
            DbContextMock<ApplicationDbContext> dbContextMock = new DbContextMock<ApplicationDbContext>(new DbContextOptionsBuilder<ApplicationDbContext>().Options);

            // Create a mock DbSet for Countries
            var countriesInitialData = new List<Country>() { };
            var personsInitialData = new List<Person>() { };
            dbContextMock.CreateDbSetMock(temp => temp.Countries, countriesInitialData);
            dbContextMock.CreateDbSetMock(temp => temp.Persons, personsInitialData);

            // Get the mock DbContext object from the DbContextMock
            ApplicationDbContext dbContext = dbContextMock.Object;

            // Use the mock DbContext to create instances of CountriesService and PersonsService
            _countriesService = new CountriesService(dbContext);
            _personsService = new PersonsService(dbContext, _countriesService);

            _testOutputHelper = testOutputHelper;
        }

        // when we supply proper PersonAddRequest object, it should insert the person into persons list ，then it should return PersonResponse object with newly generated PersonID
        [Fact]
        public async Task AddPerson_ProperPersonAddRequest_ReturnsPersonResponseWithNewlyGeneratedPersonID()
        {
            //Arrange
            PersonAddRequest? personAddRequest = new PersonAddRequest()
            {
                PersonName = "John Doe",
                Email = "john@msn.cn",
                DateOfBirth = DateTime.Parse("2002-12-15"),
                Address = "123 Main St",
                CountryID = Guid.NewGuid(),
                Gender = GenderOptions.Male,
                ReceiveNewsLetters = true
            };
            // Act
            PersonResponse person_response_from_add = await _personsService.AddPerson(personAddRequest);
            List<PersonResponse> person_list = await _personsService.GetAllPersons();

            // Assert
            Assert.True(person_response_from_add.PersonID != Guid.Empty);
            Assert.Contains(person_response_from_add, person_list);
        }        
    }
}
```

**使用AutoFixture创建模型对象的示例代码**

```csharp
using Entities;
using EntityFrameworkCoreMock;
using Microsoft.EntityFrameworkCore;
using ServiceContracts;
using ServiceContracts.DTO;
using ServiceContracts.Enums;
using Services;
using System;
using System.Collections.Generic;
using System.Text;
using System.Threading.Tasks;
using Xunit;
using Xunit.Abstractions;
using AutoFixture;

namespace CRUDTest
{
    public class PersonsServiceTest
    {
        // private fields
        private readonly IPersonsService _personsService;
        private readonly ICountriesService _countriesService;
        private readonly ITestOutputHelper _testOutputHelper;
        private readonly IFixture _fixture;

        // constructor
        public PersonsServiceTest(ITestOutputHelper testOutputHelper)
        {
            _fixture = new Fixture();

            // Create a mock DbContext using EntityFrameworkCoreMock
            DbContextMock<ApplicationDbContext> dbContextMock = new DbContextMock<ApplicationDbContext>(new DbContextOptionsBuilder<ApplicationDbContext>().Options);

            // Create a mock DbSet for Countries
            var countriesInitialData = new List<Country>() { };
            var personsInitialData = new List<Person>() { };
            dbContextMock.CreateDbSetMock(temp => temp.Countries, countriesInitialData);
            dbContextMock.CreateDbSetMock(temp => temp.Persons, personsInitialData);

            // Get the mock DbContext object from the DbContextMock
            ApplicationDbContext dbContext = dbContextMock.Object;

            // Use the mock DbContext to create instances of CountriesService and PersonsService
            _countriesService = new CountriesService(dbContext);
            _personsService = new PersonsService(dbContext, _countriesService);

            _testOutputHelper = testOutputHelper;
        }

        // when we supply proper PersonAddRequest object, it should insert the person into persons list ，then it should return PersonResponse object with newly generated PersonID
        [Fact]
        public async Task AddPerson_ProperPersonAddRequest_ReturnsPersonResponseWithNewlyGeneratedPersonID()
        {
            // Arrange
            // PersonAddRequest? personAddRequest = _fixture.Create<PersonAddRequest>();
            // If you want to set specific values for certain properties, you can use the With method to customize the generated object. For example, if you want to set the Email property to a specific value, you can do it like this:
            PersonAddRequest? personAddRequest = _fixture.Build<PersonAddRequest>()
                .With(temp => temp.Email, "someone@example.com")
                .Create();

            // Act
            PersonResponse person_response_from_add = await _personsService.AddPerson(personAddRequest);
            List<PersonResponse> person_list = await _personsService.GetAllPersons();

            // Assert
            Assert.True(person_response_from_add.PersonID != Guid.Empty);
            Assert.Contains(person_response_from_add, person_list);
        }        
    }
}
```

在AutoFixture中，我们有两种方法，即Create和Build方法。如果你想基于相应数据类型用默认值初始化所有模型对象属性，那么可用使用Create方法，但如果你想自定义某些属性值，在这种情况下，你可以使用Build，然后接着用使用Create方法。

## 15.4 流畅断言 Fluent Assertion

![2026-11-18-20-50-15](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-18-20-50-15.png)

![2026-11-18-20-50-27](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-18-20-50-27.png)

![2026-11-18-20-50-45](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-18-20-50-45.png)

![2026-11-18-20-50-56](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-18-20-50-56.png)

![2026-11-18-20-51-09](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-18-20-51-09.png)

![2026-11-18-20-51-24](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-18-20-51-24.png)

![2026-11-18-20-51-35](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-18-20-51-35.png)

![2026-11-18-20-51-56](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-18-20-51-56.png)

![2026-11-18-20-52-07](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-18-20-52-07.png)

![2026-11-18-20-52-18](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-18-20-52-18.png)

![2026-11-18-20-52-28](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-18-20-52-28.png)

## 15.5 仓储模式 Repository Pattern

在 ASP.NET Core 开发中，仓储模式（Repository Pattern） 是一种用于 抽象数据访问逻辑，提高应用程序 可维护性、可测试性、可扩展性 的重要设计模式。它将数据访问层与业务逻辑层进行解耦，为业务层提供统一的数据访问接口，而不直接操作数据库 ORM。

![2026-11-19-20-38-50](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-19-20-38-50.png)

### 15.5.1 仓储模式的作用

|  作用 |  说明 |
|--------|--------|
| **解耦数据访问与业务逻辑** | 将数据访问逻辑封装，确保业务逻辑不依赖数据库或 ORM 的具体实现 |
| **提高代码可维护性** | 集中管理数据访问代码，便于后续修改、升级或替换数据库类型 |
| **提升代码可测试性** | 便于使用 **Mock** 仓储来测试业务逻辑，而无需真实数据库调用 |
| **支持多数据源** | 可以轻松对接不同数据库（如 SQL Server、MongoDB、In-memory 数据库等） |
| **统一数据访问接口** | 增加统一的 CRUD 接口（创建、读取、更新、删除），便于后续扩展 |
| **减少重复代码** | 将相同的数据操作逻辑集中到仓储类中，降低业务类中重复的 DB 操作代码 |

### 15.5.2 仓储模式的特点

|  特点 |  解释 |
|--------|--------|
| **单一职责原则（SRP）** | 每个仓库只负责数据访问，不包含业务逻辑 |
| **依赖注入（DI）支持** | 仓储接口可以通过 DI 注入到业务层中，便于测试和替换实现 |
| **支持接口编程** | 通过接口抽象数据访问层，隔离布局面向具体实现 |
| **减少耦合** | 应用程序和数据库之间通过仓储接口沟通，避免紧耦合 |
| **可扩展性强** | 使用不同仓储实现可轻松切换数据库（如从 SQL Server 切换到 In-memory 数据库） |
| **易于mock测试** | 通过 mock 仓储可方便地在测试中模拟数据访问行为，避免真实数据访问 |

### 15.5.3 仓储模式的基本结构 （以 ASP.NET Core 为例）

[业务类] 
     依赖仓储接口（IRepository<T>）
[仓储接口 IRepository<T>]
     定义通用的 CRUD 方法（如 Get、Find、Add、Update、Delete 等）
[仓储实现 Repository<T>]
     使用 EF Core、Dapper 等实现具体方法
[数据访问层（Data Access Layer）]
     实现仓储接口，使用数据库连接进行实际操作

### 15.5.4 仓储模式示例（EF Core 实现）

1. 定义仓储接口

```csharp
using Entities;

namespace RepositoryContracts
{
    public interface ICountriesRepository
    {
        Task<Country> AddCountry(Country country);
        Task<List<Country>> GetAllCountries();
        Task<Country?> GetCountryByCountryId(Guid countryId);
        Task<Country?> GetCountryByCountryName(string countryName);
    }
}

```

2. 实现仓储接口（使用 EF Core）

```csharp
using RepositoryContracts;
using Microsoft.EntityFrameworkCore;
using Entities;

namespace Repository
{
    public class CountriesRepository:ICountriesRepository
    {
        private readonly ApplicationDbContext _db;
        public CountriesRepository(ApplicationDbContext db)
        {
            _db = db;
        }

        public async Task<Country> AddCountry(Country country)
        {
            _db.Countries.Add(country);
            await _db.SaveChangesAsync();
            return country;
        }

        public Task<List<Country>> GetAllCountries()
        {
            return _db.Countries.ToListAsync();
        }

        public async Task<Country?> GetCountryByCountryId(Guid countryId)
        {
            return await _db.Countries.FirstOrDefaultAsync(temp => temp.CountryID == countryId);
        }

        public async Task<Country?> GetCountryByCountryName(string countryName)
        {
            return await _db.Countries.FirstOrDefaultAsync(temp => temp.CountryName == countryName);
        }
    }
}

```

3. 在业务类中使用仓储接口

```csharp
using ServiceContracts;
using ServiceContracts.DTO;
using Entities;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Http;
using OfficeOpenXml;
using RepositoryContracts;

namespace Services
{
    public class CountriesService : ICountriesService
    {
        // private field to store the list of countries
        private readonly ICountriesRepository _countriesRepository;

        // constructor
        public CountriesService(ICountriesRepository countriesRepository)
        {
            _countriesRepository = countriesRepository;
        }

        public async Task<CountryResponse> AddCountry(CountryAddRequest? countryAddRequest)
        {
            // Validation: Check if countryAddRequest is null
            if (countryAddRequest == null)
            {
                throw new ArgumentNullException(nameof(countryAddRequest));
            }

            // Validation: Check if CountryName is null or empty
            if (string.IsNullOrWhiteSpace(countryAddRequest.CountryName))
            {
                throw new ArgumentException("Country name cannot be null or empty.", nameof(countryAddRequest.CountryName));
            }

            // Validation: Check if a country with the same name already exists in the _countries list
            if (await _countriesRepository.GetCountryByCountryName(countryAddRequest.CountryName) != null)
            {
                throw new ArgumentException($"Country with name '{countryAddRequest.CountryName}' already exists.", nameof(countryAddRequest.CountryName));
            }

            // Convert object from CountryAddRequest to Country type
            Country country = countryAddRequest.ToCountry();

            // Generate new GUID for CountryID
            country.CountryID = Guid.NewGuid();

            // Add country object into _contries list
            await _countriesRepository.AddCountry(country);

            // Convert object from Country type to CountryResponse type and return
            return country.ToCountryResponse();
        }

        public async Task<List<CountryResponse>> GetAllCountries()
        {
            List<Country> countries = await _countriesRepository.GetAllCountries();
            return countries.Select(country => country.ToCountryResponse()).ToList();
        }

        public async Task<CountryResponse?> GetCountryByCountryID(Guid? countryID)
        {
            if (countryID == null || countryID == Guid.Empty)
            {
                return null;
            }

            Country? country_response_from_list = await _countriesRepository.GetCountryByCountryId(countryID.Value);
            if (country_response_from_list == null)
            {
                return null;
            }
            else
            {
                return country_response_from_list.ToCountryResponse();
            }
        }

        public async Task<int> UploadCountriesFromExcelFile(IFormFile file)
        {
            MemoryStream memoryStream = new MemoryStream();
            await file.CopyToAsync(memoryStream);
            int countriesAddedCount = 0;

            // Set the Non-commercial license context for EPPlus
            ExcelPackage.License.SetNonCommercialPersonal("ankium");
            using (ExcelPackage excelPackage = new ExcelPackage(memoryStream))
            {
                ExcelWorksheet worksheet = excelPackage.Workbook.Worksheets[0];
                int rowCount = worksheet.Dimension.Rows;
                for (int row = 2; row <= rowCount; row++)
                {
                    string countryName = worksheet.Cells[row, 1].Value?.ToString()?.Trim() ?? string.Empty;
                    if (!string.IsNullOrWhiteSpace(countryName) &&
                        await _countriesRepository.GetCountryByCountryName(countryName) == null)
                    {
                        Country country = new Country
                        {
                            //CountryID = Guid.NewGuid(),
                            CountryName = countryName
                        };
                        await _countriesRepository.AddCountry(country);
                        countriesAddedCount++;
                    }
                }
            }
            return countriesAddedCount;
        }
    }
}

```

### 15.5.5 模拟仓储 Mocking the Repository

#### 15.5.5.1 模拟仓储原理

![2026-11-21-21-43-54](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-21-21-43-54.png)

模拟仓储（Mock Repository）的原理是通过 模拟（Mocking） 的方式，创建一个伪数据访问层（不实际访问数据库），从而实现：

> 在单元测试中替代真实数据访问逻辑，以便独立测试业务逻辑而不依赖实际数据库或外部系统。

#### 15.5.5.2 模拟仓储示例

![2026-11-21-21-44-09](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-21-21-44-09.png)

**在正常的分层架构中，调用流程如下：**

控制器——>业务逻辑——>调用仓储——>数据访问层

**在单元测试中，我们的调用流程如下：**

单元测试用例PersonsServiceTest.cs——>业务逻辑接口IPersonsService.cs——>实现业务逻辑PersonsService.cs——>仓储接口IPersonsRepository.cs——>实现仓储接口PersonsRepository.cs模

**在模拟仓储中，调用流程如下：**

为单元测试PersonsServiceTest.cs——>业务逻辑接口IPersonsService.cs——>实现业务逻辑PersonsService.cs——>模拟仓储Mock<IPersonsRepository>

![2026-11-21-22-01-06](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-21-22-01-06.png)

1. 注册仓储接口

```csharp
using ServiceContracts;
using Services;
using Microsoft.EntityFrameworkCore;
using Entities; 
using RepositoryContracts;
using Repositories;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();

// Use dependency injection to register services and repositories
builder.Services.AddScoped<ICountriesService, CountriesService>();
builder.Services.AddScoped<IPersonsService, PersonsService>();
builder.Services.AddScoped<ICountriesRepository, CountriesRepository>();
builder.Services.AddScoped<IPersonsRepository, PersonsRepository>();

// Add DbContext with SQL Server provider
builder.Services.AddDbContext<ApplicationDbContext>(options =>
{
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection"));
});

//Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=PersonsDatabase;Integrated Security=True;Connect Timeout=30;Encrypt=True;Trust Server Certificate=False;Application Intent=ReadWrite;Multi Subnet Failover=False;Command Timeout=30
var app = builder.Build();

if (app.Environment.IsDevelopment()){
    app.UseDeveloperExceptionPage();
}

Rotativa.AspNetCore.RotativaConfiguration.Setup(builder.Environment.WebRootPath, "Rotativa");
app.UseStaticFiles();
app.UseRouting();
app.MapControllers();

app.Run();

```

2. 在单元测试中模拟仓储

```csharp
using Entities;
using ServiceContracts;
using ServiceContracts.DTO;
using ServiceContracts.Enums;
using Services;
using Xunit.Abstractions;
using AutoFixture;
using FluentAssertions;
using RepositoryContracts;
using Moq;
using System.Linq.Expressions;

namespace CRUDTest
{
    public class PersonsServiceTest
    {
        // private fields
        private readonly IPersonsService _personsService;
        private readonly Mock<IPersonsRepository> _personsRepositoryMock;
        private readonly IPersonsRepository _personsRepository;
        private readonly ITestOutputHelper _testOutputHelper;
        private readonly IFixture _fixture;

        // constructor
        public PersonsServiceTest(ITestOutputHelper testOutputHelper)
        {
            _fixture = new Fixture();
            _personsRepositoryMock = new Mock<IPersonsRepository>();
            _personsRepository = _personsRepositoryMock.Object;
            _personsService = new PersonsService(_personsRepository);
            _testOutputHelper = testOutputHelper;
        }

        #region AddPerson
        //when we supply null value for PersonAddRequest parameter, then it should throw ArgumentNullException
        [Fact]
        public async Task AddPerson_NullPersonAddRequest_ThrowsArgumentNullException()
        {
            //Arrange
            PersonAddRequest? personAddRequest = null;
            //Act

            Func<Task> action = async () => await _personsService.AddPerson(personAddRequest);
            await action.Should().ThrowAsync<ArgumentNullException>();
        }

        //when we supply null value for PersonName property of PersonAddRequest parameter, then it should throw ArgumentException
        [Fact]
        public async Task AddPerson_NullPersonName_ThrowsArgumentException()
        {
            //Arrange
            PersonAddRequest? personAddRequest = _fixture.Build<PersonAddRequest>()
                .With(temp => temp.PersonName, null as string)
                .Create();

            Person person = personAddRequest.ToPerson();

            // When PersonsRepository.AddPerson is called, it has to return the same "person" object
            _personsRepositoryMock.Setup(temp => temp.AddPerson(It.IsAny<Person>())).ReturnsAsync(person);

            //Act
            Func<Task> action = async () => await _personsService.AddPerson(personAddRequest);
            await action.Should().ThrowAsync<ArgumentException>();
        }
        // when we supply proper PersonAddRequest object, it should insert the person into persons list ，then it should return PersonResponse object with newly generated PersonID
        [Fact]
        public async Task AddPerson_ProperPersonAddRequest_ReturnsPersonResponseWithNewlyGeneratedPersonID()
        {
            // Arrange
            // If you want to set specific values for certain properties, you can use the With method to customize the generated object. For example, if you want to set the Email property to a specific value, you can do it like this:
            PersonAddRequest? personAddRequest = _fixture.Build<PersonAddRequest>()
                .With(temp => temp.Email, "someone@example.com")
                .Create();

            Person person = personAddRequest.ToPerson();
            PersonResponse person_response_expected = person.ToPersonResponse();

            // If we supply any argument value to the AddPerson method, it should return the same return value
            _personsRepositoryMock.Setup(temp=>temp.AddPerson(It.IsAny<Person>())).ReturnsAsync(person);

            // Act
            PersonResponse person_response_from_add = await _personsService.AddPerson(personAddRequest);

            // Set the expected PersonID to match the actual PersonID returned from the service
            person_response_expected.PersonID = person_response_from_add.PersonID; 

            // Assert
            person_response_from_add.PersonID.Should().NotBe(Guid.Empty);
            person_response_from_add.Should().Be(person_response_expected);

        }
        #endregion

        #region GetAllPersons

        // If there are no persons in the list, it should return an empty list
        [Fact]
        public async Task GetAllPersons_EmptyList_ReturnsEmptyList()
        {
            //Arrange
            List<Person> persons = new List<Person>();
            _personsRepositoryMock.Setup(temp => temp.GetAllPersons()).ReturnsAsync(persons);
            //Act
            List<PersonResponse> person_list = await _personsService.GetAllPersons();
            //Assert
            person_list.Should().BeEmpty();
        }

        // First,we will add few persons; and then when we call GetAllPersons method, it should return list of PersonResponse objects
        [Fact]
        public async Task GetAllPersons_AfterAddingFewPersons_ReturnsListOfPersonResponseObjects()
        {
            //Arrange
            List<Person> persons = new List<Person>()
            {
                _fixture.Build<Person>()
                .With(temp => temp.Email, "john@msn.cn")
                .With(temp=>temp.Country,null as Country)
                .Create(),

                _fixture.Build<Person>()
                .With(temp => temp.Email, "jane@msn.cn")
                .With(temp=>temp.Country,null as Country)
                .Create(),

                _fixture.Build<Person>()
                .With(temp => temp.Email, "alice@msn.cn")
                .With(temp=>temp.Country,null as Country)
                .Create()
            };

            List<PersonResponse> person_response_list_expected = persons.Select(temp => temp.ToPersonResponse()).ToList();


            // Print the list of PersonResponse objects added
            _testOutputHelper.WriteLine("Expected:");
            foreach (PersonResponse person_response in person_response_list_expected)
            {
                _testOutputHelper.WriteLine(person_response.ToString());
            }

            _personsRepositoryMock.Setup(temp => temp.GetAllPersons()).ReturnsAsync(persons);

            //Act
            List<PersonResponse> person_response_list_from_get = await _personsService.GetAllPersons();

            // Print the list of PersonResponse objects retrieved
            _testOutputHelper.WriteLine("Actual:");
            foreach (PersonResponse person_response in person_response_list_from_get)
            {
                _testOutputHelper.WriteLine(person_response.ToString());
            }

            //Assert
            person_response_list_from_get.Should().BeEquivalentTo(person_response_list_expected);
        }
        #endregion

        #region GetPersonByPersonID
        // If we supply null as PersonID,it should return null as PersonResponse
        [Fact]
        public async Task GetPersonByPersonID_NullPersonID_ReturnsNull()
        {
            //Arrange
            Guid? personID = null;

            //Act
            PersonResponse? person_response_from_get = await _personsService.GetPersonByPersonID(personID);

            //Assert
            person_response_from_get.Should().BeNull();
        }

        // If we supply a valid person id,it should return the valid person details as PersonResponse object
        [Fact]
        public async Task GetPersonByPersonID_ValidPersonID_ReturnsValidPersonResponse()
        {
            //Arrange
            Person person = _fixture.Build<Person>()
                .With(temp => temp.Email, "email@sample.com")
                .With(temp=>temp.Country,null as Country)
                .Create();

            PersonResponse person_response_expected = person.ToPersonResponse();

            _personsRepositoryMock.Setup(temp => temp.GetPersonByPersonId(It.IsAny<Guid>())).ReturnsAsync(person);

            // Act
            PersonResponse? person_response_from_get = await _personsService.GetPersonByPersonID(person.PersonID);

            //Assert
            person_response_from_get.Should().Be(person_response_expected);
        }
        #endregion

        #region GetFilteredPersons
        [Fact]
        public async Task GetFilteredPersons_EmptySearchString_ReturnsAllPersons()
        {
            //Arrange
            List<Person> persons = new List<Person>()
            {
                _fixture.Build<Person>()
                .With(temp => temp.Email, "john@msn.cn")
                .With(temp=>temp.Country,null as Country)
                .Create(),

                _fixture.Build<Person>()
                .With(temp => temp.Email, "jane@msn.cn")
                .With(temp=>temp.Country,null as Country)
                .Create(),

                _fixture.Build<Person>()
                .With(temp => temp.Email, "alice@msn.cn")
                .With(temp=>temp.Country,null as Country)
                .Create()
            };

            List<PersonResponse> person_response_list_expected = persons.Select(temp => temp.ToPersonResponse()).ToList();

            // Print the list of PersonResponse objects added
            _testOutputHelper.WriteLine("Expected:");
            foreach (PersonResponse person_response in person_response_list_expected)
            {
                _testOutputHelper.WriteLine(person_response.ToString());
            }

            _personsRepositoryMock.Setup(temp => temp.GetFilteredPersons(It.IsAny<Expression<Func<Person, bool>>>())).ReturnsAsync(persons);

            //Act
            List<PersonResponse> person_response_list_from_search = await _personsService.GetFilteredPersons(nameof(Person.PersonName), "");

            // Print the list of PersonResponse objects retrieved
            _testOutputHelper.WriteLine("Actual:");
            foreach (PersonResponse person_response in person_response_list_from_search)
            {
                _testOutputHelper.WriteLine(person_response.ToString());
            }

            //Assert
            person_response_list_from_search.Should().BeEquivalentTo(person_response_list_expected);
        }

        [Fact]
        public async Task GetFilteredPersons_SearchByPersonName_ReturnsMatchingPersons()
        {
            //Arrange
            List<Person> persons = new List<Person>()
            {
                _fixture.Build<Person>()
                .With(temp => temp.Email, "john@msn.cn")
                .With(temp=>temp.Country,null as Country)
                .Create(),

                _fixture.Build<Person>()
                .With(temp => temp.Email, "jane@msn.cn")
                .With(temp=>temp.Country,null as Country)
                .Create(),

                _fixture.Build<Person>()
                .With(temp => temp.Email, "alice@msn.cn")
                .With(temp=>temp.Country,null as Country)
                .Create()
            };

            List<PersonResponse> person_response_list_expected = persons.Select(temp => temp.ToPersonResponse()).ToList();

            // Print the list of PersonResponse objects added
            _testOutputHelper.WriteLine("Expected:");
            foreach (PersonResponse person_response in person_response_list_expected)
            {
                _testOutputHelper.WriteLine(person_response.ToString());
            }

            _personsRepositoryMock.Setup(temp => temp.GetFilteredPersons(It.IsAny<Expression<Func<Person, bool>>>())).ReturnsAsync(persons);

            //Act
            List<PersonResponse> person_response_list_from_search = await _personsService.GetFilteredPersons(nameof(Person.PersonName), "oh");

            // Print the list of PersonResponse objects retrieved
            _testOutputHelper.WriteLine("Actual:");
            foreach (PersonResponse person_response in person_response_list_from_search)
            {
                _testOutputHelper.WriteLine(person_response.ToString());
            }

            //Assert
            person_response_list_from_search.Should().BeEquivalentTo(person_response_list_expected);
        }

        #endregion

        #region GetSortedPersons
        [Fact]
        public async Task GetSortedPersons_WhenCalled_ReturnsSortedPersons()
        {
            //Arrange
            List<Person> persons = new List<Person>()
            {
                _fixture.Build<Person>()
                .With(temp => temp.Email, "john@msn.cn")
                .With(temp=>temp.Country,null as Country)
                .Create(),

                _fixture.Build<Person>()
                .With(temp => temp.Email, "jane@msn.cn")
                .With(temp=>temp.Country,null as Country)
                .Create(),

                _fixture.Build<Person>()
                .With(temp => temp.Email, "alice@msn.cn")
                .With(temp=>temp.Country,null as Country)
                .Create()
            };

            List<PersonResponse> person_response_list_expected = persons.Select(temp => temp.ToPersonResponse()).ToList();

            _personsRepositoryMock.Setup(temp => temp.GetAllPersons()).ReturnsAsync(persons);

            // Print the list of PersonResponse objects added
            _testOutputHelper.WriteLine("Expected:");
            foreach (PersonResponse person_response in person_response_list_expected)
            {
                _testOutputHelper.WriteLine(person_response.ToString());
            }

            //Act
            List<PersonResponse> person_response_list_from_sort =await _personsService.GetSortedPersons(await _personsService.GetAllPersons(), nameof(Person.PersonName), SortOrderOptions.DESC);

            // Print the list of PersonResponse objects retrieved
            _testOutputHelper.WriteLine("Actual:");
            foreach (PersonResponse person_response in person_response_list_from_sort)
            {
                _testOutputHelper.WriteLine(person_response.ToString());
            }
                        
            //Assert
            person_response_list_from_sort.Should().BeInDescendingOrder(temp => temp.PersonName);
        }
        #endregion

        #region UpdatePerson

        // When we supply null value for PersonUpdateRequest parameter, it should throw ArgumentNullException
        [Fact]
        public async Task UpdatePerson_WhenNullUpdateRequestProvided_ShouldThrowArgumentNullException()
        {
            // Arrange
            PersonUpdateRequest? person_update_request = null;

            // Act & Assert
            Func<Task> action = async () => await _personsService.UpdatePerson(person_update_request);
            await action.Should().ThrowAsync<ArgumentNullException>();
        }

        // When we supply invalid PersonID in PersonUpdateRequest parameter, it should throw ArgumentException
        [Fact]
        public async Task UpdatePerson_WhenInvalidPersonIDProvided_ShouldThrowArgumentException()
        {
            // Arrange
            PersonUpdateRequest? person_update_request = _fixture.Create<PersonUpdateRequest>();

            // Act & Assert
            Func<Task> action = async () => await _personsService.UpdatePerson(person_update_request);
            await action.Should().ThrowAsync<ArgumentException>();
        }

        // When PersonName is null in PersonUpdateRequest parameter, it should throw ArgumentException
        [Fact]
        public async Task UpdatePerson_WhenNullPersonNameProvided_ShouldThrowArgumentException()
        {
            // Arrange
            Person person = _fixture.Build<Person>()
                .With(temp => temp.PersonName, null as string)
                .With(temp => temp.Email, "john.doe@example.com")
                .With(temp => temp.Country, null as Country)
                .With(temp=>temp.Gender,"Male")
                .Create();

            PersonResponse person_response_from_add = person.ToPersonResponse();

            PersonUpdateRequest person_update_request = person_response_from_add.ToPersonUpdateRequest();

            // Act & Assert
            Func<Task> action = async () => await _personsService.UpdatePerson(person_update_request);
            await action.Should().ThrowAsync<ArgumentException>();

        }

        // When we supply valid PersonUpdateRequest parameter, it should update the person details and return updated PersonResponse object
        [Fact]
        public async Task UpdatePerson_WhenValidUpdateRequestProvided_ShouldUpdatePersonAndReturnUpdatedResponse()
        {
            // Arrange
            Person person = _fixture.Build<Person>()
                .With(temp => temp.PersonName, "John Doe")
                .With(temp => temp.Email, "john.doe@example.com")
                .With(temp => temp.Country, null as Country)
                .With(temp=>temp.Gender,"Male")
                .Create();
            PersonResponse person_response_expected = person.ToPersonResponse();

            PersonUpdateRequest person_update_request = person_response_expected.ToPersonUpdateRequest();

            _personsRepositoryMock.Setup(temp => temp.UpdatePerson(It.IsAny<Person>())).ReturnsAsync(person);
            _personsRepositoryMock.Setup(temp => temp.GetPersonByPersonId(It.IsAny<Guid>())).ReturnsAsync(person);

            // Act
            PersonResponse person_response_from_update = await _personsService.UpdatePerson(person_update_request);

            // Assert
            //Assert.Equal(person_response_from_get, person_response_from_update);
            person_response_from_update.Should().Be(person_response_expected);

        }

        #endregion

        #region DeletePerson
        // If you supply an valid person id, it should delete the person and return true
        [Fact]
        public async Task DeletePerson_ValidPersonID_ReturnsTrue()
        {
            // Arrange
            Person person = _fixture.Build<Person>()
                .With(temp => temp.PersonName, "John Doe")
                .With(temp => temp.Email, "john.doe@example.com")
                .With(temp => temp.Country, null as Country)
                .With(temp=>temp.Gender,"Female")
                .Create();

            // Act
            _personsRepositoryMock.Setup(temp => temp.DeletePersonByPersonId(It.IsAny<Guid>())).ReturnsAsync(true);
            _personsRepositoryMock.Setup(temp => temp.GetPersonByPersonId(It.IsAny<Guid>())).ReturnsAsync(person);

            bool delete_result = await _personsService.DeletePerson(person.PersonID);

            // Assert
            delete_result.Should().BeTrue();
        }


        // If you supply an invalid person id, it should return false
        [Fact]
        public async Task DeletePerson_InvalidPersonID_ReturnsFalse()
        {
            //Arrange
            Guid invalid_person_id = Guid.NewGuid();
            // Act
            bool delete_result = await _personsService.DeletePerson(invalid_person_id);
            // Assert
            //Assert.False(delete_result);
            delete_result.Should().BeFalse();
        }
        #endregion
    }
}

```

### 15.5.6 仓储模式的优势（在 ASP.NET Core 中）

![2026-11-20-14-41-30](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-20-14-41-30.png)

|  优势 |  说明 |
|--------|--------|
| **解耦** | 业务层不依赖数据库上下文或 ORM 实现，提高可维护性 |
| **可扩展性** | 可以在运行时动态切换仓储实现，例如在开发、测试、部署阶段使用不同的仓储 |
| **可测试性** | 便于在单元测试中使用 **Mock 仓储**，避免真实数据库调用 |
| **支持多数据库** | 可以实现多个仓储（如 SQL 仓储、Mongo 仓储、内存仓储等），实现灵活切换 |
| **提高代码可读性** | 每个仓储只做一件事，更清晰地划分职责 |

### 15.5.7 仓储模式适合的场景

|  适合的场景 |  不适合的场景 |
|---------------|-----------------|
| 需要对数据库进行统一的访问抽象 | 只需要简单的 CRUD 操作 |
| 需要大量复用数据访问逻辑 | 仅仅是为了测试而引入的多余层次 |
| 在单元测试中进行行为验证而不是真实数据库访问 | 业务逻辑需要复杂的数据库操作 |

### 15.5.8 仓储模式的局限性（需注意）

|  局限性 |  建议 |
|----------|--------|
| **可能增加复杂性** | 在简单应用中，可能不值得引入，可以使用简单的 `Context.Products.Find()` |
| **过早抽象造成维护困难** | 只在需要深入分层或复杂数据操作时使用 |
| **需要理解接口与实现分离的思想** | 不熟悉接口设计可能会让仓储变成“包装外壳” |

### 15.5.9 仓储模式的典型应用（在 ASP.NET Core 中）

![2026-11-20-14-41-18](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-20-14-41-18.png)

- 数据访问层抽象：将数据库操作封装为独立模块
- 业务逻辑与数据访问分离：使得业务逻辑更清晰、更专注于业务规则
- 单元测试优化：便于 mock 数据访问层，确保测试独立性
- 支持依赖注入：仓储接口可在 Startup 中注册，通过 DI 注入业务层

```csharp
// Startup.cs 或 Program.cs 中注册仓储
services.AddScoped<IProductRepository, ProductRepository>();
```

### 15.5.10 总结：仓储模式的作用与特点（一句话总结）

> 仓储模式用于封装数据访问逻辑，为业务类提供统一接口，在 ASP.NET Core 应用中，它能帮助提升代码质量、可测试性、可维护性与可扩展性。

### 15.5.11 进阶建议（可选）

- 泛型仓储（Generic Repository）：可以创建一个通用仓储基类，减少重复代码。
- 仓储工厂（Repository Factory）：支持运行时配置使用哪个仓储（如根据环境决定使用内存或SQL仓储）
- 结合 EF Core 时，仓储模式和 EF's DbContext 高度整合，非常适合 ORM 架构应用。

如果你在使用 ASP.NET Core 开发中尝试引入仓储模式，把握好“接口抽象”、“依赖注入”、“可测试性”这三个核心点，将大大提升代码质量。

## 15.6 控制器单元测试

![2026-11-24-20-37-15](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-24-20-37-15.png)

**控制器单元测试示例代码**

```csharp
using AutoFixture;
using CRUDExample.Controllers;
using FluentAssertions;
using Microsoft.AspNetCore.Mvc;
using Moq;
using ServiceContracts;
using ServiceContracts.DTO;
using ServiceContracts.Enums;
using System;
using System.Collections.Generic;
using System.Text;

namespace CRUDTest
{
    public class PersonsControllerTest
    {
        private readonly IPersonsService _personsService;
        private readonly ICountriesService _countriesService;
        private readonly Mock<IPersonsService> _personsServiceMock;
        private readonly Mock<ICountriesService> _countriesServiceMock;
        private readonly Fixture _fixture;
        public PersonsControllerTest()
        {
            _fixture = new Fixture();
            _personsServiceMock = new Mock<IPersonsService>();
            _countriesServiceMock = new Mock<ICountriesService>();
            _personsService = _personsServiceMock.Object;
            _countriesService = _countriesServiceMock.Object;
        }

        #region Index
        [Fact]
        public async Task Index_ShouldReturnIndexViewWithPersonList()
        {
            // Arrange
            List<PersonResponse> persons_response_list = _fixture.Create<List<PersonResponse>>();
            PersonsController personsController = new PersonsController(_personsService, _countriesService);

            _personsServiceMock.Setup(temp=>temp.GetFilteredPersons(It.IsAny<string>(),It.IsAny<string>())).ReturnsAsync(persons_response_list);
            _personsServiceMock.Setup(temp=>temp.GetSortedPersons(It.IsAny<List<PersonResponse>>(), It.IsAny<string>(), It.IsAny<SortOrderOptions>())).ReturnsAsync(persons_response_list);

            // Act
            IActionResult result = await personsController.Index(_fixture.Create<string>(),_fixture.Create<string>(),_fixture.Create<string>(),_fixture.Create<SortOrderOptions>());

            // Assert
            ViewResult viewResult = Assert.IsType<ViewResult>(result);
            viewResult.ViewData.Model.Should().BeAssignableTo<IEnumerable<PersonResponse>>();
            viewResult.ViewData.Model.Should().BeEquivalentTo(persons_response_list);
        }
        #endregion

        #region Create
        [Fact]
        public async Task Create_IfModelHasErrors_ToReturnCreateView()
        {
            // Arrange
            PersonAddRequest person_add_request = _fixture.Create<PersonAddRequest>();
            PersonResponse person_response = _fixture.Create<PersonResponse>();
            List<CountryResponse> countries_response_list = _fixture.Create<List<CountryResponse>>();

            _countriesServiceMock.Setup(temp => temp.GetAllCountries()).ReturnsAsync(countries_response_list);
            _personsServiceMock.Setup(temp=>temp.AddPerson(It.IsAny<PersonAddRequest>())).ReturnsAsync(person_response);

            PersonsController personsController = new PersonsController(_personsService, _countriesService);

            // Act
            personsController.ModelState.AddModelError("PersonName", "Person Name is required");
            IActionResult result = await personsController.Create(person_add_request);

            // Assert
            ViewResult viewResult = Assert.IsType<ViewResult>(result);
            viewResult.ViewData.Model.Should().BeAssignableTo<PersonAddRequest>();
            viewResult.ViewData.Model.Should().Be(person_add_request);
        }

        [Fact]
        public async Task Create_IfModelIsValid_ToReturnRedirectToActionResult()
        {
            // Arrange
            PersonAddRequest person_add_request = _fixture.Create<PersonAddRequest>();
            PersonResponse person_response = _fixture.Create<PersonResponse>();
            List<CountryResponse> countries_response_list = _fixture.Create<List<CountryResponse>>();

            _countriesServiceMock.Setup(temp => temp.GetAllCountries()).ReturnsAsync(countries_response_list);
            _personsServiceMock.Setup(temp => temp.AddPerson(It.IsAny<PersonAddRequest>())).ReturnsAsync(person_response);

            PersonsController personsController = new PersonsController(_personsService, _countriesService);

            // Act
            IActionResult result = await personsController.Create(person_add_request);

            // Assert
            RedirectToActionResult redirectToActionResult = Assert.IsType<RedirectToActionResult>(result);
            redirectToActionResult.ActionName.Should().Be("Index");
        }

        #endregion
    }
}

```

## 15.7 集成测试

单元测试和集成测试在应用程序测试中同等重要。他们的区别在于，单元测试聚焦于单个组件（如测试单个控制器或仅测试服务），而不必担心其底层或高层组件；但在集成测试中，你将关注应用程序的整体功能（如你不是通过浏览器发出请求，而是通过HTTP客户端对象发送请求，并使该请求贯穿所有组件，即你的应用程序各层的完整堆栈）。

![2026-11-24-21-39-27](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-24-21-39-27.png)

通常，请求将由控制器接收，它调用服务（业务逻辑），该服务调用仓储，然后调用数据库上下文。在集成测试中执行相同的组件，但唯一的区别是此处不涉及浏览器，而是通过HTTP客户端以编程方式发出HTTP请求，你将观察从控制器获得的实际最终结果（例如，控制器操作方法返回视图结果，它将接收该实际HTTP响应，并检查其是否有效），这就是集成测试的核心。

通常，我们必须为应用程序中可用的每个路由创建一个集成测试（如Url:persons/index，我们必须确保它成功返回有效响应）。

### 15.7.1 改造源项目

在使用顶级语句的项目中，在Program.cs中编写的所有语句最终将被编译为一个Program类，所有这些语句都将保存在自动生成的Program类中的public static void Main()方法中。为了使编译器生成的Program类在同一解决方案中的其他项目中（尤其是接下来我们自定义的CustomWebApplicationFactory类）可访问，我们需要将应用程序中的Program类改编为分部类，以便在代码中可用。

1. 改造Program类为分部类

```csharp
using ServiceContracts;
using Services;
using Microsoft.EntityFrameworkCore;
using Entities;
using RepositoryContracts;
using Repositories;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();

// Use dependency injection to register services and repositories
builder.Services.AddScoped<ICountriesService, CountriesService>();
builder.Services.AddScoped<IPersonsService, PersonsService>();
builder.Services.AddScoped<ICountriesRepository, CountriesRepository>();
builder.Services.AddScoped<IPersonsRepository, PersonsRepository>();

// Add DbContext with SQL Server provider
builder.Services.AddDbContext<ApplicationDbContext>(options =>
{
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection"));
});

//Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=PersonsDatabase;Integrated Security=True;Connect Timeout=30;Encrypt=True;Trust Server Certificate=False;Application Intent=ReadWrite;Multi Subnet Failover=False;Command Timeout=30
var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}

if (builder.Environment.IsEnvironment("Test") == false)
{
    Rotativa.AspNetCore.RotativaConfiguration.Setup(builder.Environment.WebRootPath, "Rotativa");
}

app.UseStaticFiles();
app.UseRouting();
app.MapControllers();

app.Run();

// Make the auto-generated Program accessible programmatically
public partial class Program { }

```

2. 改造项目文件

不幸的是，自动生成的Program类在当前运行的应用程序之外不可用，为使其对同一解决方案中的其他项目（如测试项目）可用，我们必须在当前项目（源项目）的.csproj项目文件中进行一些更改。其中InternalsVisibleTo标签的确切作用是：它向测试项目（目标项目）授予权限，以访问ASP.NET Core项目中的自动生成类。

```XML
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="10.0.14">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.0.14" />
    <PackageReference Include="Rotativa.AspNetCore" Version="1.5.0" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\Entities\Entities.csproj" />
    <ProjectReference Include="..\RepositoryContracts\RepositoryContracts.csproj" />
    <ProjectReference Include="..\Repository\Repositories.csproj" />
    <ProjectReference Include="..\ServiceContracts\ServiceContracts.csproj" />
    <ProjectReference Include="..\Services\Services.csproj" />
  </ItemGroup>
  
  <ItemGroup>
    <InternalsVisibleTo Include="../CRUDTest/CRUDTest.csproj" />
  </ItemGroup>

</Project>

```

### 15.7.2 自定义CustomWebApplicationFactory

为应用程序创建HTTP客户端，我们需要创建一个自定义CustomWebApplicationFactory，它是一个用户定义的类，负责启动应用程序并使其可用于集成测试（以不同常规的方式启动应用程序：即应用程序端点对集成测试可用，而不是对浏览器等客户端可用）。

> 注意：使用常规Program.cs执行应用程序，它会使应用程序对客户端（浏览器）可用。

自定义CustomWebApplicationFactory类需要继承自WebApplicationFactory<Program>，它基于上述改造后的Program类。在测试项目中使用WebApplicationFactory<Program>类需要安装NuGet包Microsoft.AspNetCore.Mvc.Testing;

```bash
cd 测试项目路径
dotnet package add Microsoft.AspNetCore.Mvc.Testing --version 10.0.14
```

```csharp
using Entities;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.EntityFrameworkCore.InMemory;
using Microsoft.Extensions.Options;
using Microsoft.Extensions.DependencyInjection.Extensions;
using Microsoft.EntityFrameworkCore.Infrastructure;

namespace CRUDTest;

public class CustomWebApplicationFactory : WebApplicationFactory<Program> //原来存在于ASP.NET Core项目中的Program类，现在在测试项目中可被访问。
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        base.ConfigureWebHost(builder);
        builder.UseEnvironment("Test");
        builder.ConfigureServices(services =>
        {
            // 移除原有的数据库上下文及其配置，避免生产数据库配置影响测试。
            services.RemoveAll<ApplicationDbContext>();
            services.RemoveAll<DbContextOptions<ApplicationDbContext>>();
            services.RemoveAll<IDbContextOptionsConfiguration<ApplicationDbContext>>();
        });
    }
}

```

### 15.7.3 使用内存数据库 EFCore In-Memory

![2026-11-25-23-10-53](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-25-23-10-53.png)

内存中的EFCore是实际EFCore与SQL Server的替代实现，区别在于真实的SQL Server数据库服务器（无论是Local数据库还是SQL Server），它依赖于连接字符串；但内存中的EFCore不会访问SQL Server数据库，且提供相同的dbcontext功能，即尝试在现有内存集合上执行所有CRUD操作（包括所有LINQ查询），此外，每次运行应用程序时都会在内存中创建一个新数据库而不保留上一个会话的所有数据（这正是测试所需）。 为启动EFCore In-Memory需要安装NuGet包Microsoft.EntityFrameworkCore.InMemory

```bash
cd 测试项目路径
dotnet package add Microsoft.EntityFrameworkCore.InMemory --version 10.0.14
```

```csharp
using Entities;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.EntityFrameworkCore.InMemory;
using Microsoft.Extensions.Options;
using Microsoft.Extensions.DependencyInjection.Extensions;
using Microsoft.EntityFrameworkCore.Infrastructure;

namespace CRUDTest;

public class CustomWebApplicationFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        base.ConfigureWebHost(builder);
        builder.UseEnvironment("Test");
        builder.ConfigureServices(services =>
        {
            // 移除原有的数据库上下文及其配置，避免生产数据库配置影响测试。
            services.RemoveAll<ApplicationDbContext>();
            services.RemoveAll<DbContextOptions<ApplicationDbContext>>();
            services.RemoveAll<IDbContextOptionsConfiguration<ApplicationDbContext>>();

            // 为测试改用 EF Core 内存数据库，无需连接外部数据库。
            services.AddDbContext<ApplicationDbContext>(options => options.UseInMemoryDatabase("DatabaseForTesting"));
        });
    }
}

```

### 15.7.4 创建HTTP客户端

使用XUnit中的IClassFixture基于CustomWebApplicationFactory创建CustomWebApplicationFactory对象。总体而言，一旦集成测试开始，它会自动创建CustomWebApplicationFactory的新对象，我们在集成测试的构造函数中接收并使用其CreateClient方法创建HTTP客户端对象。当调用CreateClient方法时，作为ASP.NET Core内置功能的一部分，它会调用CustomWebApplicationFactory中编写的ConfigureWebHost()方法，因此它执行完整program.cs文件中的代码（连接CustomWebApplicationFactory和Program的方法就在创建CustomWebApplicationFactory类时将Program作为泛型参数传递给其基类WebApplicationFactory），如此一来，在Program类中创建的所有服务和请求管道都完全可用。

```csharp
using System.Net.Http;
using FluentAssertions;
using Microsoft.IdentityModel.Tokens;

namespace CRUDTest;

public class PersonsControllerIntegrationTest : IClassFixture<CustomWebApplicationFactory>
{
    private readonly HttpClient _client;
    public PersonsControllerIntegrationTest(CustomWebApplicationFactory factory)
    {
        _client = factory.CreateClient();
    }
}

```

### 15.7.5 带响应体的集成测试

在测试项目中安装两个NuGet包Fizzler和Fizzler.Systems.HtmlAgilityPack

```bash
cd 你的测试项目路径
dotnet package add Fizzler --version 1.3.0
dotnet package add Fizzler.Systems.HtmlAgilityPack --version 1.2.1
```

```csharp
using System.Net;
using System.Net.Http;
using FluentAssertions;
using Microsoft.IdentityModel.Tokens;
using Fizzler.Systems.HtmlAgilityPack;
using HtmlAgilityPack;
using Fizzler;

namespace CRUDTest;

public class PersonsControllerIntegrationTest : IClassFixture<CustomWebApplicationFactory>
{
    private readonly HttpClient _client;
    public PersonsControllerIntegrationTest(CustomWebApplicationFactory factory)
    {
        _client = factory.CreateClient();
    }
    #region
    [Fact]
    public async Task Index_ToReturnView()
    {
        // Arrange

        // Act
        HttpResponseMessage response = await _client.GetAsync("/Persons/Index");

        // Assert
        // 确认请求成功，HTTP 状态码为 2xx。
        response.IsSuccessStatusCode.Should().BeTrue(); 

        // 读取并解析响应中的 HTML，以便检查页面结构。
        string responseContent = await response.Content.ReadAsStringAsync();
        HtmlDocument htmlDocument = new HtmlDocument();
        htmlDocument.LoadHtml(responseContent);
        var document = htmlDocument.DocumentNode;

        // 查询 class 为 persons 的 table 元素集合，并确认查询结果不为 null。
        document.QuerySelectorAll("table.persons").Should().NotBeNull();

    }
    #endregion
}

```

# 第16章 日志记录 Logging and Serilog

日志记录是实时记录运行时操作的过程，帮助我们理解应用程序的故障和性能瓶颈。


![2026-11-28-17-38-09](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-17-38-09.png)

![2026-11-28-19-30-53](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-19-30-53.png)

## 16.1 日志记录基础

在 ASP.NET Core 中，日志记录（Logging） 是一个非常重要的机制，用于跟踪应用运行时发生的各种事件、错误、警告、信息等，以便于调试、监控和维护应用程序。ASP.NET Core 提供了一个统一的、可扩展的日志框架，支持多种日志提供者（如控制台、文件、Serilog、Application Insights 等），可以灵活地配置日志的层级、格式、输出位置等信息。

### 16.1.1 日志记录的作用

| 作用 | 说明 |
|--------|--------|
| **调试和排错** | 记录应用程序运行时的关键信息，方便分析问题 |
| **监控系统状态** | 记录系统运行情况，如请求处理时间、资源使用等 |
| **审计追踪** | 记录用户操作、数据变更，用于安全审计 |
| **性能分析** | 通过日志查看一些耗时操作，优化系统性能 |
| **分级别日志** | 支持 `Debug`、`Information`、`Warning`、`Error`、`Critical` 等多个日志级别，便于过滤和处理不同重要程度的信息 |

### 16.1.2 ASP.NET Core 日志记录的特点

1. **支持多种日志提供者（ILoggerProvider）**

日志提供程序指定将日志存储或显示的位置。比如：ConsoleLoggerProvider（控制台），DebugLoggerProvider（调试输出），SeqLoggerProvider（日志聚合），ApplicationInsights 等

![2026-11-28-19-32-39](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-19-32-39.png)

> 注意：ASP.NETCore内置的日志提供程序不支持文件/数据库日志提供程序。

*在Program主程序中配置日志提供者*

```csharp
// Logging
builder.Logging.ClearProviders();
builder.Logging.AddConsole();
builder.Logging.AddDebug();
```

2. **支持日志级别（LogLevel）**

Trace, Debug, Information, Warning, Error, Critical

3. **支持日志分类（Category）**

默认分类为 Microsoft.AspNetCore、YourNamespace.Controllers、YourNamespace.Services 等

4. **支持日志记录的动态配置（Logging.Configure）**

可在 appsettings.json 中配置，也可通过代码进行配置

5. **性能良好**

采用 Caching，减少了底层提供者调用的开销

6. **可扩展性强**

可集成不同的日志记录系统（如 Serilog、NLog、Log4Net 等）

### 16.1.3 日志记录的基本原理

1. **日志系统架构**

```Text
ILoggerFactory
    ├── ILoggerProviders（如 Console, Debug, EventSource, etc.）
    ├── ILogger（用于记录日志）
        └── 通过 ILogger 面向接口编程，调用日志方法
```

2. **日志记录的生命周期**

- 在应用程序启动时，通过 ILoggerFactory 创建日志记录系统
- 在运行过程中，使用 ILogger 完成日志记录
- 应用程序关闭时，可以清理日志

### 16.1.4 如何使用日志记录

1. **在控制器中使用 ILogger**

![2026-11-28-20-35-31](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-20-35-31.png)

```csharp
public class HomeController : Controller
{
    private readonly ILogger<HomeController> _logger;
    public HomeController(ILogger<HomeController> logger) => _logger = logger;

    [HttpGet]
    public IActionResult Index()
    {
        _logger.LogInformation("Home controller accessed.");
        return Ok("Welcome to the home page.");
    }

    [HttpPost]
    public IActionResult Create(Product product)
    {
        _logger.LogWarning("Creating product: {Name} with ID {Id}", product.Name, product.Id);
        return Ok(product);
    }

    [HttpGet("{id}")]
    public IActionResult Get(int id)
    {
        _logger.LogDebug("Fetching product with ID {Id}", id);
        return Ok("Product retrieved.");
    }
}
```

2. **日志层级设置示例**

![2026-11-28-18-51-48](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-18-51-48.png)

```csharp
_logger.LogTrace("This is a trace message");
_logger.LogDebug("This is a debug message");
_logger.LogInformation("This is an information message");
_logger.LogWarning("This is a warning message");
_logger.LogError("This is an error message");
_logger.LogCritical("This is a critical message");
```

### 16.1.5 日志记录的配置（通过 appsettings.json）

![2026-11-28-19-05-33](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-19-05-33.png)

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore.Mvc.Internal": "Warning",
      "YourNamespace.Controllers": "Debug"
    },
    "IncludeScopes": false,
    "Debug": {
      "LogLevel": {
        "Default": "Debug"
      }
    }
  }
}
```

**配置说明**

| 选项 | 说明 |
|------|------|
| `Default` | 默认日志级别 |
| `Microsoft.AspNetCore.Mvc.Internal` | 指定 MVC 内部消息的日志级别 |
| `YourNamespace.Controllers` | 指定 Controllers 的日志级别 |
| `IncludeScopes` | 是否记录 `ILoggerScope`，即通过 `ILoggerFactory.CreateLogger()` 创建的日志上下文 |
| `Debug` | 指定调试级别的日志处理方式 |

![2026-11-28-20-07-13](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-20-07-13.png)

![2026-11-28-20-07-22](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-20-07-22.png)

![2026-11-28-20-07-30](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-20-07-30.png)

**针对特定环境（比如开发环境，通过 appsettings.Development.json）的特定日志提供程序（如EventLog）设置日志级别：**

```csharp
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft.AspNetCore": "Warning"
    },
    "EventLog": {
      "LogLevel": {
        "Default": "Debug"
      }
    }
  }
}
```

![2026-11-28-20-07-42](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-20-07-42.png)

> 注意：在Windows系统的事件日志（EventLog）中，没有单独的Critical日志类别，Error日志和Critical日志都显示为Error日志。

### 16.1.6 日志记录在 ASP.NET Core 中的默认行为

1. **会记录 MVC 的生命周期事件**

比如：请求开始、请求处理、异常、响应发送等

2. **默认输出**

默认将日志记录到 ILogger 接口，并通过默认的提供者写入控制台

3. **日志的结构化输出（Structured Logging）**

```csharp
_logger.LogInformation("User {User} accessed {Controller} action.", "John", "Home");
```

**输出格式类似于：**

```Text
[2025-04-25 15:00:00.000] Information: User John accessed Home controller action.
```

## 16.2 日志记录扩展

### 16.2.1 日志记录的进阶用法

1. **自定义日志提供者（ILoggerProvider）**

- 实现 ILoggerProvider 接口

- 可用于将日志写入到 文件、数据库、消息队列、第三方服务 等

2. **使用中间件记录日志**

```csharp
app.Use(async (context, next) =>
{
    _logger.LogInformation("Request received: {Method} {Path}", context.Request.Method, context.Request.Path);
    await next();
});
```

3. **使用依赖注入进行注册**

```csharp
// Startup.cs
services.AddControllers();
services.AddLogging(config => {
    config.SetMinimumLevel(LogLevel.Debug);
});
```

### 16.2.2 日志记录的性能优化

| 方法 | 说明 |
|--------|--------|
| **过滤日志级别** | 通过 `SetMinimumLevel` 设置日志级别，避免记录低优先级日志 |
| **避免滥用日志** | 尤其是在关键业务逻辑中频繁记录日志，会影响性能 |
| **结合性能分析工具** | 时间戳和请求信息可以用于分析性能瓶颈 |
| **使用日志上下文（Scope）** | 通过 `LoggerFactory.CreateScope()` 记录请求上下文 |

### 16.2.3 日志记录与调试工具结合使用

**哪些调试工具与日志强关联？**

- Application Insights：用于 Azure 上的性能、错误和日志监控

- Serilog：支持结构化日志和更复杂的输出格式

- Seq：用于日志聚合和可视化分析

- Visual Studio 的 Debug 日志窗口：显示从 Debug 提供者写入的日志

### 16.2.4 日志记录的最佳实践

1. **在关键路径上记录信息**
例如：API 请求开始、数据访问方法调用、核心业务逻辑处理、异常捕获位置、服务调用前后等

2. **避免记录敏感信息（如密码、Token、用户隐私等）**
使用 LogFilter 或自定义提供者做过滤，避免日志泄露

3. **使用结构化日志（Structural Logging）**
用对象/参数记录日志，便于后续分析

4. **在测试环境中开启最低日志级别**
避免日志过载，便于调试和维护

### 16.2.5 日志记录与异常处理结合

 **在异常处理中间件中记录日志**

 ```csharp
 app.Use(async (context, next) =>
{
    try
    {
        await next();
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "An error occurred: {Exception}", ex.Message);
    }
});
```

### 16.2.6 日志记录的封装建议（常见做法）

**封装日志在服务中**

```csharp
public class ProductService
{
    private readonly ILogger<ProductService> _logger;

    public ProductService(ILogger<ProductService> logger)
    {
        _logger = logger;
    }

    public async Task AddProductAsync(Product product)
    {
        _logger.LogInformation("Adding product: {Name}", product.Name);
        // 实际添加逻辑
    }
}
```

## 16.3 HTTP日志记录 HTTP Logging

HTTP Logging 是在HTTP请求和响应实时发生时立即记录其详细信息的过程。HTTP日志记录是ASP.NET Core的内置功能。

![2026-11-28-22-01-29](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-22-01-29.png)

### 16.3.1 启用HTTP日志记录

1. **添加HttpLogging中间件**

```csharp
builder.Services.AddHttpLogging();
var app = builder.Build();
app.UseHttpLogging();
```

2. **在开发环境中配置最小日志级别**

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft.AspNetCore": "Information"
    },
    "EventLog": {
      "LogLevel": {
        "Default": "Debug"
      }
    }
  }
}
```

### 16.3.2 HTTP日志选项

默认情况下，HTTP Logging会记录请求和响应的所有详细信息（包括请求属性、响应属性、请求头和响应头），除请求休和响应体之外（尝试在日志中记录请求体和响应体，会对服务器性能产生负面影响，因此不建议记录）。

**常见HTTP日志记录字段**

![2026-11-28-22-23-43](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-22-23-43.png)

![2026-11-28-22-27-53](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-22-27-53.png)

**配置HTTP日志记录字段**

```csharp
builder.Services.AddHttpLogging(options =>
{
    options.LoggingFields = Microsoft.AspNetCore.HttpLogging.HttpLoggingFields.RequestProperties | Microsoft.AspNetCore.HttpLogging.HttpLoggingFields.ResponsePropertiesAndHeaders;
});
```

## 16.4 Serilog 

![2026-11-28-22-57-28](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-28-22-57-28.png)

Serilog是一个用于ASP.NET Core的结构化日志记录库。支持多种日志目标，称为“接收器”--包括Console、Azure、DataDog、ElasticSearch、 Amazon CloudWatch、 Email和Seq。

### 16.4.1 Serilog Configuration

在 ASP.NET Core 项目中集成 Serilog，核心是采用**两阶段初始化**模式，并结合 `appsettings.json` 进行配置。这样做既能捕获应用启动时的早期异常，又能实现生产环境所需的灵活、结构化日志记录。

#### 📦 第1步：安装必要的 NuGet 包

根据输出需求，安装以下核心包：`Serilog.AspNetCore` 是集成关键；`Serilog.Settings.Configuration` 用于从配置文件读取设置；`Serilog.Sinks.Console`和`Serilog.Sinks.File`是两种输入方案。

```bash
dotnet package add Serilog.AspNetCore
dotnet package add Serilog.Settings.Configuration
dotnet package add Serilog.Sinks.Console
dotnet package add Serilog.Sinks.File
```

#### ⚙️ 第2步：在 `Program.cs` 中实现两阶段初始化

这种模式能确保即使在 `builder.Build()` 之前发生错误（如配置错误），也有日志记录器可以捕获并记录。

```csharp
using Serilog;

// 阶段 1：引导 Logger，用于捕获 Host 构建前的启动异常
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Override("Microsoft", Serilog.Events.LogEventLevel.Warning) // 减少框架噪音
    .Enrich.FromLogContext()
    .WriteTo.Console()
    .CreateBootstrapLogger(); 

try
{
    Log.Information("Starting web application");

    var builder = WebApplication.CreateBuilder(args);

    // 阶段 2：接入完整 Logger，从 appsettings.json 和 DI 读取配置
    builder.Host.UseSerilog((context, services, configuration) => configuration
        .ReadFrom.Configuration(context.Configuration)
        .ReadFrom.Services(services)
        .Enrich.FromLogContext());

    builder.Services.AddControllers();

    var app = builder.Build();

    // 启用结构化 HTTP 请求日志中间件（建议放在 UseRouting 之前）
    app.UseSerilogRequestLogging(); 
    
    app.UseRouting();
    app.UseAuthorization();
    app.MapControllers();
    app.Run();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Application terminated unexpectedly");
    return 1; // 返回非零退出码表示异常终止
}
finally
{
    // 确保所有缓冲的日志在进程退出前被写入 Sink
    await Log.CloseAndFlushAsync(); 
}
return 0;
```

#### 📄 第3步：在 `appsettings.json` 中配置 Serilog

将具体的日志级别、输出目标和格式等细节移到配置文件中，便于在不同环境（开发、生产）下调整。

![2026-11-29-19-08-59](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-19-08-59.png)

```json
{
  "Serilog": {
    "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.File" ],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.AspNetCore": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/app-.log",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 7,
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      }
    ],
    "Enrich": [ "FromLogContext", "WithMachineName", "WithThreadId" ]
  }
}
```

#### 💡 关键要点与最佳实践

*   **过滤框架噪音**：通过 `MinimumLevel.Override` 将 `Microsoft` 和 `System` 等命名空间的日志级别设为 `Warning`，可以避免大量 Info 级别的框架日志淹没你自己的业务日志。
*   **务必刷新日志**：在 `finally` 块中调用 `Log.CloseAndFlushAsync()`（或同步的 `CloseAndFlush()`）至关重要，否则程序退出时缓冲区中的日志可能丢失。
*   **中间件位置**：`app.UseSerilogRequestLogging()` 应放置在 `UseRouting()` 之前，以确保它能捕获所有请求的完整生命周期信息。
*   **在生产环境考虑使用 Seq**：如果后续需要强大的日志搜索和仪表板功能，可以额外安装 `Serilog.Sinks.Seq`，并在 `appsettings.json` 的 `WriteTo` 数组中添加对 Seq 的配置。

### 16.4.2 Serilog File Sink

Serilog File Sink 指定日志必须存储在文件中。

![2026-11-29-19-39-50](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-19-39-50.png)

![2026-11-29-20-12-00](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-20-12-00.png)

#### 16.4.2.1 Serilog File Sink 配置选项

Serilog File Sink 的核心配置围绕**文件滚动**、**保留清理**和**写入控制**展开。默认情况下，单文件上限为 1GB，最多保留 31 个文件。以下按类别说明主要参数。

1. 滚动与文件生成

- **`path`**：日志文件路径。若设置了 `rollingInterval`，日期后缀会自动插入文件名与扩展名之间，无需手动在路径中写 `{Date}`。
- **`rollingInterval`**：按时间滚动，取值包括 `Infinite`（不滚动）、`Day`、`Hour`、`Month` 等。例如设为 `Day`，会生成 `log20250101.txt` 形式的文件。
- **`rollOnFileSizeLimit`**：布尔值，默认 `false`。设为 `true` 后，文件达到 `fileSizeLimitBytes` 时自动创建新文件，命名如 `log_001.txt`。若同时设置时间滚动，两种策略会共同生效。
- **`fileSizeLimitBytes`**：单文件大小上限，默认 **1GB**。达到上限后，若未开启 `rollOnFileSizeLimit`，后续事件将被丢弃。设为 `null` 可取消限制。

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `path` | string | — | 日志文件路径。设置 `rollingInterval` 后日期后缀自动插入文件名与扩展名之间，无需手动写 `{Date}` |
| `rollingInterval` | enum | `Infinite` | 按时间滚动，取值含 `Infinite`、`Day`、`Hour`、`Month` 等 |
| `rollOnFileSizeLimit` | bool | `false` | 设为 `true` 时，文件达到 `fileSizeLimitBytes` 自动创建新文件（如 `log_001.txt`）；与时间滚动可共同生效 |
| `fileSizeLimitBytes` | long? | `1GB` | 单文件大小上限。达到上限且未开启 `rollOnFileSizeLimit` 时后续事件被丢弃；设为 `null` 取消限制 |

2. 保留与清理

- **`retainedFileCountLimit`**：保留的滚动文件数量上限，默认 **31**。超出后自动删除最旧的文件。设为 `null` 可取消数量限制。
- **`retainedFileTimeLimit`**：按时间保留文件，需要 Serilog.Sinks.File **v5.1.0** 及以上版本。仅对已滚动的文件生效。当与 `retainedFileCountLimit` 同时设置时，文件必须**同时满足**两个条件才会被保留。


| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `retainedFileCountLimit` | int? | `31` | 保留的滚动文件数量上限，超出后删除最旧文件；设为 `null` 取消数量限制 |
| `retainedFileTimeLimit` | TimeSpan? | — | 按时间保留文件，需 Serilog.Sinks.File v5.1.0+；仅对已滚动文件生效；与数量限制同时设置时须**同时满足**才保留 |

3. 写入行为与格式

- **`shared`**：布尔值，默认 `false`。设为 `true` 允许多个进程同时写入同一日志文件。
- **`buffered`**：布尔值，默认 `false`。设为 `true` 可启用缓冲写入以提升性能，但崩溃时可能丢失缓冲区数据。
- **`outputTemplate`**：控制文本输出格式。默认模板为 `{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}`。
- **JSON 格式化**：可通过传入 `ITextFormatter`（如 `CompactJsonFormatter`）将事件以 JSON 格式写入。

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `shared` | bool | `false` | 设为 `true` 允许多进程同时写入同一日志文件 |
| `buffered` | bool | `false` | 设为 `true` 启用缓冲写入以提升性能，但崩溃时可能丢失缓冲区数据 |
| `outputTemplate` | string | `{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}` | 控制文本输出格式 |
| JSON 格式化 | `ITextFormatter` | — | 传入 `CompactJsonFormatter` 等将事件以 JSON 格式写入 |

4. 配置方式

支持代码配置（`WriteTo.File(...)`）、`appsettings.json` 的 `Serilog.WriteTo` 节点，以及 XML `<appSettings>`（需配合 Serilog.Settings.AppSettings 包）。

| 方式 | 说明 |
|---|---|
| 代码配置 | `WriteTo.File(...)` |
| `appsettings.json` | 通过 `Serilog.WriteTo` 节点配置 |
| XML `<appSettings>` | 需配合 Serilog.Settings.AppSettings 包 |

> **补充**：若需按审计场景使用，可通过 `AuditTo.File()` 写入，但审计模式支持的配置子集有限。

#### 16.4.2.2 Serilog File Sink 配置示例

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=PersonsDatabase;Integrated Security=True;Connect Timeout=30;Encrypt=True;Trust Server Certificate=False;Application Intent=ReadWrite;Multi Subnet Failover=False;Command Timeout=30"
  },
  "EPPlus": {
    "ExcelPackage": {
      "LicenseContext": "NonCommercial"
    }
  },
    "Serilog": {
    "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.File" ],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.AspNetCore": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/app-.log",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 7,
          "fileSizeLimitBytes": 10485760,
          "rollOnFileSizeLimit": true,
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      }
    ],
    "Enrich": [ "FromLogContext", "WithMachineName", "WithThreadId" ]
  }
}

```

### 16.4.3 Serilog MSSqlServer Sink

Serilog不仅支持文件作为Sinks，还支持多种数据库。

![2026-11-29-20-21-11](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-20-21-11.png)

#### 16.4.3.1 安装NuGet包

```bash
dotnet package add Serilog.Sinks.MSSqlServer
```

#### 16.4.3.2 Serilog MSSqlServer Sink 配置选项

Serilog MSSqlServer Sink 的配置主要分为**连接与表结构**、**批量写入行为**、**标准列定制**以及**自定义列**几个方面。以下是按类别整理的核心配置选项。

1. 连接与表结构

| 参数 | 类型 | 说明 |
|---|---|---|
| `connectionString` | string | SQL Server 连接字符串。注意：从 v6.0.0 起，若数据库未启用加密，需显式添加 `Encrypt=False`，否则连接会失败。 |
| `TableName` | string | 日志表名称，定义在 `MSSqlServerSinkOptions` 中。 |
| `SchemaName` | string | 表所属的架构名（如 `dbo`）。 |
| `AutoCreateSqlTable` | bool | 设为 `true` 时，若目标表不存在则自动创建。 |

2. 批量写入行为（`MSSqlServerSinkOptions`）

MSSqlServer Sink 默认采用异步批量提交，而非逐条写入。这对于高吞吐场景很重要，但也意味着日志不会立即出现在数据库中。

| 参数 | 说明 |
|---|---|
| `BatchPostingLimit` | 一个批次中最多包含的日志事件数。默认值较大（如 1000），测试或低流量场景可调小以降低延迟。 |
| `BatchPeriod` | 批量提交的时间间隔上限。即使未达到 `BatchPostingLimit`，超过该时间也会触发写入。 |
| `EagerlyEmitFirstEvent` | 控制是否尽早发出第一个事件，有助于在启动阶段快速看到日志。 |

> **注意**：审计模式（`AuditTo.MSSqlServer`）会忽略 `BatchPostingLimit` 和 `BatchPeriod`，因为审计日志要求立即写入。

3. 标准列定制（`ColumnOptions.Store`）

Sink 默认包含 `Id`、`Message`、`MessageTemplate`、`Level`、`TimeStamp`、`Exception`、`Properties` 等标准列。你可以通过 `Store` 集合移除不需要的列，或添加默认未启用的列（如 `LogEvent`、`TraceId`、`SpanId`）。

各标准列的主要可配置属性：

| 列名 | 关键配置 | 说明 |
|---|---|---|
| `Id` | `DataType` | 默认为 `int`，可改为 `BigInt`（对应 C# `long`）以支持超大表。 |
| `Message` | `DataLength` | 默认为 `nvarchar(max)`。设为具体数值时，超长消息会被**截断**。 |
| `Level` | `StoreAsEnum` | 设为 `true` 时，以 `tinyint` 存储枚举整数值，而非字符串。 |
| `TimeStamp` | `ConvertToUtc` | 设为 `true` 时，时间戳会转换为 UTC 存储，丢弃原始时区信息。 |
| `Properties` | `DataType` | 可设为 `xml` 以利用 SQL Server 的 XML 索引提升查询性能（但有 CPU 开销）。 |

4. 自定义列（`AdditionalColumns`）

若需将特定的 Serilog 属性（如 `CorrelationId`、`RequestPath`）存入独立列，通过 `AdditionalColumns` 集合配置。每个 `SqlColumn` 通常需要指定：

| 属性 | 说明 |
|---|---|
| `ColumnName` | 数据库中的列名。 |
| `PropertyName` | 对应 Serilog 日志事件中的属性名。若省略，默认使用 `ColumnName`。 |
| `DataType` | SQL 数据类型（如 `SqlDbType.NVarChar`）。 |
| `DataLength` | 字符类型列的长度限制。 |

5. 重要注意事项

**`logEventFormatter` 与 `columnOptions` 互斥**：如果在配置中同时传入了 `logEventFormatter` 和 `columnOptions`，Sink 会忽略所有列配置，仅将格式化后的 JSON 整体写入一个列中。若需要保留自定义列，请勿传入 `logEventFormatter`。

**数据截断风险**：批量写入使用 `SqlBulkCopy`，若批次中某一行数据因超长等原因失败，**整个批次都可能被丢弃**。建议对 `Message` 等列设置合理的 `DataLength` 或在写入前确保数据符合表结构。

#### 16.4.3.3 Serilog MSSqlServer Sink 配置示例

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=PersonsDatabase;Integrated Security=True;Connect Timeout=30;Encrypt=True;Trust Server Certificate=False;Application Intent=ReadWrite;Multi Subnet Failover=False;Command Timeout=30"
  },
  "EPPlus": {
    "ExcelPackage": {
      "LicenseContext": "NonCommercial"
    }
  },
    "Serilog": {
    "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.File", "Serilog.Sinks.MSSqlServer" ],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.AspNetCore": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/app-.log",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 7,
          "fileSizeLimitBytes": 10485760,
          "rollOnFileSizeLimit": true,
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "MSSqlServer",
        "Args": {
          "connectionString": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=LogsDatabase;Integrated Security=True;",
          "tableName": "LogEvents",
          "autoCreateSqlTable": true,
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      }
    ],
    "Enrich": [ "FromLogContext", "WithMachineName", "WithThreadId" ]
  }
}

```

### 16.4.4 Serilog Seq Sink

[Seq](https://datalust.co/seq)是用于结构化日志数据的实时搜索和NRT服务器。

![2026-11-29-21-57-30](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-21-57-30.png)

#### 16.4.4.1 安装Seq软件

![2026-11-29-21-58-43](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-21-58-43.png)

#### 16.4.4.2 安装NuGet包

```bash
dotnet package add Serilog.Sinks.Seq
```

#### 16.4.4.3 Serilog Seq Sink 配置选项

Serilog.Sinks.Seq 的核心配置围绕**连接认证**、**批量发送行为**以及**动态级别控制**展开。与文本类 Sink 不同，Seq 作为结构化日志服务器，通常不需要配置 `outputTemplate`，格式化应通过 `formatter` 参数（传入 `ITextFormatter`）在特殊场景下使用。

1. 连接与认证

| 参数 | 类型 | 说明 |
|---|---|---|
| `serverUrl` | string | Seq 服务器的基础 URL，如 `http://localhost:5341` |
| `apiKey` | string | 用于认证的 Seq API Key。若 Seq 服务器要求认证，则必须提供 |

2. 批量发送行为

Seq Sink 默认采用异步批量发送，以下参数用于控制发送节奏。短生命周期程序或对实时性要求高的场景需调小这些值。

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `batchPostingLimit` | int | 1000 | 单批次最多发送的事件数 |
| `period` | TimeSpan | 2 秒 | 检查并发送待处理批次的时间间隔 |
| `queueSizeLimit` | int | 100,000 | 内存中等待发送的事件队列上限，超出后新事件将被丢弃 |
| `eventBodyLimitBytes` | long? | 262144 | 单个事件 JSON 体的字节上限，超过则丢弃该事件；设为 `null` 取消限制 |
| `retainedInvalidPayloadsLimitBytes` | long? | — | 存储发送失败请求的磁盘空间软限制 |

3. 过滤与级别控制

| 参数 | 类型 | 说明 |
|---|---|---|
| `restrictedToMinimumLevel` | LogEventLevel | Sink 级别的最低过滤门槛。**若设置了 `controlLevelSwitch`，此参数会被忽略** |
| `controlLevelSwitch` | LoggingLevelSwitch | 传入一个开关实例，Seq 服务器可通过 API Key 关联的级别动态更新它，从而远程控制日志级别。通常与 `MinimumLevel.ControlledBy()` 配合使用 |

4. 其他

| 参数 | 类型 | 说明 |
|---|---|---|
| `compact` | bool | 使用 `Serilog.Formatting.Compact` 定义的紧凑 JSON 格式发送事件 |
| `messageHandler` | HttpMessageHandler | 自定义用于发送日志的 `HttpClient` 的消息处理器 |
| `formatter` | ITextFormatter | 自定义事件序列化格式。通常不需要设置，仅用于控制发送给 Seq 的原始 JSON 结构 |

5. 关键注意事项

**退出前务必刷写缓冲区**：Seq Sink 的批量机制意味着日志不会立即到达服务器。控制台应用或短生命周期进程在退出前必须调用 `Log.CloseAndFlush()`，否则缓冲区中尚未发送的日志会随进程终止而丢失。

**格式化配置不适用于 Seq**：与 Console 或 File Sink 不同，`outputTemplate` 对 Seq Sink 不起作用。Seq 以结构化方式存储和展示日志，若需将 `SourceContext` 等属性显示为列，应在 Seq 界面中通过“Show as column”进行视图配置，而非在 Sink 配置中指定模板。

#### 16.4.4.4 Serilog Seq Sink 配置示例

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=PersonsDatabase;Integrated Security=True;Connect Timeout=30;Encrypt=True;Trust Server Certificate=False;Application Intent=ReadWrite;Multi Subnet Failover=False;Command Timeout=30"
  },
  "EPPlus": {
    "ExcelPackage": {
      "LicenseContext": "NonCommercial"
    }
  },
    "Serilog": {
    "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.File", "Serilog.Sinks.MSSqlServer", "Serilog.Sinks.Seq" ],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.AspNetCore": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/app-.log",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 7,
          "fileSizeLimitBytes": 10485760,
          "rollOnFileSizeLimit": true,
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "MSSqlServer",
        "Args": {
          "connectionString": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=LogsDatabase;Integrated Security=True;",
          "tableName": "LogEvents",
          "autoCreateSqlTable": true,
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "Seq",
        "Args": {
          "serverUrl": "http://localhost:5341",
          "apiKey": ""
        }
      }
    ],
    "Enrich": [ "FromLogContext", "WithMachineName", "WithThreadId" ]
  }
}
```

![2026-11-29-22-33-45](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-22-33-45.png)

### 16.4.5 Serilog RequestId

![2026-11-29-22-36-18](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-22-36-18.png)

请求ID是为每个请求自动生成的唯一编号，这样您可以根据请求ID记录该请求的所有日志。

每当ASP.NET Core接收到新请求时，它都会生成请求ID，这在内部称为跟踪标识符，Serilog会访问这些跟踪标识符，并将其称为请求ID。

简而言之，我们可以在一个请求下看到多条日志，所有日志都具有相同的请求ID作为参考。当需要在日志搜索特定请求的详细信息时（如尝试调试特定请求以查找某些错误或信息），便可以基于请求ID识别相关的日志事件。

![2026-11-29-22-48-55](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-22-48-55.png)

### 16.4.6 Serilog Enrichers

丰富器（增强器）是记录到Serilog中的额外值。

![2026-11-29-22-51-21](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-22-51-21.png)

#### 16.4.6.1 Serilog Enrichers 核心作用

Serilog Enrichers 的核心作用是**自动为每条日志事件附加结构化的上下文属性**，从而避免在每一处日志调用中手动重复传入相同信息，让日志消息本身保持简洁，而上下文数据可供结构化查询。

Enricher 会修改或添加日志事件上的属性。例如，你可以通过 Enricher 自动为每条日志加上当前线程 ID、机器名、环境名或 HTTP 请求 ID。这样，在输出模板中就可以直接引用这些属性（如 `{ThreadId}`），或者让 JSON 日志自动包含它们。

#### 16.4.6.2 Serilog Enrichers 配置方式

配置 Enricher 通常分为两步：**安装对应的 NuGet 包**，然后在 Logger 配置中调用 `.Enrich.With...()` 方法。

1. 代码配置（Program.cs 或 LoggerConfiguration）

这是在启动时直接配置的方式，最直观。

```csharp
Log.Logger = new LoggerConfiguration()
    .Enrich.WithThreadId()          // 需要 Serilog.Enrichers.Thread 包
    .Enrich.WithMachineName()       // 需要 Serilog.Enrichers.Environment 包
    .Enrich.FromLogContext()        // 启用 LogContext 支持（内置）
    .WriteTo.Console(outputTemplate: 
        "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj} <{ThreadId}>{NewLine}{Exception}")
    .CreateLogger();
```

**关键点**：如果使用 Console 或 File 等基于输出模板的 Sink，必须确保在 `outputTemplate` 中显式包含了你想显示的属性（如 `{ThreadId}`），否则这些属性虽然存在，但不会显示在文本日志中。

2. 配置文件配置（appsettings.json）

在 ASP.NET Core 中，通常结合 `Serilog.Settings.Configuration` 包从 JSON 读取配置。

```json
{
  "Serilog": {
    "Using": [ "Serilog.Enrichers.Thread", "Serilog.Enrichers.Environment" ],
    "Enrich": [ "FromLogContext", "WithThreadId", "WithMachineName" ],
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj} <{ThreadId}>{NewLine}{Exception}"
        }
      }
    ]
  }
}
```
**关键陷阱**：在 `appsettings.json` 中配置时，**必须**在 `Using` 数组中添加对应 Enricher 所在的程序集名称（如 `"Serilog.Enrichers.Thread"`）。否则，配置系统可能无法加载这些扩展方法，导致 Enricher 静默失效，日志中不会出现预期的属性。

#### 16.4.6.3 自定义 Enricher
如果内置的 Enricher 不满足需求（例如需要注入当前登录用户的 UserId），可以实现 `ILogEventEnricher` 接口。

```csharp
public class UserIdEnricher : ILogEventEnricher
{
    private readonly IUserContextService _userContext;
    // 构造函数注入服务...
    
    public void Enrich(LogEvent logEvent, ILogEventPropertyFactory propertyFactory)
    {
        var userId = _userContext.GetUserId();
        if (!string.IsNullOrEmpty(userId))
        {
            logEvent.AddPropertyIfAbsent(propertyFactory.CreateProperty("UserId", userId));
        }
    }
}

// 注册配置
builder.Host.UseSerilog((ctx, services, config) => config
    .ReadFrom.Configuration(ctx.Configuration)
    .Enrich.With(services.GetRequiredService<UserIdEnricher>())); // 从 DI 获取
```
自定义 Enricher 非常适合全局统一添加特定业务上下文，无需修改业务代码中的日志调用。

#### 16.4.6.4 常见问题排查

如果你配置了 Enricher 但日志里看不到效果，请依次检查：

1.  **依赖包**：是否安装了对应的 NuGet 包（如 `Serilog.Enrichers.Environment`）？
2.  **Using 声明**：JSON 配置中的 `Using` 数组是否包含了该程序集？
3.  **输出模板**：如果你用的是 Console/File Sink，`outputTemplate` 里是否漏写了对应的属性名（如 `{MachineName}`）？
4.  **LogContext**：如果你用的是 `LogContext.PushProperty` 或 `FromLogContext`，确保配置中调用了 `.Enrich.FromLogContext()`。

#### 16.4.6.5 Serilog Enrichers 配置示例

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=PersonsDatabase;Integrated Security=True;Connect Timeout=30;Encrypt=True;Trust Server Certificate=False;Application Intent=ReadWrite;Multi Subnet Failover=False;Command Timeout=30"
  },
  "EPPlus": {
    "ExcelPackage": {
      "LicenseContext": "NonCommercial"
    }
  },
    "Serilog": {
      "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.File", "Serilog.Sinks.MSSqlServer", "Serilog.Sinks.Seq", "Serilog.Enrichers.Thread", "Serilog.Enrichers.Environment" ],
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.AspNetCore": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj} {MachineName} {ThreadId} {NewLine}{Exception}"
        }
      },
      {
        "Name": "File",
        "Args": {
          "path": "logs/app-.log",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 7,
          "fileSizeLimitBytes": 10485760,
          "rollOnFileSizeLimit": true,
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj} {MachineName} {ThreadId} {NewLine}{Exception}"
        }
      },
      {
        "Name": "MSSqlServer",
        "Args": {
          "connectionString": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=LogsDatabase;Integrated Security=True;",
          "tableName": "LogEvents",
          "autoCreateSqlTable": true,
          "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}"
        }
      },
      {
        "Name": "Seq",
        "Args": {
          "serverUrl": "http://localhost:5341",
          "apiKey": ""
        }
      }
    ],
      "Enrich": [ "FromLogContext", "WithMachineName", "WithThreadId" ]
    }
}
```

![2026-11-29-23-31-43](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-23-31-43.png)

### 16.4.7 Serilog IDiagnosticContext

Serilog IDiagnosticContext 诊断上下文是将额外属性值添加到日志上下文的另一种方法，以便这些值将被记录到Serilog中。

![2026-11-29-23-41-17](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-23-41-17.png)

`IDiagnosticContext` 是 Serilog 在 ASP.NET Core 集成包（`Serilog.AspNetCore`）中提供的一个接口。它的核心作用是：**在 HTTP 请求处理过程中收集附加属性，并最终将这些属性合并到该请求结束时产生的唯一一条“请求完成”摘要日志中**。

#### 16.4.7.1 核心机制与用途

它与你可能熟悉的 `LogContext` 有本质区别，理解这一点至关重要：

*   **仅影响请求完成日志**：通过 `IDiagnosticContext.Set()` 添加的属性，**不会**出现在请求处理过程中你手动编写的其他日志（如 Controller 里的 `_logger.LogInformation`）里。它专门用于富化 `UseSerilogRequestLogging()` 中间件在请求结束时自动生成的那条摘要事件。

*   **折叠日志，减少噪音**：它的设计初衷是避免为了记录请求上下文（如用户 ID、业务相关 ID）而生成大量碎片化日志。你可以跨中间件、Controller、Service 多处收集信息，最后汇总到一条日志里，既减少了日志传输与存储量，又方便关联分析。

#### 16.4.7.2 典型用法

**1. 安装NuGet包**

```bash
dotnet package add Serilog.Extensions.Hosting
```

**2. 在 Controller 或 Service 中注入并设置属性**

通过依赖注入获取 `IDiagnosticContext`，在业务逻辑中设置你关心的值。请求结束时，这些值会自动附加到摘要日志上。

```csharp
public class HomeController : Controller
{
    readonly IDiagnosticContext _diagnosticContext;

    public HomeController(IDiagnosticContext diagnosticContext)
    {
        _diagnosticContext = diagnosticContext ?? throw new ArgumentNullException(nameof(diagnosticContext));
    }

    public IActionResult Index()
    {
        // 这条属性会出现在请求结束时的摘要日志中
        _diagnosticContext.Set("CatalogLoadTime", 1423);
        return View();
    }
}
```

**3. 通过中间件选项批量添加**

你可以利用 `UseSerilogRequestLogging` 的配置项，直接从 `HttpContext` 提取属性，这比在每个 Controller 里写更集中。

```csharp
app.UseSerilogRequestLogging(options =>
{
    options.EnrichDiagnosticContext = (diagnosticContext, httpContext) =>
    {
        diagnosticContext.Set("RequestHost", httpContext.Request.Host.Value);
        diagnosticContext.Set("RequestScheme", httpContext.Request.Scheme);
    };
});
```

#### 16.4.7.3 关键区别与注意事项

*   **与 `LogContext` 不互通**：如果你希望某个属性既出现在请求摘要里，又出现在请求过程中的其他手动日志里，你需要**分别**调用 `IDiagnosticContext.Set()` 和 `LogContext.PushProperty()`。两者是独立的上下文机制。

*   **非 HTTP 场景**：如果你需要在后台任务中使用类似的“收集后统一输出”功能，可以借助 `AmbientDiagnosticContextCollector` 来手动管理收集范围（`Begin` / `Set` / `TryComplete`），但这需要自行处理更多细节。

### 16.4.8 Serilog Timings

Serilog Timings 是另一个基于Serilog工作的包，这是记录特定代码块执行时间并将其添加到日志中的最佳方法之一。

![2026-11-29-23-45-57](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-11-29-23-45-57.png)

`Serilog Timings` 是一个轻量级库，用于将代码块的执行耗时记录为结构化的 Serilog 日志事件。它的核心设计是**一个操作只产生一条日志事件**（在操作完成时触发），从而避免日志噪音，并确保每次计时记录都包含 `Elapsed`（耗时，毫秒）和 `Outcome`（结果）等一致的属性，方便后续查询与分析。

#### 16.4.8.1 核心用法

**1. 安装NuGet包**

```bash
dotnet package add SerilogTimings
```

**2. 简单计时：`Operation.Time()`**

适用于只关心耗时的代码块。在 `using` 块结束时，会生成一条 Information 级别的日志，`Outcome` 固定为 `"completed"`。

```csharp
using (Operation.Time("Submitting payment for {OrderId}", order.Id))
{
    // 被计时的代码
}
// 日志输出类似：[INF] Submitting payment for order-12345 completed in 456.7 ms
```

所有模板中的属性（如 `OrderId`）以及 `Elapsed`、`Outcome` 都会成为日志事件的一等属性。

**3. 可控结果：`Operation.Begin()`**

当操作可能成功、失败或需要附加额外数据时使用。

```csharp
using (var op = Operation.Begin("Retrieving orders for {CustomerId}", customer.Id))
{
    // ... 业务逻辑
    op.Complete("Rows", orders.Rows.Length); // 成功完成，并附加 Rows 属性
}
```

*   **成功**：调用 `Complete()` 记录 Information 日志，`Outcome = "completed"`。
*   **遗弃（未完成）**：若 `using` 块结束时未调用 `Complete()`（例如因异常跳出），会自动记录一条 **Warning** 级别的日志，`Outcome = "abandoned"`。
*   **取消**：若操作不适用，可调用 `op.Cancel()` 完全抑制日志输出。

#### 16.4.8.2 关键配置与注意事项

**与 `ILogger` 配合**

如果手头有具体的 `ILogger` 实例，可使用扩展方法让计时日志走该实例的管道：
*   `logger.TimeOperation(...)` 等价于 `Operation.Time()`。
*   `logger.BeginOperation(...)` 等价于 `Operation.Begin()`。
*   如需调整日志级别，可使用 `Operation.At(LogEventLevel.Debug).Time(...)` 或 `logger.OperationAt(...)`。

**启用 `OperationId` 追踪**

在 `LoggerConfiguration` 中调用 `.Enrich.FromLogContext()`。启用后，Serilog Timings 会自动为计时块内的所有日志事件附加 `OperationId` 属性，便于将计时结果与操作过程中的其他日志关联起来。这是官方推荐的做法。

**重要陷阱：参数捕获时机**

由于日志事件是在操作**结束时**才写入的，传给 `Begin()` 或 `Time()` 的参数值也是在**结束时**才被读取。**切勿传入在操作过程中可能被修改的对象**（如可变集合或会变化的变量），否则日志中记录的值将不是操作开始时的状态。

**单独输出计时日志（可选）**

如果希望将计时日志单独写入文件，可以在 Sink 配置中通过 `Filter.ByIncludingOnly` 筛选包含 `Elapsed` 属性的事件。为避免误匹配手动添加了 `Elapsed` 的其他日志，建议在计时操作中统一附加一个自定义标记属性（如 `.EnrichWith("IsTimingLog", true)`），然后按此属性过滤。

### 16.4.9 Serilog LogContext

`LogContext` 是 Serilog 原生的环境上下文机制，用于在特定代码执行范围内，为**所有**日志事件动态附加额外属性。它与 `IDiagnosticContext` 的关键区别在于：`LogContext` 影响作用域内的每一条日志，而 `IDiagnosticContext` 仅影响请求结束时的单条摘要日志。

#### 16.4.9.1 核心用法

**1. 启用配置**
必须在 Logger 配置时调用 `.Enrich.FromLogContext()`，否则 `LogContext` 中推送的属性不会生效。
```csharp
Log.Logger = new LoggerConfiguration()
    .Enrich.FromLogContext()
    .WriteTo.Console()
    .CreateLogger();
```

**2. 推送与释放属性**
使用 `LogContext.PushProperty()` 将属性推入当前执行上下文。返回的 `IDisposable` 对象被释放时，属性即被移除。通常配合 `using` 语句使用，确保作用域正确结束。
```csharp
using (LogContext.PushProperty("OrderId", order.Id))
{
    // 此范围内的所有日志都会自动带上 OrderId 属性
    Log.Information("开始处理订单");
    // ...
    Log.Information("订单处理完成");
}
```

#### 16.4.9.2 关键机制与陷阱

**覆盖与优先级**
推送同名属性会覆盖外层（更早推送）的同名属性，直到该层被释放。但需要注意：如果日志消息模板中直接传入了同名参数（如 `Log.Information("{Value}", 3)`），**消息模板中的值优先于** `LogContext` 中的值。这是 Serilog 的既定设计，以避免上下文值意外篡改日志消息的本意。

**严格的后进先出（LIFO）顺序**
`LogContext` 内部是一个栈结构。`PushProperty` 返回的 `IDisposable` 对象**必须严格按照推入的逆序释放**。如果不按顺序释放，行为是未定义的。因此，务必使用嵌套的 `using` 块，而不是手动持有并跨方法乱序释放。

**异步环境下的陷阱**
`LogContext` 底层依赖 `AsyncLocal`。在异步方法中，子任务会继承父任务在创建时刻的上下文快照，但子任务对 `LogContext` 的修改**不会**回流到父任务。这意味着：
*   在 `await` 之前用 `using` 推入的属性，在 `await` 之后继续在同一方法内是有效的。
*   不要在父方法中推入属性，然后期望在子方法中（通过非 `using` 方式）推入的属性能在父方法的后续代码中可见。
*   如果需要在异步调用链中传递上下文，确保 `PushProperty` 的 `using` 作用域覆盖整个异步操作。

**与 `IDiagnosticContext` 不互通**
两者是独立的管道。如果希望一个属性既出现在请求摘要日志（`IDiagnosticContext`）中，又出现在请求处理过程中的普通日志（`LogContext`）里，必须**分别手动设置**，它们不会自动同步。

#### 16.4.9.3 典型场景

*   **请求级关联**：在 ASP.NET Core 中间件中，根据请求信息推送 `RequestId`、`TenantId`，使该请求下所有业务日志自动携带这些标识，便于串联排查。
*   **后台任务追踪**：在后台任务开始时推入 `JobId`，任务执行期间的所有日志都会带上该 ID，任务结束后自动清理。

# 第17章 过滤器 Filters

过滤器是 ASP.NET Core 中用于在请求处理管道的特定阶段插入横切关注点（cross-cutting concerns）的机制。它允许你在 Action 执行前后、异常发生时、结果生成时运行自定义代码。

![2026-12-01-12-26-47](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-01-12-26-47.png)

## 17.1 过滤器类型与执行顺序

ASP.NET Core 提供以下几种过滤器，按执行顺序排列：

![2026-12-01-12-27-06](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-01-12-27-06.png)

| 顺序 | 过滤器类型 | 接口 | 执行阶段 |
|------|-----------|------|---------|
| 1 | 授权过滤器 | `IAuthorizationFilter` | 最先执行，在模型绑定之前 |
| 2 | 资源过滤器 | `IResourceFilter` | 授权之后、模型绑定之前 |
| 3 | 操作过滤器 | `IActionFilter` | Action 执行前后 |
| 4 | 异常过滤器 | `IExceptionFilter` | 发生未处理异常时 |
| 5 | 结果过滤器 | `IResultFilter` | Action 结果执行前后 |

> 实际执行顺序：授权 → 资源（前） → 操作（前）→ 操作执行 → 操作（后）→ 异常过滤器（如有异常）→ 结果（前）→ 结果执行 → 结果（后）→ 资源（后）

## 17.2 各过滤器详解

### 17.2.1 授权过滤器（Authorization Filter）

![2026-12-06-14-35-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-14-35-58.png)

![2026-12-06-14-36-25](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-14-36-25.png)

![2026-12-06-14-36-37](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-14-36-37.png)

在 ASP.NET Core 中，**授权过滤器（Authorization Filters）是过滤器管道中最早执行的过滤器**，负责控制对 Action 方法的访问权限。它的核心特点是只有“之前”逻辑（before method），没有“之后”逻辑（after method），一旦判定请求未获授权，会直接短路管道，阻止后续处理。

#### 17.2.1.1 核心特性与官方建议

官方明确建议：**优先配置授权策略或编写自定义授权策略，而不是直接编写自定义授权过滤器**。内置的授权过滤器本身并不执行具体的授权判断，而是负责调用底层的授权系统来完成校验。此外，切勿在授权过滤器中抛出异常，因为该异常不会被异常过滤器捕获处理；如果发生异常，应考虑发出质询（challenge）。

#### 17.2.1.2 与中间件授权的选型

在大多数涉及业务逻辑的授权场景中，授权过滤器是更合适的选择，因为它运行在路由匹配之后，能够直接获取控制器元数据、路由参数和完整的 `HttpContext` 上下文，且能方便地复用 Policy、角色等官方能力。中间件授权则更适合与业务接口无关的全局校验（如全站请求签名验证），因为它运行在路由匹配之前，无法直接获取 Action 级别的详细信息。

#### 17.2.1.3 典型用法：全局强制认证

虽然推荐使用回退策略（FallbackPolicy）来实现全局认证要求，但授权过滤器也可作为替代方案。以下代码展示了如何通过全局注册 `AuthorizeFilter`，要求所有请求必须经过身份验证：

```csharp
// 在 ConfigureServices 中配置
services.AddControllers(config =>
{
    var policy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build();
    config.Filters.Add(new AuthorizeFilter(policy));
});
```

对于不需要认证的端点（如登录页或公开页面），可以单独添加 `[AllowAnonymous]` 特性来放行。

#### 17.2.1.4 关键执行顺序

授权过滤器是管道中的第一道关卡。只有授权过滤器执行通过后，资源过滤器（Resource Filters）才会运行；如果授权失败，请求处理会立即终止。

#### 17.2.1.5 示例代码

```csharp
public class MyAuthFilter : IAuthorizationFilter
{
    public void OnAuthorization(AuthorizationFilterContext context)
    {
        if (!context.HttpContext.User.Identity.IsAuthenticated)
        {
            context.Result = new UnauthorizedResult(); // 短路管道
        }
    }
}
```

### 17.2.2 资源过滤器（Resource Filter）

![2026-12-06-01-34-47](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-01-34-47.png)

![2026-12-06-01-35-01](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-01-35-01.png)

![2026-12-06-01-35-11](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-01-35-11.png)

在 ASP.NET Core 中，**Resource Filters（资源过滤器）** 是一种在过滤器管道中执行时机非常早的过滤器。它会在**授权过滤器之后**、**模型绑定之前**运行，并在管道剩余部分完成后再次执行。

#### 17.2.2.1 核心特性与用途

Resource Filters 最显著的能力是**短路管道**。如果它在执行阶段设置了结果，就能直接跳过后续的模型绑定、操作执行等大部分流程，这在缓存命中或提前拒绝请求时非常高效。

除了短路，它还有以下典型应用场景：

*   **控制表单读取**：可以防止模型绑定访问表单数据。
*   **大文件上传**：用于拦截或处理大文件上传，避免表单数据被一次性读入内存造成压力。

#### 17.2.2.2 实现方式

要实现一个 Resource Filter，你需要创建一个类，实现 `IResourceFilter`（同步）或 `IAsyncResourceFilter`（异步）接口。

以同步接口为例，它包含两个方法：

*   `OnResourceExecuting`：在管道其余部分（如模型绑定）之前执行。
*   `OnResourceExecuted`：在管道其余部分完成之后执行。

**一个用于短路的简单示例：**

```csharp
public class ShortCircuitingResourceFilterAttribute : Attribute, IResourceFilter
{
    public void OnResourceExecuting(ResourceExecutingContext context)
    {
        // 设置 Result 即可短路后续管道
        context.Result = new ContentResult()
        {
            Content = "请求被资源过滤器短路"
        };
    }

    public void OnResourceExecuted(ResourceExecutedContext context)
    {
        // 管道完成后执行
    }
}
```


#### 17.2.2.3 关键注意事项

1.  **执行顺序**：在过滤器管道中，只有**授权过滤器**比它更早运行。
2.  **异常处理**：**不要**在 Resource Filter 中捕获异常。它不应该处理在资源过滤器自身、结果过滤器或 MVC 结果执行过程中发生的异常。
3.  **结果过滤器影响**：如果 Resource Filter 短路了管道，那么**结果过滤器（Result Filters）将不会被执行**。如果需要无论是否短路都运行某些逻辑，应考虑使用 `IAlwaysRunResultFilter`。
4.  **与中间件的关系**：Resource Filter 在管道中的行为类似于中间件，但它属于 MVC 运行时的一部分。另外，通过 `MiddlewareFilterAttribute` 也可以将中间件作为过滤器运行，其执行阶段与 Resource Filter 相同。

### 17.2.3 操作过滤器（Action Filter）

操作过滤器在 **Action 方法执行前后**运行，是 MVC 管道中最常用的过滤器之一。它可以读取/修改参数、短路 Action、捕获异常等。

![2026-12-01-12-49-47](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-01-12-49-47.png)

![2026-12-01-12-49-57](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-01-12-49-57.png)


#### 17.2.3.1 执行时机

```
Authorization Filters
  → Resource Filters
    → Model Binding
      → Action Filters (OnActionExecuting)   ← 此时 Action 尚未执行
        → Action 方法执行
      → Action Filters (OnActionExecuted)     ← Action 已执行完
        → Result Filters
          → Result 执行
```

关键点：操作过滤器在**模型绑定之后**运行，因此可以访问到已绑定的 `ActionArguments`。

#### 17.2.3.2 接口定义

```csharp
public interface IActionFilter : IFilterMetadata
{
    void OnActionExecuting(ActionExecutingContext context);  // Action 执行前
    void OnActionExecuted(ActionExecutedContext context);    // Action 执行后
}

// 异步版本（推荐）
public interface IAsyncActionFilter : IFilterMetadata
{
    Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next);
}
```

#### 17.2.3.3 两个 Context 的关键属性

**`ActionExecutingContext`（执行前）**

| 属性 | 说明 |
|------|------|
| `ActionArguments` | `IDictionary<string, object?>`，已绑定的方法参数，**可读可改** |
| `Controller` | 当前控制器实例 |
| `Result` | 设置它会**短路** Action，直接返回结果 |
| `ActionDescriptor` | 当前 Action 元数据 |
| `HttpContext` | 请求上下文 |

**`ActionExecutedContext`（执行后）**

| 属性 | 说明 |
|------|------|
| `Result` | Action 返回的 `IActionResult`，**可替换** |
| `Exception` | Action 抛出的异常 |
| `ExceptionHandled` | 设为 `true` 则异常不再向上抛 |
| `Canceled` | 是否被取消 |

#### 17.2.3.4 同步实现示例

```csharp
public class LogActionFilter : IActionFilter
{
    private readonly ILogger<LogActionFilter> _logger;

    public LogActionFilter(ILogger<LogActionFilter> logger) => _logger = logger;

    public void OnActionExecuting(ActionExecutingContext context)
    {
        _logger.LogInformation("执行 {Action}，参数: {@Args}",
            context.ActionDescriptor.DisplayName,
            context.ActionArguments);
    }

    public void OnActionExecuted(ActionExecutedContext context)
    {
        _logger.LogInformation("完成 {Action}，结果类型: {Result}，异常: {Ex}",
            context.ActionDescriptor.DisplayName,
            context.Result?.GetType().Name,
            context.Exception?.Message);
    }
}
```

#### 17.2.3.5 异步实现示例（推荐）

```csharp
public class TimingActionFilter : IAsyncActionFilter
{
    private readonly ILogger<TimingActionFilter> _logger;

    public TimingActionFilter(ILogger<TimingActionFilter> logger) => _logger = logger;

    public async Task OnActionExecutionAsync(
        ActionExecutingContext context, ActionExecutionDelegate next)
    {
        var sw = Stopwatch.StartNew();

        // ---- Before ----
        _logger.LogInformation("Action 开始");

        var executed = await next();   // 执行 Action（含后续 Action 过滤器）

        // ---- After ----
        sw.Stop();
        if (executed.Exception != null && !executed.ExceptionHandled)
        {
            _logger.LogError(executed.Exception, "Action 异常，耗时 {Ms}ms", sw.ElapsedMilliseconds);
        }
        else
        {
            _logger.LogInformation("Action 完成，耗时 {Ms}ms", sw.ElapsedMilliseconds);
        }
    }
}
```

#### 17.2.3.6 典型用途

1. 短路 Action（不执行业务逻辑）

```csharp
public class ValidationFilterAttribute : IActionFilter
{
    public void OnActionExecuting(ActionExecutingContext context)
    {
        if (!context.ModelState.IsValid)
        {
            // 设置 Result 直接返回，Action 不再执行
            context.Result = new BadRequestObjectResult(context.ModelState);
        }
    }

    public void OnActionExecuted(ActionExecutedContext context) { }
}
```

2. 修改绑定后的参数

```csharp
public void OnActionExecuting(ActionExecutingContext context)
{
    if (context.ActionArguments.TryGetValue("page", out var p) && (int)p! < 1)
        context.ActionArguments["page"] = 1;
}
```

3. 捕获并处理 Action 异常

```csharp
public void OnActionExecuted(ActionExecutedContext context)
{
    if (context.Exception is BusinessException be)
    {
        context.Result = new ObjectResult(new { code = be.Code, msg = be.Message })
        {
            StatusCode = 400
        };
        context.ExceptionHandled = true;  // 标记已处理，不再向上冒泡
    }
}
```

4. 缓存（配合内存/分布式缓存）

```csharp
public async Task OnActionExecutionAsync(
    ActionExecutingContext context, ActionExecutionDelegate next)
{
    var cacheKey = context.HttpContext.Request.Path + context.HttpContext.Request.QueryString;
    if (_cache.TryGetValue(cacheKey, out object? cached))
    {
        context.Result = new ObjectResult(cached);  // 命中缓存，短路
        return;
    }

    var executed = await next();
    if (executed.Result is ObjectResult obj && obj.StatusCode is null or 200)
        _cache.Set(cacheKey, obj.Value, TimeSpan.FromMinutes(5));
}
```

#### 17.2.3.7 注册方式

**1. 特性（Attribute）—— 需要无参构造**

```csharp
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method)]
public class ValidateModelAttribute : Attribute, IActionFilter
{
    public void OnActionExecuting(ActionExecutingContext context) { /* ... */ }
    public void OnActionExecuted(ActionExecutedContext context) { }
}

// 使用
[ValidateModel]
public IActionResult Create([FromBody] OrderDto dto) { ... }
```

**2. 全局注册（Program.cs）**

```csharp
builder.Services.AddControllers(options =>
{
    options.Filters.Add<TimingActionFilter>();      // 走 DI
    // options.Filters.Add(new LogActionFilter());  // 实例
});
```

**3. 需要 DI 服务的特性 → `[ServiceFilter]` / `[TypeFilter]`**

```csharp
[ServiceFilter(typeof(TimingActionFilter))]   // 需在 DI 注册
public IActionResult Index() => View();

[TypeFilter(typeof(TimingActionFilter), Arguments = new object[] { "abc" })]
public IActionResult Detail(int id) => View();
```

#### 17.2.3.8 与结果过滤器对比

| 对比项 | Action Filter | Result Filter |
|--------|---------------|---------------|
| 执行时机 | Action 方法前后 | 结果执行前后 |
| 能否短路 Action | **能**（设置 `context.Result`） | 不能 |
| 能否替换返回结果 | 能（`ActionExecutedContext.Result`） | 能（`ResultExecutingContext.Result`） |
| 捕获 Action 异常 | **能**（`ExceptionHandled`） | 只能捕获结果执行异常 |
| 访问方法参数 | **能**（`ActionArguments`） | 不能 |
| 典型用途 | 校验、短路、缓存、异常处理、审计 | 结果包装、响应头、序列化干预 |

#### 17.2.3.9 执行顺序（洋葱模型）

```
全局过滤器 → 控制器过滤器 → Action 过滤器（按特性/注册顺序）
OnActionExecuting: 由外到内
OnActionExecuted : 由内到外（后进先出）
```

可通过 `IOrderedFilter.Order` 控制先后（值越小越先执行外层）。

```csharp
public class MyFilter : IActionFilter, IOrderedFilter
{
    public int Order => -1;   // 越小越靠外层
}
```

#### 17.2.3.10 注意事项

- **同步 vs 异步**：推荐 `IAsyncActionFilter`，可异步包裹前后逻辑；若同类型既实现同步又异步，只调用异步版本。
- **`[ServiceFilter]` 的过滤器生命周期默认是单例**（取决于 DI 注册），注意不要误存请求级状态；需要请求级用 `AddScoped` + `[ServiceFilter]`，或 `[TypeFilter]` 指定。
- **短路后**：`OnActionExecuting` 设置 `Result` 会跳过 Action，但仍会进入 `OnActionExecuted`（此时 `Exception` 为 null）。
- **全局过滤器的执行顺序**：多个全局过滤器按 `Order` 排序；`Add()` 注册顺序并非唯一依据。
- **Minimal API** 不使用 Action Filter，改用 `IEndpointFilter`。
- **异常过滤器 (`IExceptionFilter`)** 比在 Action Filter 中处理异常更专注于统一异常策略，二者可配合使用。

### 17.2.4 异常过滤器（Exception Filter）

异常过滤器专门用于**集中处理 Action 执行阶段抛出的未处理异常**，是实现统一异常响应的常用手段。

![2026-12-06-19-18-21](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-19-18-21.png)

![2026-12-06-19-18-30](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-19-18-30.png)

![2026-12-06-19-18-39](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-19-18-39.png)

#### 17.2.4.1 执行时机与作用范围

```
Action 执行 → Result 执行
        ↓ 抛出异常
   Exception Filter 捕获
        ↓
   context.ExceptionHandled = true → 返回处理后的结果
                                 = false → 异常继续向上抛（500）
```

**重要边界：**
- ✅ 能捕获：**Action 方法**、**Action 过滤器**、**结果过滤器**中抛出的异常（即 Action 执行之后、结果执行之前的阶段）
- ❌ 不能捕获：**模型绑定**、**授权/资源过滤器**、**路由匹配**、**中间件**中的异常
- 未处理的异常最终由 `ExceptionHandlerMiddleware`（如 `app.UseExceptionHandler`）兜底

#### 17.2.4.2 接口定义

```csharp
public interface IExceptionFilter : IFilterMetadata
{
    void OnException(ExceptionContext context);
}

// 异步版本（.NET Core 中异常过滤器只有同步接口，但可用 IAsyncExceptionFilter）
public interface IAsyncExceptionFilter : IFilterMetadata
{
    Task OnExceptionAsync(ExceptionContext context);
}
```

#### 17.2.4.3 `ExceptionContext` 关键属性

| 属性 | 说明 |
|------|------|
| `Exception` | 捕获到的异常对象 |
| `ExceptionHandled` | 设为 `true` 表示已处理，异常不再向上抛 |
| `Result` | 设置返回给客户端的结果（`IActionResult`） |
| `HttpContext` | 请求上下文 |
| `ActionDescriptor` | 当前 Action 元数据 |

> **注意**：只有当 `ExceptionHandled = true` 且设置了 `Result`，才会返回自定义响应；否则异常继续冒泡到中间件，返回 500。

#### 17.2.4.4 实现示例

```csharp
public class GlobalExceptionFilter : IExceptionFilter
{
    private readonly ILogger<GlobalExceptionFilter> _logger;

    public GlobalExceptionFilter(ILogger<GlobalExceptionFilter> logger)
        => _logger = logger;

    public void OnException(ExceptionContext context)
    {
        _logger.LogError(context.Exception, "捕获未处理异常");

        if (context.Exception is BusinessException be)
        {
            context.Result = new ObjectResult(new
            {
                code = be.Code,
                message = be.Message
            })
            { StatusCode = StatusCodes.Status400BadRequest };
        }
        else
        {
            context.Result = new ObjectResult(new
            {
                code = 500,
                message = "服务器内部错误"
            })
            { StatusCode = StatusCodes.Status500InternalServerError };
        }

        context.ExceptionHandled = true;   // 关键：标记已处理
    }
}
```

#### 17.2.4.5 注册方式

**1. 全局注册（最常见）**

```csharp
// Program.cs
builder.Services.AddControllers(options =>
{
    options.Filters.Add<GlobalExceptionFilter>();   // 走 DI
});
```

**2. 控制器/Action 级特性**

```csharp
[ServiceFilter(typeof(GlobalExceptionFilter))]
public class OrderController : Controller { ... }
```

> 异常过滤器通常**全局注册**，粒度太细意义不大——因为任何异常都应被统一兜底。

#### 17.2.4.6 典型用途

- 统一 API 错误响应格式（`code` / `message` / `traceId`）
- 将业务异常映射为对应 HTTP 状态码
- 记录异常日志、埋点告警
- 敏感信息脱敏（生产环境不返回堆栈）

#### 17.2.4.7 与中间件异常处理的关系

| 方式 | 适用范围 |
|------|----------|
| **异常过滤器** | 仅 MVC Action 管道内的异常 |
| **`UseExceptionHandler` 中间件** | 整个请求管道（含模型绑定、路由等） |

**实践中常"双保险"：**
- 过滤器负责把业务异常转成友好的 `IActionResult`
- 中间件负责兜底所有漏网异常（含过滤器外、非 MVC 请求）

#### 17.2.4.8 注意事项

- **必须设置 `ExceptionHandled = true`**，否则异常照样冒泡。
- **无法捕获模型绑定异常**（如 JSON 反序列化失败），这类需用 `ApiBehaviorOptions` 或中间件处理。
- **无法捕获中间件/路由/授权阶段的异常**。
- **无法改写已开始响应的状态**：如果结果已部分写入响应流，设置 `Result` 可能无效。
- **异步接口**：`IAsyncExceptionFilter` 实际在 MVC 内部仍按同步调用处理，优先实现 `IExceptionFilter` 即可。
- **生产环境**：注意区分环境返回详细堆栈（`Development`）还是脱敏信息（`Production`）。

#### 17.2.4.9 简要对比例子

| 场景 | 是否触发异常过滤器 |
|------|-------------------|
| Action 抛 `throw new Exception()` | ✅ |
| Action 过滤器抛异常 | ✅ |
| 结果过滤器（如视图渲染）抛异常 | ✅ |
| 模型绑定失败（[FromBody] 反序列化错误） | ❌ |
| 授权失败（401/403） | ❌ |
| 路由未匹配（404） | ❌ |
| 中间件抛异常 | ❌ |

一句话总结：**异常过滤器 = 针对 MVC Action 管道的统一异常出口，配合异常处理中间件形成完整兜底**。

> 异常过滤器**不能捕获**：模型绑定异常、中间件异常、Action 结果序列化异常。全局异常建议同时使用中间件。

#### 17.2.4.10 异常过滤器答疑解惑

---

**为什么有些教材和文档说明中指出Exception Filter可以捕获模型绑定阶段抛出的异常呢？**

之前得到的结论“异常过滤器无法捕获模型绑定阶段的异常”在**绝大多数实际场景下是正确的**，但有些教材的说法也并非完全错误。这种矛盾源于**官方文档的表述与框架实际默认行为之间存在一个微妙的“时间差”**。

*教材的依据：官方文档的“字面表述”*

很多教材（以及一些技术博客）会直接引用微软官方文档的原文。在 ASP.NET Core 的官方文档中，关于异常过滤器的说明确实明确写着，它可以处理发生在以下阶段的未处理异常：

> “Handle unhandled exceptions that occur in Razor Page or controller creation, **model binding**, action filters, or action methods.” 

部分开发者甚至通过测试验证了这一点，表示用 `IExceptionFilter` 确实捕获到了模型绑定阶段的异常。因此，教材的编写者如果仅依据官方文档的字面描述，就会得出“异常过滤器可以捕获模型绑定异常”的结论。

*现实的复杂性：框架的“默认拦截”机制*

然而，在实际开发中（尤其是 Web API 场景），你很可能根本等不到异常过滤器出手，异常就已经被框架“消化”掉了。

关键在于 ASP.NET Core 的**默认行为**。对于带有 `[ApiController]` 特性的控制器，当模型绑定或验证失败时，框架内置的 `ModelStateInvalidFilter` 会**自动短路请求**，直接返回一个标准的 400 Bad Request 响应。这个过程**并不会抛出异常**。

既然没有异常被抛出，异常过滤器自然就没有机会执行。这就是为什么很多开发者在实践中发现“过滤器根本抓不到模型绑定错误”的原因——**不是过滤器抓不到异常，而是框架默认根本不产生这个异常**。

*总结*

所以，更准确的结论是：

1.  **从机制上说**：异常过滤器在管道中的位置，**理论上**可以覆盖模型绑定阶段（这是官方文档表述的依据）。
2.  **从实践上说**：由于框架默认的模型验证拦截机制，模型绑定失败通常**不会以异常形式**出现，因此过滤器在默认配置下**通常不会**被触发。

如果你确实需要在一个地方统一处理模型绑定错误，要么像一些文章建议的那样，关闭默认拦截（设置 `SuppressModelStateInvalidFilter = true`），让错误以异常形式抛出；要么就使用异常处理中间件，它的覆盖范围比过滤器更广。

---

**单看管道顺序，异常过滤器存在于结果过滤器之前，可为什么结果过滤器抛出的异常能被异常过滤器捕获？**

你观察得很敏锐，这里确实存在一个**执行顺序上的表面矛盾**。让我把它拆开讲清楚。

*先理清执行顺序*

MVC 管道的实际顺序是：

```
Action Filters (OnActionExecuting)
  → Action 方法
→ Action Filters (OnActionExecuted)
  → Exception Filters (OnException)      ← 注意：异常过滤器在这里
    → Result Filters (OnResultExecuting)
      → Result 执行（视图渲染 / JSON 序列化）
    → Result Filters (OnResultExecuted)
```

单看这个顺序，异常过滤器**确实在结果过滤器之前**。那么“结果过滤器抛异常能被异常过滤器捕获”怎么可能成立？答案是：**MVC 内部用 try/catch 把整段包裹起来，异常是在 catch 块里才交给异常过滤器处理的。**

*关键：MVC 源码里的 try/catch 结构*

在 `ResourceInvoker.InvokeFilterPipelineAsync` 中，MVC 大致是这样组织的（简化）：

```csharp
try
{
    // 执行 Action Filters + Action 方法
    await InvokeActionMethodAsync();

    // 执行 Result Filters + Result
    await InvokeAlwaysRunResultFiltersAsync();   // 含 Result Filter 与 Result 执行
}
catch (Exception ex)
{
    // 异常发生后才进入异常过滤器
    await InvokeExceptionFiltersAsync(ex);
}
```

所以真实流程是：

1. 先正常走 Action → ActionFilter → **ResultFilter/Result**；
2. 如果**结果过滤器或结果执行阶段**抛出异常，被外层 `catch` 捕获；
3. 在 `catch` 块里，才**回头调用异常过滤器的 `OnException`**。

也就是说，异常过滤器**不是**在时间线上“先于结果过滤器运行”，而是**它的调用被延迟到了 catch 块中**。顺序图里“Exception Filters 在 Result Filters 之前”只是**静态的管道声明顺序**，实际触发要靠异常发生。你之前的疑问正是把“声明顺序”误当成“必然执行顺序”了。

*一个具体例子*

```csharp
public class MyResultFilter : IResultFilter
{
    public void OnResultExecuting(ResultExecutingContext context)
    {
        throw new InvalidOperationException("结果过滤器抛异常");
    }
    public void OnResultExecuted(ResultExecutedContext context) { }
}

public class MyExceptionFilter : IExceptionFilter
{
    public void OnException(ExceptionContext context)
    {
        // 这里能收到上面那个 InvalidOperationException
        context.Result = new ObjectResult("已处理") { StatusCode = 500 };
        context.ExceptionHandled = true;
    }
}
```

运行结果：`MyExceptionFilter.OnException` **确实会被调用**，`context.Exception` 就是结果过滤器抛出的那个异常。

原因是：`OnResultExecuting` 在 `try` 块内执行，抛出后进入 `catch`，然后 `InvokeExceptionFiltersAsync` 被调用。

*为什么会有“结果过滤器异常能被捕获”与“异常过滤器在前”并存的错觉*

| 视角 | 描述 |
|------|------|
| **声明/管道顺序** | Exception Filter 定义在 Result Filter 之前 |
| **实际执行顺序** | 正常路径下 Result Filter 先跑；一旦抛异常，才跳转到 Exception Filter |
| **本质** | 异常过滤器是“**异常发生后的回调**”，不是“流程中必然经过的节点” |

异常过滤器更像是一个**兜底的 handler**，而不是顺序链条上一个必然执行的环节。它的 `OnException` 只有在 `try` 块里真的抛出异常时才会被调用。这也解释了为什么它“排在前面”却能处理“排在后面”的异常。

*需要留意的边界（回到之前的对比表）*

- **能捕获**：Action 方法、Action 过滤器、**Result 过滤器（OnResultExecuting/OnResultExecuted）**、Result 执行（视图渲染、序列化）中的异常 —— 因为它们都在同一个 `try` 块里。
- **不能捕获**：模型绑定、授权、资源过滤器、路由、中间件 —— 这些要么在 `try` 之外，要么在 MVC 管道之外。

> 补充一点细节：如果异常发生在 `OnResultExecuting` 中，此时原 Result 尚未真正执行，异常过滤器设置新 `Result` 是有效的；如果异常发生在**结果已经开始写入响应流之后**（如视图渲染到一半），再设置 `Result` 可能因响应已开始而无效，这一点在实践中要注意。

*一句话总结*

异常过滤器“排在结果过滤器之前”只是**管道声明顺序**；真正让它能捕获结果过滤器异常的，是 **MVC 在 `ResourceInvoker` 中用 `try/catch` 把 Action 与 Result 两段都包住，异常发生后在 `catch` 里回调异常过滤器**。所以“异常过滤器在前”与“能捕获后面阶段的异常”并不矛盾——**它是异常驱动的回调，而非顺序驱动的节点**。

---

### 17.2.5 结果过滤器（Result Filter）

在 Action 结果执行前后运行，适合统一包装响应。

![2026-12-06-00-15-10](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-00-15-10.png)

![2026-12-06-00-45-47](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-00-45-47.png)

![2026-12-06-00-46-24](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-00-46-24.png)


结果过滤器在 Action 执行**之后**、结果**执行之前/之后**运行，主要用来对 `IActionResult` 的执行过程进行干预。

#### 17.2.5.1 执行时机

```
Authorization Filters
  → Resource Filters
    → Model Binding
      → Action Filters (Before)
        → Action 执行
      → Action Filters (After)
        → Exception Filters (如有异常)
      → Result Filters (Before Result)
        → Result 执行 (如视图渲染、JSON 序列化)
      → Result Filters (After Result)
  → Resource Filters (After)
→ Result 返回给客户端
```

关键点：结果过滤器**只在 Action 成功返回结果时执行**；如果 Action 抛异常被异常过滤器处理，结果过滤器可能不执行。

#### 17.2.5.2 接口定义

```csharp
public interface IResultFilter : IFilterMetadata
{
    void OnResultExecuting(ResultExecutingContext context);
    void OnResultExecuted(ResultExecutedContext context);
}

// 异步版本
public interface IAsyncResultFilter : IFilterMetadata
{
    Task OnResultExecutionAsync(ResultExecutingContext context, ResultExecutionDelegate next);
}
```

#### 17.2.5.3 同步实现示例

```csharp
public class LogResultFilter : IResultFilter
{
    private readonly ILogger<LogResultFilter> _logger;

    public LogResultFilter(ILogger<LogResultFilter> logger) => _logger = logger;

    public void OnResultExecuting(ResultExecutingContext context)
    {
        // 可在此修改或替换结果
        _logger.LogInformation("即将执行结果: {Result}", 
            context.Result.GetType().Name);
    }

    public void OnResultExecuted(ResultExecutedContext context)
    {
        _logger.LogInformation("结果执行完成, 取消={Canceled}, 异常={Exception}",
            context.Canceled, context.Exception?.Message);
    }
}
```

#### 17.2.5.4 异步实现示例（推荐，可环绕结果执行）

```csharp
public class TimingResultFilter : IAsyncResultFilter
{
    public async Task OnResultExecutionAsync(
        ResultExecutingContext context, ResultExecutionDelegate next)
    {
        var sw = Stopwatch.StartNew();

        // ---- Before ----
        // 例如：包装结果、添加响应头
        context.HttpContext.Response.Headers["X-Result-Filter"] = "on";

        await next();   // 执行结果

        // ---- After ----
        sw.Stop();
        context.HttpContext.Response.Headers["X-Elapsed-Ms"] = 
            sw.ElapsedMilliseconds.ToString();
    }
}
```

#### 17.2.5.5 两种注册方式

**1. 特性方式（Attribute）**

```csharp
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method)]
public class AddHeaderResultFilterAttribute : Attribute, IResultFilter
{
    public void OnResultExecuting(ResultExecutingContext context)
    {
        context.HttpContext.Response.Headers["X-Filter"] = "attribute";
    }
    public void OnResultExecuted(ResultExecutedContext context) { }
}

// 使用
[AddHeaderResultFilter]
public IActionResult Index() => View();
```

**2. 全局 / DI 注册**

```csharp
// Program.cs (.NET 6+)
builder.Services.AddControllers(options =>
{
    options.Filters.Add<TimingResultFilter>();      // 按类型（走 DI）
    // options.Filters.Add(new TimingResultFilter()); // 按实例
});

// 或只对某控制器/动作应用
[ServiceFilter(typeof(TimingResultFilter))]
public IActionResult Index() => View();

// 需在 DI 中注册
builder.Services.AddScoped<TimingResultFilter>();
```

> 注意：**特性方式**通过 `new` 创建，无法构造注入依赖；若特性需要 DI 服务，用 `[ServiceFilter]` 或 `[TypeFilter]`。

#### 17.2.5.6 Result 过滤器 vs Action 过滤器

| 对比项 | Action Filter | Result Filter |
|--------|---------------|---------------|
| 执行时机 | Action 方法执行前后 | 结果执行前后 |
| 能否短路 Action | 能（设置 `context.Result`） | 不能阻止 Action 执行 |
| 能否替换结果 | — | 能（在 `OnResultExecuting` 修改 `context.Result`） |
| 典型用途 | 参数校验、日志、缓存 | 结果包装、响应头、序列化干预 |

#### 17.2.5.7 常见用途

1. **统一响应包装**：在 `OnResultExecuting` 中把 `ObjectResult` 包装成统一 `ApiResponse<T>`。
2. **添加响应头**：如耗时、请求 ID、缓存控制。
3. **结果执行计时/日志**。
4. **对特定结果类型干预**：判断 `context.Result is ObjectResult`、`ViewResult` 等。

**统一响应包装示例：**

```csharp
public class WrapResponseFilter : IResultFilter
{
    public void OnResultExecuting(ResultExecutingContext context)
    {
        if (context.Result is ObjectResult obj && obj.Value is not ApiResponse)
        {
            context.Result = new ObjectResult(
                new ApiResponse { Code = 0, Data = obj.Value })
            {
                StatusCode = obj.StatusCode ?? 200
            };
        }
    }
    public void OnResultExecuted(ResultExecutedContext context) { }
}
```

#### 17.2.5.8 注意事项

- **顺序**：结果过滤器按注册/特性顺序执行 `OnResultExecuting` 是"由外到内"，`OnResultExecuted` 是"由内到外"（类似洋葱模型）。
- **短路**：在 `OnResultExecuting` 中设置 `context.Result` 会替换原结果，但不会跳过"结果执行"这一步。
- **异常**：结果执行阶段（如视图渲染）抛出的异常会进入 `ResultExecutedContext.Exception`，若设置 `context.ExceptionHandled = true` 则视为已处理。
- **MVC 与 Minimal API**：结果过滤器属于 MVC 管道（Controller/Action），Minimal API 使用 `IEndpointFilter`，机制不同。
- 若只需读取结果、无需环绕执行，优先用 `IResultFilter`；需要精确包裹前后逻辑或异步操作，用 `IAsyncResultFilter`。

## 17.3 过滤器参数

在将过滤器应用或附加到操作方法时，可选地你可以向该过滤器提供参数值，这些值由该过滤器的构造函数接收。

![2026-12-01-22-20-32](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-01-22-20-32.png)

### 17.3.1 定义带参数操作过滤器

```csharp
using Microsoft.AspNetCore.Mvc.Filters;

namespace CRUDExample.Filters.ActionFilters
{
    public class ResponseHeaderActionFilter : IActionFilter
    {
        private readonly ILogger<ResponseHeaderActionFilter> _logger;
        private readonly string _Key;
        private readonly string _Value;
        public ResponseHeaderActionFilter(ILogger<ResponseHeaderActionFilter> logger, string key, string value)
        {
            _logger = logger;
            _Key = key;
            _Value = value;
        }
        public void OnActionExecuted(ActionExecutedContext context)
        {
            _logger.LogInformation("{FilterName}.{MethodName} method.", nameof(ResponseHeaderActionFilter), nameof(IActionFilter.OnActionExecuted));
            // Add the response header to the HTTP response
            context.HttpContext.Response.Headers[_Key] = _Value;
        }

        public void OnActionExecuting(ActionExecutingContext context)
        {
            _logger.LogInformation("{FilterName}.{MethodName} method.", nameof(ResponseHeaderActionFilter), nameof(IActionFilter.OnActionExecuting));
        }
    }
}
```

### 17.3.2 应用带参数操作过滤器

```csharp
[Route("index")]
[Route("/")]
[TypeFilter(typeof(PersonsListActionFilter))]
[TypeFilter(typeof(ResponseHeaderActionFilter), Arguments = new object[] { "X-Powered-By", "ASP.NET Core" })]
public async Task<IActionResult> Index(string searchBy, string? searchString, string sortBy = nameof(PersonResponse.PersonName), SortOrderOptions sortOrder = SortOrderOptions.ASC)
{
    _logger.LogInformation("Index action method of PersonsController invoked");
    _logger.LogDebug("SearchBy: {searchBy}, SearchString: {searchString}, SortBy: {sortBy}, SortOrder: {sortOrder}", searchBy, searchString, sortBy, sortOrder);

    List<PersonResponse> persons = await _personsService.GetFilteredPersons(searchBy, searchString);

    //Sort
    List<PersonResponse> sortedPersons = await _personsService.GetSortedPersons(persons, sortBy, sortOrder);
    return View(sortedPersons); //Views/Persons/Index.cshtml
}
```

## 17.4 注册过滤器

在 ASP.NET Core 10 中，过滤器的注册方式主要通过`特性（Attribute）`和`全局配置`两种途径来实现不同级别的控制。

![2026-12-04-09-13-50](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-04-09-13-50.png)

在ASP.NET Core 中，过滤器可以应用于三种作用域，即：方法级别、控制器级别和全局级别。

### 17.4.1 全局级别

全局过滤器应用于应用程序中的所有控制器和操作。你需要在 Program.cs 中通过 MvcOptions.Filters 集合进行注册。

![2026-12-04-09-19-50](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-04-09-19-50.png)

注册方式：

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews(options =>
{
    // 方式一：按类型注册（推荐，支持依赖注入）
    options.Filters.Add<GlobalSampleActionFilter>();
    
    // 方式二：按实例注册（该实例将被所有请求复用）
    // options.Filters.Add(new GlobalSampleActionFilter());
    
    // 方式三：指定执行顺序（Order 值越小越先执行）
    // options.Filters.Add<GlobalSampleActionFilter>(int.MinValue);
});
```

你还可以在添加时指定 Order 属性来控制执行顺序，例如 options.Filters.Add<GlobalSampleActionFilter>(int.MinValue); 可以让该全局过滤器优先执行。

### 17.4.2 控制器级别

将过滤器作为特性（Attribute）直接标注在控制器类上，该过滤器将作用于该控制器下的所有操作方法。

```csharp
// 直接使用特性（适用于不依赖 DI 的简单过滤器）
[SampleActionFilter]
public class HomeController : Controller
{
    // 该控制器下的所有 Action 都会应用此过滤器
}

// 或者通过 ServiceFilter 从 DI 容器中解析（适用于需要注入服务的过滤器）
[ServiceFilter(typeof(LogActionFilter))]
public class HomeController : Controller
{
}
```

需要注意的是，控制器级别过滤器的 Order 属性默认被设置为 int.MinValue，这通常意味着它们会在方法级过滤器之前运行，且无法被配置为在方法级过滤器之后运行。


### 17.4.3 方法级别（Action 级别）

将过滤器特性标注在具体的 Action 方法上，仅对该方法生效。注意，此方式不适用于 Razor Pages 的处理程序方法。对于 Razor Pages，过滤器特性只能应用在 Page Model 上，不能应用在处理方法（Handler Methods）上。

```csharp
public class HomeController : Controller
{
    // 直接应用特性
    [SampleActionFilter]
    public IActionResult Index()
    {
        return View();
    }

    // 或通过 TypeFilter 创建（可传递构造参数）
    [TypeFilter(typeof(CustomFilter), Arguments = new object[] { "param" })]
    public IActionResult Privacy()
    {
        return View();
    }
}
```

**补充说明：执行顺序与依赖注入**

**默认执行顺序：** 当多个作用域的过滤器同时存在时，默认的执行顺序是“全局 → 控制器 → 方法”。由于过滤器是嵌套执行的，“后置”逻辑（如 OnActionExecuted）的执行顺序则完全相反。

**关于依赖注入：** 直接在控制器或方法上以特性形式使用的过滤器，无法通过构造函数注入依赖项。如果你的过滤器需要依赖注入，应使用 [ServiceFilter] 或 [TypeFilter] 特性，或者将其注册为全局过滤器（通过类型注册）。


## 17.5 过滤器执行顺序控制

### 17.5.1 控制器默认执行顺序

- 全局 → 控制器 → Action（作用域从外到内）

![2026-12-04-09-35-11](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-04-09-35-11.png)

### 17.5.2 通过TypeFilterAttribute特性的Order属性设置顺序

**同类型过滤器可通过 `Order` 属性排序（值越小越先执行）：**

```csharp
[ServiceFilter(typeof(FilterA), Order = 1)]
[ServiceFilter(typeof(FilterB), Order = 2)]
```

![2026-12-04-12-43-10](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-04-12-43-10.png)

![2026-12-04-12-43-45](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-04-12-43-45.png)

**示例：**

- 通过Order属性设置全局过滤器的执行顺序

```csharp
builder.Services.AddControllersWithViews(options =>
{
    // Add global action filter for response headers
    options.Filters.Add(new TypeFilterAttribute(typeof(ResponseHeaderActionFilter))
    {
        Arguments = new object[] { "My-Key-From-Global", "My-Value-From-Global" },
        //通过Order属性设置全局过滤器的执行顺序
        Order = 0 
    });
});
```

- 过Order属性设置方法级别过滤器的执行顺序

```csharp
[Route("index")]
[Route("/")]
[TypeFilter(typeof(PersonsListActionFilter))]
//通过Order属性设置方法级别过滤器的执行顺序
[TypeFilter(typeof(ResponseHeaderActionFilter), Arguments = new object[] { "My-Key-From-Action", "My-Value-From-Action" }, Order = 1)] 
public async Task<IActionResult> Index(string searchBy, string? searchString, string sortBy = nameof(PersonResponse.PersonName), SortOrderOptions sortOrder = SortOrderOptions.ASC)
{
    ...
}
```

- 通过Order属性设置控制器级别过滤器的执行顺序

```csharp
[Route("[controller]")]
//通过Order属性设置控制器级别过滤器的执行顺序
[TypeFilter(typeof(ResponseHeaderActionFilter), Arguments = new object[] { "My-Key-From-Controller", "My-Value-From-Controller" }, Order = 2)]
public class PersonsController : Controller
{
    ...
}
```

### 17.5.3 通过实现IOrderedFilter接口的Order属性来自定义控制器顺序

**需求**

![2026-12-04-13-18-23](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-04-13-18-23.png)

**原理**

![2026-12-04-13-18-49](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-04-13-18-49.png)

**实现**

- 过滤器ResponseHeaderActionFilter实现IOrderedFilter接口的Order属性来设置顺序

```csharp

public class ResponseHeaderActionFilter : IActionFilter,IOrderedFilter
{
    private readonly ILogger<ResponseHeaderActionFilter> _logger;
    private readonly string _Key;
    private readonly string _Value;

    public int Order { get; set; }

    public ResponseHeaderActionFilter(ILogger<ResponseHeaderActionFilter> logger, string key, string value, int order)
    {
        _logger = logger;
        _Key = key;
        _Value = value;
        Order = order;
    }

    public void OnActionExecuted(ActionExecutedContext context)
    {
        _logger.LogInformation("{FilterName}.{MethodName} method.", nameof(ResponseHeaderActionFilter), nameof(IActionFilter.OnActionExecuted));
        // Add the response header to the HTTP response
        context.HttpContext.Response.Headers[_Key] = _Value;
    }

    public void OnActionExecuting(ActionExecutingContext context)
    {
        _logger.LogInformation("{FilterName}.{MethodName} method.", nameof(ResponseHeaderActionFilter), nameof(IActionFilter.OnActionExecuting));
    }
}

```

- 过滤器PersonsListActionFilter使用TypeFilterAttribute特性的内置Order属性来设置顺序

```csharp

public class PersonsListActionFilter : IActionFilter
{
    private readonly ILogger<PersonsListActionFilter> _logger;
    public PersonsListActionFilter(ILogger<PersonsListActionFilter> logger)
    {
        _logger = logger;
    }
    void IActionFilter.OnActionExecuted(ActionExecutedContext context)
    {
        _logger.LogInformation("{FilterName}.{MethodName} method.", nameof(PersonsListActionFilter), nameof(IActionFilter.OnActionExecuted));
    }

    void IActionFilter.OnActionExecuting(ActionExecutingContext context)
    {
        _logger.LogInformation("{FilterName}.{MethodName} method.", nameof(PersonsListActionFilter), nameof(IActionFilter.OnActionExecuting));
    }
}

```

**应用**

- Method Filter Order = 1 and Another Method Filter = 4

```csharp
[Route("index")]
[Route("/")]
[TypeFilter(typeof(PersonsListActionFilter), Order = 4)] // Method Filter 4
[TypeFilter(typeof(ResponseHeaderActionFilter), Arguments = new object[] { "My-Key-From-Action", "My-Value-From-Action", 1 }, Order = 1)] // Method Filter 1
public async Task<IActionResult> Index(string searchBy, string? searchString, string sortBy = nameof(PersonResponse.PersonName), SortOrderOptions sortOrder = SortOrderOptions.ASC)
{
    ...
}
```

- Global Filter = 2

```csharp
builder.Services.AddControllersWithViews(options =>
{
    // Add global action filter for response headers
    var filter = new ResponseHeaderActionFilter(
        NullLogger<ResponseHeaderActionFilter>.Instance,
        "My-Key-From-Global",
        "My-Value-From-Global",
        2
    );
    options.Filters.Add(filter);
});
```

- Controller Filter = 3

```csharp
[Route("[controller]")]
[TypeFilter(typeof(ResponseHeaderActionFilter), Arguments = new object[] { "My-Key-From-Controller", "My-Value-From-Controller", 3 }, Order = 3)] // Contrller Filter
public class PersonsController : Controller
{
    ...
}
```

注意：过滤器实现IOrderedFilter接口并在实际应用过滤器的地方通过构造函数设置了Order属性后，仍然需要设置TypeFilterAttribute的内置Order属性，如此所有过滤器的自定义顺序才能生效。

原因在于通过 TypeFilterAttribute 注册的是一个过滤器工厂。MVC 排序时读取的是这个工厂属性上的 Order，而不是工厂之后创建出的 ResponseHeaderActionFilter 实例的 Order。所以构造函数里 Order = order 虽然设置成功，却没有参与此处的过滤器排序；工厂属性的 Order 都是默认值 0 时，就会按作用域顺序执行：全局 → 控制器 → Action。
要让自定义顺序生效，应把 Order 设在 TypeFilterAttribute 上。

排序会优先比较 Order，再比较作用域。因此这里 Order 分别为 1、2、3 时，OnActionExecuting 的顺序是 Action → 全局 → 控制器；OnActionExecuted 则反向执行。


## 17.6 异步过滤器

ASP.NET Core 中的异步过滤器通过实现以 `IAsync` 开头的接口，并重写返回 `Task` 的 `On-Stage-ExecutionAsync` 方法来实现。它的核心机制是通过 `await next()` 调用管道中的后续逻辑（如操作方法），从而在异步操作前后执行自定义代码，避免阻塞线程。

### 17.6.1 核心接口与实现模式

异步过滤器主要对应以下几种接口，它们分别作用于管道的不同阶段：

| 过滤器类型 | 异步接口 | 关键方法 | 执行时机 |
| :--- | :--- | :--- | :--- |
| **操作过滤器** | `IAsyncActionFilter` | `OnActionExecutionAsync` | 围绕操作方法的执行 |
| **结果过滤器** | `IAsyncResultFilter` | `OnResultExecutionAsync` | 围绕操作结果的执行 |
| **资源过滤器** | `IAsyncResourceFilter` | `OnResourceExecutionAsync` | 围绕整个管道（模型绑定之后） |
| **异常过滤器** | `IAsyncExceptionFilter` | `OnExceptionAsync` | 处理未处理的异常 |
| **授权过滤器** | `IAsyncAuthorizationFilter` | `OnAuthorizationAsync` | 管道早期，用于授权 |

最常用的是操作过滤器，其典型实现如下：

![2026-12-04-22-27-35](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-04-22-27-35.png)

```csharp
public class MyAsyncFilter : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(
        ActionExecutingContext context, ActionExecutionDelegate next)
    {
        // 前逻辑
        var result = await next(); // 调用下一个过滤器/ Action
        // 后逻辑
        if (result.Exception != null && !result.ExceptionHandled)
        {
            // 处理异常
        }
    }
}
```

关键点：`await next()` 是分界点，之前是"执行前"，之后是"执行后"。**短路** = 不调用 `next()` 并设置 `context.Result`。

### 17.6.2 关键使用规则

1.  **同步与异步互斥**：如果在一个类中同时实现了同步接口（如 `IActionFilter`）和异步接口（如 `IAsyncActionFilter`），**运行时只会调用异步版本**。因此，只需实现其中一种即可。
2.  **短路操作**：若要在操作过滤器中阻止操作方法的执行，可以直接设置 `context.Result` 为一个结果实例，并且**不要调用 `next()`**。对于结果过滤器，则是设置 `context.Cancel = true` 且不调用 `next`。
3.  **生命周期陷阱**：全局注册的过滤器（如 `Add<T>()`）默认是单例的。如果过滤器依赖了 Scoped 服务（如 DbContext），**不要通过构造函数注入**，因为单例过滤器会捕获并错误地重用第一个请求的服务实例。正确的做法是使用 `ServiceFilter` 或在方法内部通过 `context.HttpContext.RequestServices` 来解析 Scoped 服务。

### 17.6.3 执行顺序

当存在多个同类型的过滤器时，默认执行顺序由**作用域**决定：**全局 → 控制器 → 操作方法**。由于过滤器是“环绕”执行的，因此 `await next()` 之前的代码按此顺序执行，而之后的代码按**相反顺序**执行。

如果需要精确控制顺序，可以实现 `IOrderedFilter` 接口，其 `Order` 属性的优先级高于作用域。例如，将 `Order` 设为 `int.MinValue` 可以使过滤器最先执行其前置逻辑。

## 17.7 短路的影响

### 17.7.1 常见过滤器的短路

![2026-12-06-22-59-55](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-22-59-55.png)

![2026-12-06-23-00-03](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-23-00-03.png)

![2026-12-06-23-00-13](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-23-00-13.png)

![2026-12-06-23-00-21](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-23-00-21.png)

![2026-12-06-23-00-31](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-23-00-31.png)

![2026-12-06-23-00-43](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-23-00-43.png)

![2026-12-06-23-00-51](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-23-00-51.png)

![2026-12-06-23-01-01](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-06-23-01-01.png)

### 17.7.2 操作过滤器的短路机制

Action Filter 的**短路**是指：在过滤器管道中提前终止请求处理，跳过后续的过滤器以及 Action 方法本身的执行。这是 Action Filter 一个非常重要的能力。

![2026-12-05-22-42-56](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-05-22-42-56.png)

![2026-12-05-22-43-05](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-05-22-43-05.png)

#### 17.7.2.1 操作过滤器实现短路的核心方式

短路的关键在于：**在 `OnActionExecuting`（或异步版本 `OnActionExecutionAsync`）中给 `context.Result` 赋值**。

一旦 `context.Result` 被设置为非 null 值，MVC 框架就会认为过滤器已经生成了响应，从而：

- 不再执行后续的 Action Filter
- **不再执行目标 Action 方法**
- 直接进入结果处理阶段（执行 Result Filter、格式化输出等）

```csharp
public class ShortCircuitFilter : IActionFilter
{
    public void OnActionExecuting(ActionExecutingContext context)
    {
        // 满足某条件时短路
        if (!context.HttpContext.Request.Headers.ContainsKey("X-Api-Key"))
        {
            context.Result = new UnauthorizedResult();  // 关键：赋值 Result
            return; // 提前返回
        }
    }

    public void OnActionExecuted(ActionExecutedContext context)
    {
        // 短路后，OnActionExecuted 仍会被调用（因为过滤器本身已进入管道）
    }
}
```

#### 17.7.2.2 同步与异步写法

**异步接口** `IAsyncActionFilter` 中同样通过赋值 `context.Result` 短路：

```csharp
public class AsyncShortCircuitFilter : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(
        ActionExecutingContext context, ActionExecutionDelegate next)
    {
        if (/* 校验失败 */)
        {
            context.Result = new BadRequestObjectResult("参数校验失败");
            return; // 不调用 next()，实现短路
        }

        await next(); // 只有调用 next() 才会继续执行后续管道和 Action
    }
}
```

> 注意：`IAsyncActionFilter` 中**不调用 `next()`** 本身就是一种短路；而同步的 `IActionFilter` 则依赖 `context.Result` 赋值来短路。两者语义略有差异，但效果一致。

#### 17.7.2.3 关键细节与易错点

1. **`OnActionExecuted` 仍会执行**
   短路只跳过 Action 方法及**后续**过滤器，但**当前过滤器自身的 `OnActionExecuted` 依然会被调用**。因此不要在 `OnActionExecuted` 里假设 Action 一定执行过。

2. **只能短路 Action 及其后的过滤器**
   Action Filter 无法短路**授权过滤器（Authorization Filter）** 和**资源过滤器（Resource Filter）**，因为它们在管道中位于 Action Filter 之前。若要更早短路，应使用 Resource Filter 或 Authorization Filter。

3. **短路后 `ActionExecutedContext.Result` 的传递**
   短路设置的 `context.Result` 会作为 `ActionExecutedContext.Result` 传入后续的 Result Filter，最终由结果执行器渲染响应。

4. **异常过滤器不受影响**
   短路是"正常"流程，不触发异常；若需要走异常处理，应 `throw` 而非赋值 Result。

#### 17.7.2.4 短路的典型应用场景

- **参数/模型校验失败**：直接返回 `400 BadRequest`
- **权限/身份预检**：返回 `401` / `403`
- **缓存命中**：直接返回缓存结果，跳过 Action 执行
- **限流/熔断**：返回 `429 Too Many Requests`
- **特性开关（Feature Flag）关闭**：返回维护提示

#### 17.7.2.5 操作过滤器短路小结

| 要点 | 说明 |
|------|------|
| 短路手段 | 设置 `context.Result`（同步）/ 不调用 `next()`（异步） |
| 短路范围 | 跳过 Action 方法 + 后续 Action/Result Filter 的"执行前"逻辑 |
| `OnActionExecuted` | 仍会执行，需注意 |
| 无法短路 | Authorization / Resource Filter（在其之前） |

掌握"给 `context.Result` 赋值即短路"这一核心规则，就能灵活控制请求管道。

## 17.8 IAlwaysRunResultFilter

`IAlwaysRunResultFilter` 是 ASP.NET Core MVC 中一个特殊的结果过滤器接口。它的核心作用是确保**无论请求处理过程中是否发生了管道短路或异常处理，其逻辑都会被执行**。

![2026-12-07-00-36-56](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-07-00-36-56.png)

![2026-12-07-00-37-15](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-07-00-37-15.png)

![2026-12-07-00-37-43](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-07-00-37-43.png)

![2026-12-07-00-38-00](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-07-00-38-00.png)

![2026-12-07-00-38-17](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-07-00-38-17.png)

#### 17.8.1 核心作用：与普通结果过滤器的区别

![2026-12-07-00-38-45](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-07-00-38-45.png)

要理解它，需要先看普通结果过滤器（`IResultFilter`）的局限。通常情况下，`IResultFilter` 仅在操作方法（或操作过滤器）**成功**执行并产生结果后运行。如果发生以下情况，普通结果过滤器会被**跳过**：
*   授权过滤器或资源过滤器决定短路管道（例如，未授权直接返回挑战结果）。
*   异常过滤器通过生成一个操作结果（如错误页或 JSON 错误）来处理了异常。

`IAlwaysRunResultFilter` 正是为了解决这一局限而设计的。它声明了一个**始终会针对所有操作结果运行**的 `IResultFilter` 实现。这意味着，即使请求是被授权过滤器拒绝（返回 401/403），或是由异常过滤器生成了错误响应，注册的 `IAlwaysRunResultFilter` 依然会执行。

#### 17.8.2 典型应用场景

基于“始终运行”的特性，它非常适合处理一些需要全局统一、且不能因异常或短路而遗漏的逻辑：

1.  **全局响应头注入**：确保在所有响应（包括错误响应和未授权响应）中都添加如 `X-Request-ID` 等追踪头。如果使用普通中间件，在异常处理流程中响应对象可能被替换，导致头信息丢失，而该过滤器作为 MVC 管道的一部分，能更可靠地执行。
2.  **统一自定义错误格式**：拦截由授权失败（`ChallengeResult`/`ForbidResult`）或内容协商失败（415）产生的默认空响应或状态码，将其替换为结构化的 JSON 错误信息，方便前端统一处理。
3.  **修改特定状态码的响应体**：例如，当检测到结果是 `415 Unsupported Media Type` 时，可以将其改写为带有说明信息的 `422 Unprocessable Entity` 或自定义对象。

#### 17.8.3 实现与注册

该接口继承自 `IResultFilter`，因此需要实现 `OnResultExecuting` 和 `OnResultExecuted` 两个方法。通常你只需要关注 `OnResultExecuting` 来修改或替换 `context.Result`。

![2026-12-07-00-39-08](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-07-00-39-08.png)

**注册方式**：通常在 `Program.cs` 或 `Startup.cs` 中全局注册。
```csharp
builder.Services.AddControllers(options =>
{
    options.Filters.Add<YourAlwaysRunFilter>();
});
```

#### 17.8.4 异步版本

如果你需要执行异步操作（如异步写日志、异步修改响应），应使用其对应的异步接口 **`IAsyncAlwaysRunResultFilter`**，它提供了 `OnResultExecutionAsync` 方法，用法与 `IAsyncResultFilter` 类似。

![2026-12-07-00-39-28](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-07-00-39-28.png)


## 17.9 过滤器覆盖 Filter Overrides

假设我们在控制器级别或全局级别应用了过滤器，但我们希望跳过特定操作方法的过滤器执行（比如说，在控制器中有两个操作1和2，但我们不希望对操作2执行该过滤器），这个概念被称为过滤器覆盖。

![2026-12-08-14-15-09](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-08-14-15-09.png)

坦白说，在ASP.NET Core中没有直接实现此功能的特性。但有一个可能的变通方法：在过滤器中编写自己的IF语句来识别是否为该过滤器应用了特定Attribute（称为跳过过滤器特性，如SkipFilterAttribute），如果该Attribute应用于操作方法，那么我们就从此方法返回，代码的剩余部分将被跳过。基本上，我们的目标是【跳过应用在特定操作方法上的过滤器的执行】

![2026-12-08-14-15-22](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-08-14-15-22.png)

**示例**

- 控制器级别应用了PersonAlwaysRunResultFilter过滤器

```csharp
[TypeFilter(typeof(PersonAlwaysRunResultFilter))]
public class PersonsController : Controller
{
    [Route("/")]
    [SkipFilter]
    public async Task<IActionResult> Index(string searchBy, string? searchString, string sortBy = nameof(PersonResponse.PersonName), SortOrderOptions sortOrder = SortOrderOptions.ASC)
    {
        ...
    }
}
```

- 定义跳过过滤器

```csharp

public class SkipFilter : Attribute, IFilterMetadata
{
}

```

- 在其他过滤器中判断操作方法是否应用了SkipFilter

```csharp

public class PersonAlwaysRunResultFilter : IAlwaysRunResultFilter
{
    public void OnResultExecuted(ResultExecutedContext context){}

    public void OnResultExecuting(ResultExecutingContext context)
    {
        if (context.Filters.OfType<SkipFilter>().Any())
        {
            return;
        }
    }
}

```

## 17.10 服务过滤器 ServiceFilter

在 ASP.NET Core 中有两个Attribute可用于将过滤器应用于特定操作方法或控制器，分别是`ServiceFilter` 和 `TypeFilter`。

![2026-12-08-15-23-18](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-08-15-23-18.png)

`ServiceFilter` 和 `TypeFilter` 的核心区别在于**过滤器实例的创建方式**：`ServiceFilter` 严格从依赖注入（DI）容器中获取已注册的实例，而 `TypeFilter` 则通过 `ObjectFactory` 动态实例化类型，无需预先注册。

### 17.10.1 核心差异对比

![2026-12-08-15-23-29](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-08-15-23-29.png)

![2026-12-08-15-23-39](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-08-15-23-39.png)

*   **依赖注册要求**：`ServiceFilter` **必须**在 `Program.cs` 中注册过滤器类型，否则会抛出异常；`TypeFilter` **不需要**注册过滤器本身，但其构造函数依赖的服务仍需在 DI 中可用。
*   **实例化来源**：`ServiceFilter` 直接从 DI 容器解析，受注册时指定的生命周期（如 Scoped、Singleton）管理；`TypeFilter` 使用 `Microsoft.Extensions.DependencyInjection.ObjectFactory` 来创建实例，不走容器的常规解析流程。
*   **构造函数传参**：`ServiceFilter` 不支持在特性上直接传递自定义参数；`TypeFilter` 支持通过 `Arguments` 属性将额外的参数传递给过滤器的构造函数。
*   **生命周期控制**：`ServiceFilter` 可以精确控制（如注册为单例）；`TypeFilter` 创建的实例生命周期不受 DI 容器严格控制，通常为每次请求创建新实例。

### 17.10.2 选型建议

*   **优先使用 `ServiceFilter`**：当你希望过滤器完全纳入 DI 生命周期管理（例如过滤器本身依赖了 Scoped 服务，或希望复用单例实例）时，这是更规范的做法。
*   **考虑使用 `TypeFilter`**：当你需要向过滤器传递运行时参数，或者不想为了使用过滤器而在 DI 中增加额外的注册代码时，`TypeFilter` 更为灵活。


## 17.11 过滤器特性类 Filter Attribute Classes

> 所有过滤器接口，如IActionFilter或IAsyncActionFilter以及其他所有过滤器接口，都共同实现一个接口：IFilterMetadata，只有这样，它们才被视为过滤器接口。在内部，要使过滤器类作为过滤器工作，需要IFilterMetadata，因为在内部调用之前，你的过滤器类会被类型转换为IFilterMetadata。

**实现过滤器接口IActionFilter与继承自过滤器特性类ActionFilterAttribute之间的区别**

在 ASP.NET Core 中，实现过滤器接口（如 `IActionFilter`）与继承过滤器特性类（如 `ActionFilterAttribute`）的核心区别在于**过滤器元数据的发现方式与注册机制**，这直接影响过滤器能否被框架自动识别以及如何应用。

![2026-12-08-20-49-30](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-08-20-49-30.png)

![2026-12-08-20-49-50](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-08-20-49-50.png)

![2026-12-08-20-50-27](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-08-20-50-27.png)

![2026-12-08-20-51-11](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-08-20-51-11.png)

![2026-12-08-20-52-05](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-08-20-52-05.png)

### 17.11.1 核心差异对比

| 维度 | 实现过滤器接口 | 继承过滤器特性类 |
| :--- | :--- | :--- |
| **本质** | 纯接口实现，类本身不是特性 | 类继承自 `Attribute`（如 `ActionFilterAttribute`），本身是特性 |
| **应用方式** | 不能直接标注在控制器/Action 上，需通过 `ServiceFilter`、`TypeFilter` 或全局 `AddMvc`/`AddControllers` 的 `Filters` 集合注册 | 可直接以 `[MyFilter]` 形式标注在控制器或 Action 上 |
| **DI 支持** | 天然适合 DI：注册到容器后，构造函数可注入任意服务 | 传统特性方式实例化时**不经过 DI 容器**，构造函数注入的服务不会被解析（除非配合 `ServiceFilter`/`TypeFilter`） |
| **发现机制** | 框架通过全局过滤器集合或 `IFilterProvider` 发现 | 框架通过 `Attribute` 反射扫描控制器/Action 上的特性自动发现 |
| **实例创建** | 由 DI 容器或 `TypeFilter` 的 `ObjectFactory` 创建 | 默认由框架通过反射 `Activator.CreateInstance` 创建（无参构造） |
| **参数传递** | 构造函数参数由 DI 或 `TypeFilter.Arguments` 提供 | 特性语法天然支持在标注时传递构造参数（如 `[MyFilter("arg")]`） |
| **生命周期** | 可通过 DI 注册精确控制（Scoped/Singleton/Transient） | 默认每次请求由框架创建，生命周期不受 DI 管理 |
| **适用场景** | 需要依赖注入、需要精确控制生命周期、全局过滤器 | 简单无依赖的过滤器、需要以特性形式标注在特定控制器/Action 上 |

### 17.11.2 关键点解析

1. **DI 注入是最大分水岭**
   - 实现接口的过滤器类，若通过 `ServiceFilter` 使用或注册为全局过滤器，构造函数可正常注入服务。
   - 继承 `ActionFilterAttribute` 的类，若直接以 `[MyFilter]` 标注，框架用 `Activator.CreateInstance` 创建实例，**构造函数注入的服务不会被解析**。若需 DI，仍需配合 `ServiceFilter(typeof(MyFilter))` 或 `TypeFilter` 使用。

2. **特性类也可实现接口**
   - `ActionFilterAttribute` 本身已实现了 `IActionFilter`、`IResultFilter` 等接口。继承它等于同时获得"特性"身份和接口实现，但**直接标注时仍不走 DI**。

3. **全局过滤器注册**
   - 实现接口的类可通过 `options.Filters.Add<MyFilter>()` 或 `options.Filters.Add(new MyFilter(...))` 注册为全局过滤器，此时走 DI 解析（`Add<T>` 形式）。
   - 特性类也可全局注册，但同样建议用 `Add<T>` 形式以走 DI。

4. **执行顺序**
   - 两者在过滤器管道中的执行顺序由 `Order` 属性决定，与实现方式无关。特性类可通过 `[MyFilter(Order = 1)]` 设置，接口实现类需在类中定义 `Order` 属性或通过注册时指定。

### 17.11.3 选型建议

- **需要依赖注入或精确控制生命周期** → 实现接口，配合 `ServiceFilter` 或全局 `Add<T>` 注册。
- **简单、无依赖、需标注在特定 Action 上** → 继承 `ActionFilterAttribute`，直接 `[MyFilter]` 使用。
- **既要特性标注又要 DI** → 继承 `ActionFilterAttribute` 但用 `[ServiceFilter(typeof(MyFilter))]` 标注，或实现接口后用 `[TypeFilter(typeof(MyFilter))]`。

## 17.12 过滤器工厂 IFilterFactory

`ActionFilterAttribute` 和 `IFilterFactory` 的本质区别在于：前者是一个**具体的过滤器基类**，用于直接编写过滤逻辑；后者是一个**工厂接口**，用于解决过滤器在需要依赖注入（DI）时的实例创建问题。

![2026-12-08-23-24-33](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-08-23-24-33.png)

### 17.12.1 核心差异对比

**定位与角色**
*   **ActionFilterAttribute**：抽象基类。继承它并重写方法，即可直接实现一个动作过滤器。它本身也是特性（Attribute），可直接标注在控制器或 Action 上。
*   **IFilterFactory**：工厂接口。它不执行过滤逻辑，而是负责在运行时创建真正的过滤器实例。`TypeFilterAttribute` 和 `ServiceFilterAttribute` 都是它的内置实现。

**依赖注入 (DI) 支持**
*   **ActionFilterAttribute**：**直接标注时不支持构造函数注入**。框架通过反射创建实例，无法解析构造函数中的 DI 服务。若需 DI，必须配合 `[ServiceFilter]` 或 `[TypeFilter]` 使用。
*   **IFilterFactory**：**天生为 DI 设计**。其 `CreateInstance(IServiceProvider)` 方法接收服务提供程序，允许你从容器中解析依赖或手动创建实例，是实现带 DI 功能的过滤器特性的核心机制。

**参数传递**
*   **ActionFilterAttribute**：支持通过特性语法传递构造参数（如 `[MyFilter("arg")]`），参数值在编译时确定。
*   **IFilterFactory**：同样支持传递参数（例如 `TypeFilterAttribute` 的 `Arguments` 属性），提供了更大的灵活性，允许在创建实例时传递运行时参数。

**复用性控制 (`IsReusable`)**
*   **ActionFilterAttribute**：无此概念。其生命周期由使用方式决定（直接标注时通常每次请求创建）。
*   **IFilterFactory**：通过 `IsReusable` 属性提供复用性“提示”。**仅当**过滤器完全无状态且不依赖 Scoped/Transient 服务时，才应返回 `true`，以允许跨请求复用实例。

### 17.12.2 如何选择

*   **选 `ActionFilterAttribute`**：你的过滤器**没有**构造函数依赖，或者你打算配合 `[ServiceFilter]` / `[TypeFilter]` 来使用它。这是编写简单、直接过滤逻辑最常见的方式。
*   **选 `IFilterFactory`**：你需要创建一个**自定义的特性**，该特性在作为特性使用时（如 `[MyCustomFilter]`），能够自动通过 DI 解析其内部真实过滤器的依赖。它相当于让你能自定义一个“智能”的特性，在幕后帮你完成 DI 组装。

## 17.13 过滤器与中间件

在 ASP.NET Core 中，过滤器与中间件的根本区别在于**所处的层级与上下文**：中间件位于更底层的应用请求管道，处理所有请求；而过滤器是 MVC 框架内部机制，仅在请求被路由到控制器/动作后，在 MVC 管道中运行。

### 17.13.1 核心差异对比

**所属层级与范围**
*   **中间件**：属于 ASP.NET Core 应用基础管道，对**所有**进入应用的 HTTP 请求生效，包括静态文件、API、MVC 页面等。
*   **过滤器**：属于 MVC/Web API 框架内部，仅对**路由到控制器或 Razor Page** 的请求生效。

**上下文感知能力**
*   **中间件**：运行在较低层级，**无法直接访问** MVC 特有的概念，如模型绑定结果、`ActionDescriptor`、`IActionResult` 等。
*   **过滤器**：深度集成于 MVC 管道，可以访问丰富的 MVC 上下文，例如模型状态、动作参数、即将执行的 `IActionResult` 等。

**执行时机**
*   **中间件**：在请求进入路由和端点之前执行，可处理认证、CORS、静态文件等全局性基础逻辑。
*   **过滤器**：在 MVC 选定要执行的 Action **之后**才运行，细分为授权、资源、动作、结果、异常等阶段，可精确介入 Action 执行前后。

**核心用途**
*   **中间件**：处理与业务逻辑无关的**基础设施级**横切关注点，如全局异常处理、HTTPS 重定向、请求日志、静态文件服务。
*   **过滤器**：处理与**具体 Action 业务**相关的横切关注点，如针对特定 Action 的模型验证、结果格式化、业务级授权。

### 17.13.2 选型建议

*   **优先使用中间件**：当你需要处理的功能**不依赖 MVC 上下文**，且需要对应用内所有请求（或大部分请求）生效时。例如：全局的请求计时、CORS 策略、安全头注入。
*   **使用过滤器**：当你需要根据**具体的 Action 或控制器**来决定行为，或者需要访问模型绑定后的数据、修改即将返回的 `IActionResult` 时。例如：验证特定 Action 的输入模型、为特定 API 响应添加自定义头。

# 第18章 异常处理 Exception

## 18.1 异常处理中间件 Exception Handling Middleware

![2026-12-12-21-42-30](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-12-21-42-30.png)

![2026-12-12-21-42-40](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-12-21-42-40.png)

在 ASP.NET Core 中，异常处理中间件相比异常过滤器，**最核心的优势在于捕获范围更广、层次更深**。微软官方文档也明确建议，大多数情况下优先使用异常处理中间件，仅在需要针对特定 MVC 操作进行差异化处理时才考虑过滤器。

### 18.1.1 捕获范围：全局管道 vs. 仅 MVC 内部

这是两者最本质的区别。

*   **异常处理中间件**：位于 HTTP 请求管道中，能够捕获**整个请求生命周期**内发生的异常。这包括中间件自身、路由、模型绑定、控制器/Action、视图渲染，甚至静态文件处理或依赖注入（DI）解析阶段抛出的异常。它不局限于 MVC 框架。
*   **异常过滤器**：属于 MVC/Razor Pages 框架的一部分。它只能捕获在执行**控制器操作（Action）或其他 MVC 过滤器**时发生的异常。对于进入 MVC 管道之前（如中间件或 DI 解析阶段）或离开 MVC 管道之后发生的异常，它无能为力。

### 18.1.2 处理时机与灵活性：更早介入，控制力更强

中间件在管道中注册的位置决定了它能更早地“兜底”。

*   **中间件**：你可以将其配置在管道的最外层（靠前），从而确保任何后续组件抛出的异常都能被它捕获。这提供了更强的控制力，例如可以在异常发生时统一记录日志、上报监控或清理资源。
*   **过滤器**：它处于 MVC 框架内部，触发时机相对较晚。虽然它能访问 MVC 特有的上下文（如 ActionDescriptor、ModelState），但这把“双刃剑”也意味着它的作用域被限制在了 MVC 内部。如果过滤器将异常标记为已处理（`ExceptionHandled = true`），更外层的中间件就不会再处理它；反之，如果过滤器未处理，异常会继续向上冒泡，最终仍可能被中间件捕获。

### 18.1.3 官方推荐与适用场景

*   **优先使用中间件**：对于绝大多数 API 或 Web 应用，统一的全局异常处理（如使用内置的 `UseExceptionHandler` 或 .NET 8+ 的 `IExceptionHandler`）是首选方案。它配置简单，能确保无论请求从何处出错，都能返回一致的错误响应格式。
*   **过滤器的“自留地”**：异常过滤器并非无用。当你**确实需要**根据不同的控制器或 Action 采取完全不同的错误处理逻辑时（例如，某个特定的 Action 需要返回完全自定义的、与其他接口不一致的错误结构），过滤器才是合适的选择。

**总结**：如果你追求的是“**一个地方处理所有问题**”的全局健壮性，中间件是更优解；如果你需要的是“**针对 MVC 特定动作的精细化、差异化处理**”，过滤器可以作为补充。

### 18.1.4 自定义异常处理中间件

这是自定义异常处理中间件的传统方案，也是最直接的方式，通过编写一个中间件类，在 InvokeAsync 方法中捕获后续管道抛出的异常，并直接写入响应。

**实现步骤：**

- 编写中间件类：构造函数注入 RequestDelegate 和 ILogger。在 InvokeAsync 中使用 try-catch。

- 注册中间件：在 Program.cs 中调用 app.UseMiddleware<YourMiddleware>()。

**示例代码：**

```csharp
public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;

    public ExceptionHandlingMiddleware(RequestDelegate next, ILogger<ExceptionHandlingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "发生未处理异常");
            context.Response.StatusCode = StatusCodes.Status500InternalServerError;
            context.Response.ContentType = "application/json";
            await context.Response.WriteAsJsonAsync(new { error = "服务器内部错误" });
        }
    }
}
// 注册：app.UseMiddleware<ExceptionHandlingMiddleware>();
```

**避坑提示：**

- 不要将中间件注册为服务：中间件不需要 AddSingleton 或 AddScoped，直接使用 UseMiddleware 即可，否则可能导致依赖注入验证错误。

- 避免重复处理：如果使用了自定义中间件，就不要再同时配置 app.UseExceptionHandler，二者选其一即可。

## 18.2 自定义异常类 Custom Exception Class

![2026-12-12-21-42-57](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-12-21-42-57.png)

![2026-12-12-21-43-07](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-12-21-43-07.png)

在 ASP.NET Core 中自定义异常类，目的是把"业务/领域错误"与"系统错误"区分开，并携带结构化信息（错误码、HTTP 状态码、附加数据等），再由全局异常处理统一转成响应。

### 18.2.1 为什么要自定义异常类

1. 框架内置异常（ArgumentException、InvalidOperationException 等）语义太泛，无法表达业务错误。

2. 需要携带错误码、HTTP 状态码、字段级错误、本地化消息等结构化信息。

3. 便于在全局中间件中分类处理：业务异常返回 4xx，系统异常返回 5xx 并记录完整日志。

### 18.2.2 基础自定义异常类

```csharp
public class AppException : Exception
{
    public string Code { get; }
    public int StatusCode { get; }

    public AppException(string message, string code = "APP_ERROR", int statusCode = 400)
        : base(message)
    {
        Code = code;
        StatusCode = statusCode;
    }

    // 保留内层异常，便于定位根因（InnerException）
    public AppException(string message, Exception innerException,
                        string code = "APP_ERROR", int statusCode = 400)
        : base(message, innerException)
    {
        Code = code;
        StatusCode = statusCode;
    }
}
```

**要点：**

- 继承 Exception，至少提供 message 和 message + innerException 两个构造函数（序列化场景需要）。

- 把 Code、StatusCode 作为只读属性，避免外部篡改。

- 通过 innerException 保留底层原因，日志里用"下钻到根因"记录。

### 18.2.3 派生具体业务异常

按领域细分，便于 catch/when 精确分流：

```csharp
public class NotFoundException : AppException
{
    public NotFoundException(string message, string code = "NOT_FOUND")
        : base(message, code, StatusCodes.Status404NotFound) { }
}

public class ValidationException : AppException
{
    public IDictionary<string, string[]> Errors { get; }

    public ValidationException(IDictionary<string, string[]> errors, string message = "参数校验失败")
        : base(message, "VALIDATION_ERROR", StatusCodes.Status400BadRequest)
    {
        Errors = errors;
    }
}

public class ForbiddenException : AppException
{
    public ForbiddenException(string message, string code = "FORBIDDEN")
        : base(message, code, StatusCodes.Status403Forbidden) { }
}

public class ConflictException : AppException
{
    public ConflictException(string message, string code = "CONFLICT")
        : base(message, code, StatusCodes.Status409Conflict) { }
}
```
如果不想为每种状态码建类，也可以只用一个 AppException + 传入不同 statusCode，按团队规模取舍。

### 18.2.4 在业务代码中抛出

```csharp
public async Task<Order> GetOrderAsync(int id)
{
    var order = await _db.Orders.FindAsync(id);
    if (order is null)
        throw new NotFoundException($"订单 {id} 不存在");
    return order;
}

// 包装底层异常，保留根因
try
{
    await _db.SaveChangesAsync();
}
catch (DbUpdateException ex)
{
    throw new AppException("保存订单失败", ex, "DB_SAVE_FAILED", 500);
}
```

### 18.2.5 自定义异常类小结

- 定义 AppException 基类（带 Code、StatusCode、支持 innerException），再按领域派生 NotFoundException、ValidationException 等。

- 业务代码抛具体异常，包装时保留内层原因。

## 18.3 内置异常处理器 UseExceptionHandler

![2026-12-12-21-43-18](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-12-21-43-18.png)

`UseExceptionHandler()` 是 ASP.NET Core 中用于处理**未处理异常**的中间件。它的核心作用是：捕获请求管道后续环节中抛出的、未被其他代码捕获的异常，记录日志，并引导请求进入一个备用的处理管道（通常是错误页面），从而避免将原始异常细节直接暴露给用户。

### 18.3.1 核心工作机制

该中间件主要执行以下操作：

1.  **捕获与记录**：拦截管道中所有未处理的异常，并自动记录日志。
2.  **重新执行请求**：将请求的路径修改为指定的错误处理路径（如 `/Error`），并在备用的管道中**重新执行**该请求。如果响应已经开始发送，则不会重新执行。
3.  **异常传递**：如果备用管道（错误处理页面本身）又抛出了新的异常，中间件会重新抛出**原始异常**，而不是新异常，以确保根因不丢失。

### 18.3.2 主要配置方式

它通常有三种用法，适用于不同场景：

*   **重定向到错误页**：`app.UseExceptionHandler("/Error");`
    这是最常见的用法。请求出错后，路径被重置为 `/Error`，然后执行对应的 MVC 控制器或 Razor Page 来渲染友好的错误页面。
*   **Lambda 自定义响应**：`app.UseExceptionHandler(errorApp => { ... });`
    适用于 API 场景。可以直接在委托中访问异常信息（通过 `IExceptionHandlerPathFeature`），并直接写出自定义的 JSON 或文本响应，无需重定向。
*   **配合 `IExceptionHandler` 使用**：在 .NET 8+ 中，你可以注册 `IExceptionHandler` 实现类来处理特定异常。但**必须**调用 `UseExceptionHandler()` 来激活这个中间件，否则注册的处理器永远不会被调用。此时，`UseExceptionHandler` 需要提供一个回退方案（如错误路径或 `AddProblemDetails`），以防自定义处理器无法处理该异常。

### 18.3.3 使用时的重要限制

由于该中间件会**重新执行**请求管道，你需要注意以下几点：

*   **HTTP 方法复用**：重新执行时会使用**原始的 HTTP 方法**（如 POST）。如果你的错误页只允许 GET（`[HttpGet]`），那么 POST 请求出错后将无法显示该错误页。建议错误处理端点不要限制 HTTP 谓词。
*   **请求体重读**：如果原始请求包含 Body（如表单数据），在重新执行时 Body 流可能已被读取。中间件本身不负责缓存，需要开发者确保 Body 可重读（如启用请求缓冲）。
*   **环境区分**：在生产环境中使用它来展示友好页面；在开发环境中，通常应改用 `UseDeveloperExceptionPage()` 来获取详细的堆栈跟踪信息。

## 18.4 自定义异常处理器 IExceptionHandler

在 ASP.NET Core 中，自定义异常处理中间件通常指两种形式：一是传统的自定义中间件类（通过 try-catch 包裹 _next），二是 .NET 8+ 推荐的 IExceptionHandler 实现。对于新项目，优先推荐后者，因为它更模块化且与框架集成更紧密。

`IExceptionHandler` 是 ASP.NET Core（.NET 8 及以上版本）中用于**集中、模块化处理已知异常**的接口。它的核心价值在于，允许你将不同类型的异常处理逻辑拆分成独立的类，通过依赖注入注册，并由异常处理中间件按顺序调用，从而替代在 `UseExceptionHandler` 中编写臃肿的 Lambda 表达式。这是 ASP.NET Core 官方推荐的现代方案，将处理逻辑解耦到独立的类中，便于测试和维护。

### 18.4.1 核心作用与机制

它的工作方式类似一个责任链：

1.  **集中处理**：为开发者提供一个回调点，在单一位置处理程序中可能抛出的各种已知异常。
2.  **按序调用**：你可以注册多个 `IExceptionHandler` 实现。当异常发生时，中间件会**按照注册的顺序**依次调用它们，直到某个处理器的 `TryHandleAsync` 方法返回 `true`，表示异常已被处理，后续处理器将不再执行。
3.  **生命周期**：`IExceptionHandler` 实例的生命周期是**单例 (Singleton)**。

### 18.4.2 具体用法

使用 `IExceptionHandler` 通常包含三个步骤：实现接口、注册服务、配置中间件。

#### 1. 实现 `IExceptionHandler` 接口

你需要创建一个类来实现该接口，核心是 `TryHandleAsync` 方法。

```csharp
using Microsoft.AspNetCore.Diagnostics;

public class CustomExceptionHandler : IExceptionHandler
{
    private readonly ILogger<CustomExceptionHandler> _logger;

    public CustomExceptionHandler(ILogger<CustomExceptionHandler> logger)
    {
        _logger = logger;
    }

    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        _logger.LogError(exception, "发生异常: {Message}", exception.Message);

        // 假设我们只处理自定义的业务异常
        if (exception is MyBusinessException)
        {
            httpContext.Response.StatusCode = StatusCodes.Status400BadRequest;
            httpContext.Response.ContentType = "application/json";
            await httpContext.Response.WriteAsJsonAsync(new { error = exception.Message }, cancellationToken);
            
            // 返回 true 表示异常已处理，停止传递
            return true; 
        }

        // 返回 false 表示不处理，交给下一个处理器或默认逻辑
        return false; 
    }
}
```

**关键点**：如果 `TryHandleAsync` 返回 `true`，你**必须**负责写入完整的响应（包括状态码和响应体）。如果只返回 `true` 但不写响应，客户端将收到 404 状态码。

#### 2. 注册处理器

在 `Program.cs` 中，使用 `AddExceptionHandler` 方法注册你的实现。

```csharp
builder.Services.AddExceptionHandler<CustomExceptionHandler>();
// 可以注册多个，它们将按注册顺序执行
// builder.Services.AddExceptionHandler<AnotherExceptionHandler>();
```

#### 3. 配置中间件（必须）

仅仅注册处理器是不够的，**必须**调用 `UseExceptionHandler` 来激活异常处理中间件，否则处理器永远不会被调用。

由于中间件需要一个“兜底”方案来处理所有处理器都返回 `false` 的情况，你需要提供一个回退配置。常见方式如下：

*   **指定错误路径**（最通用）：
    ```csharp
    app.UseExceptionHandler("/Error");
    ```
*   **启用 ProblemDetails**（适用于 API）：
    ```csharp
    builder.Services.AddProblemDetails();
    // ...
    app.UseExceptionHandler();
    ```

### 18.4.3 版本注意事项

*   **.NET 8 / 9**：即使你的 `IExceptionHandler` 成功处理了异常（返回 `true`），中间件**仍然会**记录异常日志和指标。如果你在处理器内部也打了日志，会导致**重复记录**。可以通过配置过滤掉中间件类别的日志来解决。
*   **.NET 10+**：行为有所改变，对于已处理的异常（返回 `true`），默认会**抑制**诊断日志和指标的发出。

### 18.4.4 与 `UseExceptionHandler` 的关系

`IExceptionHandler` 并非替代 `UseExceptionHandler`，而是对其能力的增强。`UseExceptionHandler` 是底层的中间件，负责捕获异常并驱动整个处理流程；而 `IExceptionHandler` 是你插入到这个流程中的、可插拔的、模块化的处理单元。 此前`[Route("/Error")]` 所指向的错误页，就是在所有 `IExceptionHandler` 都返回 `false` 时才会使用的回退方案。

# 第19章 SOLID原则

SOLID 是面向对象设计的五大原则,在 ASP.NET Core 中应用这些原则可以显著提升代码的可维护性、可测试性和可扩展性。

![2026-12-14-19-56-06](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-14-19-56-06.png)

下面结合 ASP.NET Core 的具体场景逐一说明。

---

## 19.1 S - 单一职责原则 (Single Responsibility Principle)

### 19.1.1 定义

**SRP定义**：一个类应该只有一个引起它变化的原因。

![2026-12-14-21-13-37](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-14-21-13-37.png)

![2026-12-14-21-13-46](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-14-21-13-46.png)

### 19.1.2 示例

#### 反例

```csharp
public class OrderController : ControllerBase
{
    private readonly AppDbContext _db;

    public OrderController(AppDbContext db) => _db = db;

    [HttpPost]
    public async Task<IActionResult> Create(CreateOrderRequest request)
    {
        // 1. 参数校验
        if (string.IsNullOrEmpty(request.ProductName))
            return BadRequest("产品名不能为空");

        // 2. 业务计算
        var total = request.Quantity * request.UnitPrice;
        if (total > 10000) total *= 0.9m; // 折扣逻辑

        // 3. 数据持久化
        var order = new Order { ProductName = request.ProductName, Total = total };
        _db.Orders.Add(order);
        await _db.SaveChangesAsync();

        // 4. 发送通知
        // ...发送邮件逻辑

        return Ok(order.Id);
    }
}
```

Controller 承担了校验、计算、持久化、通知等多种职责,任何一处变化都要修改它。

#### 正例

```csharp
// 职责1: 领域模型承担业务计算
public class Order
{
    public string ProductName { get; private set; }
    public decimal Total { get; private set; }

    public static Order Create(string productName, int quantity, decimal unitPrice)
    {
        var total = quantity * unitPrice;
        if (total > 10000) total *= 0.9m;
        return new Order { ProductName = productName, Total = total };
    }
}

// 职责2: 仓储负责持久化
public interface IOrderRepository
{
    Task<int> AddAsync(Order order);
}

public class OrderRepository : IOrderRepository
{
    private readonly AppDbContext _db;
    public OrderRepository(AppDbContext db) => _db = db;

    public async Task<int> AddAsync(Order order)
    {
        _db.Orders.Add(order);
        await _db.SaveChangesAsync();
        return order.Id;
    }
}

// 职责3: 通知服务
public interface INotificationService
{
    Task SendAsync(string message);
}

// Controller 只负责协调
[ApiController]
[Route("api/orders")]
public class OrderController : ControllerBase
{
    private readonly IOrderRepository _repo;
    private readonly INotificationService _notify;

    public OrderController(IOrderRepository repo, INotificationService notify)
    {
        _repo = repo;
        _notify = notify;
    }

    [HttpPost]
    public async Task<IActionResult> Create(CreateOrderRequest request)
    {
        var order = Order.Create(request.ProductName, request.Quantity, request.UnitPrice);
        var id = await _repo.AddAsync(order);
        await _notify.SendAsync($"订单 {id} 已创建");
        return Ok(id);
    }
}
```

> **提示**：ASP.NET Core 的中间件、过滤器、`IHostedService` 等都体现了单一职责——每个组件只做一件事。

---

## 19.2 O - 开闭原则 (Open/Closed Principle)

### 19.2.1 定义

**OCP定义**：软件实体应该对扩展开放,对修改关闭。实现开闭原则的方法主要有两种，分别是接口（通过实现接口以创建指定服务类的替代类来实现OCP原则）和继承（通过继承以在子类中重写基类的指定方法来实现OCP原则），但更推荐接口方式，因为继承会违背里氏替换原则。

![2026-12-15-21-37-41](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-15-21-37-41.png)

![2026-12-15-21-39-28](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-15-21-39-28.png)

![2026-12-15-21-39-38](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-15-21-39-38.png)

### 19.2.2 示例

#### 反例

```csharp
public class PaymentService
{
    public void Pay(string type, decimal amount)
    {
        if (type == "Alipay") { /* 支付宝 */ }
        else if (type == "WeChat") { /* 微信 */ }
        else if (type == "CreditCard") { /* 信用卡 */ }
        // 每加一种支付方式都要改这个方法
    }
}
```

#### 正例：策略模式 + DI

```csharp
public interface IPaymentStrategy
{
    string Type { get; }
    Task PayAsync(decimal amount);
}

public class AlipayStrategy : IPaymentStrategy
{
    public string Type => "Alipay";
    public Task PayAsync(decimal amount) => Task.CompletedTask;
}

public class WeChatStrategy : IPaymentStrategy
{
    public string Type => "WeChat";
    public Task PayAsync(decimal amount) => Task.CompletedTask;
}

// 注册
builder.Services.AddScoped<IPaymentStrategy, AlipayStrategy>();
builder.Services.AddScoped<IPaymentStrategy, WeChatStrategy>();

// 使用:通过注入所有策略,按需选择
public class PaymentService
{
    private readonly IEnumerable<IPaymentStrategy> _strategies;

    public PaymentService(IEnumerable<IPaymentStrategy> strategies)
        => _strategies = strategies;

    public Task PayAsync(string type, decimal amount)
    {
        var strategy = _strategies.FirstOrDefault(s => s.Type == type)
            ?? throw new NotSupportedException($"不支持的支付方式: {type}");
        return strategy.PayAsync(amount);
    }
}
```

新增支付方式只需新增一个实现类并注册,`PaymentService` 无需修改。

> ASP.NET Core 中 `IStartupFilter`、中间件管道、`IOptions<T>` 的扩展都体现开闭原则。

---

## 19.3 L - 里氏替换原则 (Liskov Substitution Principle)

### 19.3.1 定义

**LSP定义**：子类型必须能够替换其基类型而不破坏程序正确性。

![2026-12-15-22-30-54](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-15-22-30-54.png)

![2026-12-15-22-31-08](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-15-22-31-08.png)

![2026-12-15-22-31-19](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-15-22-31-19.png)

如果派生类重写了基类的方法，则该方法应提供相同的行为:

1. 在相同输入下，应提供相同的输出(返回值)。
2. 子类的方法不应引入(抛出)比基类实现中所抛出的任何新异常。
3. 子类的方法不应比基类的实现更严格。

好处：防止代码崩溃一一如果因错误或有意操作，有人将派生类替换为其基类(甚至反之)，因为其行为不会改变

### 19.3.2 示例

#### 反例

```csharp
public class ReadOnlyRepository
{
    public virtual Task<Order> GetAsync(int id) => /* ... */;
    public virtual Task AddAsync(Order order) => /* ... */;
}

public class ReadOnlyOrderRepository : ReadOnlyRepository
{
    // 违反 LSP:父类承诺能 Add,子类却抛异常
    public override Task AddAsync(Order order)
        => throw new NotSupportedException("只读仓储不支持添加");
}
```

调用方按 `ReadOnlyRepository` 使用,运行时却意外抛异常。

#### 正例：分离接口

```csharp
public interface IOrderReader
{
    Task<Order> GetAsync(int id);
}

public interface IOrderWriter
{
    Task AddAsync(Order order);
}

public class OrderRepository : IOrderReader, IOrderWriter
{
    public Task<Order> GetAsync(int id) => /* ... */;
    public Task AddAsync(Order order) => /* ... */;
}

public class ReadOnlyOrderRepository : IOrderReader
{
    public Task<Order> GetAsync(int id) => /* ... */;
    // 不实现 IOrderWriter,契约清晰
}
```

> 在 ASP.NET Core 中,自定义的 `ControllerBase` 派生、`IActionResult` 子类(如 `OkObjectResult`/`NotFoundResult`)都应遵守 LSP——任何 `IActionResult` 都应能被框架正确处理。

---

## 19.4 I - 接口隔离原则 (Interface Segregation Principle)

### 19.4.1 定义

**ISP定义**：客户端不应被迫依赖它不使用的方法。

![2026-12-14-21-49-28](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-14-21-49-28.png)

![2026-12-14-21-49-37](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-14-21-49-37.png)

### 19.4.2 示例

#### 反例：臃肿接口

```csharp
public interface IRepository<T>
{
    Task<T> GetAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
    Task BulkInsertAsync(IEnumerable<T> entities);
    Task ExecuteRawSqlAsync(string sql);
}
```

很多调用方只需要读,却被迫依赖写方法和 SQL 执行方法。

#### 正例：按职责拆分

```csharp
public interface IReadRepository<T>
{
    Task<T> GetAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
}

public interface IWriteRepository<T>
{
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
}

// 需要时组合
public interface IRepository<T> : IReadRepository<T>, IWriteRepository<T> { }
```

Controller 注入 `IReadRepository<Order>` 即可,依赖面最小。

> ASP.NET Core 内置的 `ILogger<T>`、`IOptions<T>` 到 `IOptionsSnapshot<T>`/`IOptionsMonitor<T>` 的细分,正是接口隔离的体现——按场景暴露最小接口。

---

## 19.5 D - 依赖倒置原则 (Dependency Inversion Principle)

### 19.5.1 定义

**DIP定义**：高层模块不应依赖低层模块,二者都应依赖抽象;抽象不应依赖细节,细节应依赖抽象。

**直接依赖**

![2026-12-14-20-05-35](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-14-20-05-35.png)

![2026-12-14-20-05-46](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-14-20-05-46.png)

**依赖倒置**

![2026-12-14-20-16-47](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-14-20-16-47.png)

![2026-12-14-20-16-59](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-14-20-16-59.png)

![2026-12-14-20-17-08](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-14-20-17-08.png)

![2026-12-14-20-17-19](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-14-20-17-19.png)

### 19.5.2 示例

#### 反例：直接依赖

```csharp
public class OrderController : ControllerBase
{
    private readonly SqlOrderRepository _repo = new SqlOrderRepository(); // 依赖具体实现

    [HttpGet("{id}")]
    public async Task<IActionResult> Get(int id)
        => Ok(await _repo.GetAsync(id));
}
```

Controller 直接 `new` 具体仓储,无法替换实现、难以单元测试。

#### 正例：依赖抽象 + DI 容器

```csharp
// 抽象在高层/领域层
public interface IOrderRepository
{
    Task<Order> GetAsync(int id);
}

// 细节在基础设施层
public class SqlOrderRepository : IOrderRepository
{
    private readonly AppDbContext _db;
    public SqlOrderRepository(AppDbContext db) => _db = db;
    public Task<Order> GetAsync(int id) => _db.Orders.FindAsync(id).AsTask();
}

// 组合根 Program.cs
builder.Services.AddDbContext<AppDbContext>(o => o.UseSqlServer(...));
builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>();

// 高层只依赖抽象
public class OrderController : ControllerBase
{
    private readonly IOrderRepository _repo;
    public OrderController(IOrderRepository repo) => _repo = repo;

    [HttpGet("{id}")]
    public async Task<IActionResult> Get(int id)
    {
        var order = await _repo.GetAsync(id);
        return order is null ? NotFound() : Ok(order);
    }
}
```

**单元测试时注入 mock:**

```csharp
[Fact]
public async Task Get_ReturnsNotFound_WhenOrderMissing()
{
    var mock = new Mock<IOrderRepository>();
    mock.Setup(r => r.GetAsync(1)).ReturnsAsync((Order?)null);
    var controller = new OrderController(mock.Object);

    var result = await controller.Get(1);

    Assert.IsType<NotFoundResult>(result);
}
```

---

## 19.6 SOLID 在 ASP.NET Core 中的综合落地

| 原则 | ASP.NET Core 中的典型体现 |
|------|--------------------------|
| SRP | 中间件、过滤器、`IHostedService` 各司其职;Controller 薄化,业务下沉到 Service/领域模型 |
| OCP | 中间件管道可插拔、`IStartupFilter`、策略模式注册多实现、`IOptions<T>` 扩展 |
| LSP | `IActionResult` 子类可替换、自定义 `ControllerBase` 派生行为一致、`Stream`/`DbContext` 派生类不破坏基类契约 |
| ISP | `ILogger<T>`、`IOptionsSnapshot<T>` vs `IOptionsMonitor<T>`、读/写仓储拆分 |
| DIP | 内置 DI 容器 + 构造函数注入、`IWebHostEnvironment`、`IConfiguration` 等抽象注入 |

### 分层架构示意

```
┌─────────────────────────────────────┐
│  Presentation (Controllers / 中间件) │  ← 依赖抽象
├─────────────────────────────────────┤
│  Application (Services / Use Cases)  │  ← 依赖 IRepository 等接口
├─────────────────────────────────────┤
│  Domain (Entities / 领域接口)         │  ← 定义抽象,不依赖外部
├─────────────────────────────────────┤
│  Infrastructure (EF / 邮件 / 缓存)    │  ← 实现抽象
└─────────────────────────────────────┘
```

依赖方向始终指向内层(抽象),基础设施通过 DI 在 `Program.cs`(组合根)装配。

---

## 19.7 实践建议

1. **Controller 保持瘦**:只做参数绑定、调用服务、返回结果。
2. **构造函数注入是默认选择**:避免 Service Locator 反模式(`IServiceProvider.GetService`)。
3. **面向接口编程,但不要过度**:只有需要替换/测试/多实现时才抽接口。
4. **使用 `AddScoped`/`AddTransient`/`AddSingleton` 时注意生命周期匹配**(避免 captive dependency)。
5. **用策略模式 + `IEnumerable<T>` 处理"按类型分派"的场景**,避免 `switch/if` 膨胀。
6. **仓储不一定必要**:对简单 CRUD 可直接注入 `DbContext`;当需要隔离持久化细节或支持替换时再抽 `IRepository`。
7. **结合测试验证 SOLID**:单元测试的难易程度常是 SOLID 违反的信号。

---

## 19.8 总结

SOLID 不是教条,而是降低耦合、提高内聚的设计工具。在 ASP.NET Core 中,DI 容器天然鼓励依赖倒置,中间件管道天然支持开闭,而开发者需要重点关注的是:**让 Controller 变薄、让业务逻辑归属正确、让抽象粒度恰当**。过度抽象和生搬硬套同样有害,应以"变化的方向"和"可测试性"作为判断依据。

# 第20章 整洁构架 Clean Architecture

在 ASP.NET Core 中，整洁架构（Clean Architecture）的核心思路是**把业务逻辑放在中心，让数据库、Web 框架、外部服务都成为可替换的外围细节**。依赖方向严格由外向内，内层不感知外层实现。

![2026-12-21-09-51-16](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-21-09-51-16.png)

![2026-12-21-09-51-26](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-21-09-51-26.png)

![2026-12-21-09-51-36](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-21-09-51-36.png)

![2026-12-21-09-52-01](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-21-09-52-01.png)

![2026-12-21-09-52-12](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-21-09-52-12.png)

### 分层结构

典型落地为四个项目，引用关系单向向内：

| 层 | 职责 | 依赖 |
|---|---|---|
| **Domain** | 实体、值对象、领域服务、仓储接口 | 无外部依赖 |
| **Application** | 用例、DTO、命令/查询处理、接口抽象 | 仅 Domain |
| **Infrastructure** | EF Core 实现、外部服务适配、缓存 | Application |
| **Presentation** | Controller、中间件、DI 注册 | Application + Infrastructure |

关键约束：**Domain 不引用任何第三方包**（除 System 基础库），**Application 不引用 EF Core 或数据库驱动**。一旦出现反向引用，分层边界即被破坏。

### 项目组织

微软官方文档推荐的方案将解决方案拆为 `ApplicationCore`、`Infrastructure`、`UI` 三个库。`ApplicationCore` 存放对象模型与接口，依赖尽可能少；`Infrastructure` 实现持久化等细节，但对外只暴露 `ApplicationCore` 中定义的接口；`UI` 项目不应包含业务逻辑，理想情况下甚至不直接依赖 `Infrastructure`（可通过 DI 容器在模块中注册实现）。

### 数据访问的两种取舍

**方案一：`IApplicationDbContext` 直接暴露 `DbSet`**

Application 层定义接口，Infrastructure 层实现具体 `DbContext`。Handler 直接使用 EF Core 的 `Include`、投影、原生 SQL 等能力，无需仓储包装。适合不严格遵循 DDD 的项目，减少不必要的间接层。

**方案二：Repository 模式**

若采用 DDD，仓储是领域概念，接口定义在 Domain 层（如 `IOrderRepository`），实现放在 Infrastructure。适合需要用领域语言表达数据访问（如 `FindByCustomer`）的场景。若只是为了“隐藏 EF Core”而套仓储，反而增加复杂度。

### 实践要点

- **依赖注入贯穿全局**：Controller、Middleware、Service 均通过构造函数请求抽象，而非直接 `new` 具体实现。
- **领域事件与 MediatR 集成**：Domain 层的 `BaseEvent` 可实现 `INotification`，在 `SaveChangesAsync` 后直接通过 `IMediator.Publish()` 分发，无需额外适配层。
- **避免 ORM 泄露**：Application 层若直接写 `DbContext` 查询逻辑，会导致核心业务对 EF Core 产生编译期依赖，换 ORM 时需改动业务代码。

整洁架构的收益在于：换数据库、换 Web 框架、换消息队列时，核心业务逻辑无需改动。代价是前期项目结构更复杂，需要团队严格遵守引用规则。

# 第21章 身份验证与授权 Identity and Authorization

## 21.1 Introduction To Identity

![2026-12-21-23-24-36](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-21-23-24-36.png)

ASP.NET Core Identity 是 ASP.NET Core 内置的成员资格系统，用于向 Web 应用添加用户注册、登录及账户管理功能。它同时处理身份验证（你是谁）与授权（你能做什么），并默认使用 Cookie 维持登录会话。

### 核心功能
Identity 提供了一套完整的 API，用于管理以下内容：
*   **用户与密码**：创建账户、哈希存储密码、修改密码。
*   **配置文件数据**：存储并管理用户的额外信息。
*   **角色与声明**：支持基于角色的访问控制，以及更细粒度的基于声明（Claim）的授权。
*   **令牌与确认**：生成用于密码重置、邮箱确认的令牌，并支持双因素认证。
*   **外部登录**：支持接入 Facebook、Google、Microsoft 账户等第三方登录提供程序。

### 架构与存储
Identity 采用分层设计，核心组件位于 `Microsoft.AspNetCore.Identity` 命名空间，数据存取通常通过 Entity Framework Core 实现。
*   **默认存储**：通常配置为使用 SQL Server 数据库来存储用户名、密码哈希和配置文件数据。
*   **灵活替换**：你也可以使用其他持久化存储（如 Azure 表存储），或替换数据访问技术（如使用 Dapper）。

### 在项目中启用
在 ASP.NET Core 项目中，通常通过以下步骤集成 Identity：
1.  **注册服务**：在 `Program.cs` 中调用 `AddDefaultIdentity` 或 `AddIdentity`，并配置 `IdentityOptions`（如密码强度、锁定策略）。
2.  **添加中间件**：在请求管道中调用 `UseAuthentication` 以启用身份验证中间件。注意 `UseRouting`、`UseAuthentication`、`UseAuthorization` 的调用顺序必须正确。
3.  **使用模板**：创建项目时选择“个人账户”身份验证类型，模板会自动生成包含 Identity Razor 类库（RCL）的代码，提供注册、登录、注销等默认页面（位于 `/Identity/Account/` 路径下）。

### 与 Microsoft 标识平台的区别
需要注意，ASP.NET Core Identity **并非** Microsoft 标识平台（原 Azure AD）。后者是微软提供的云端身份解决方案，可作为 ASP.NET Core 应用中身份验证的替代方案。Identity 是框架内置的本地成员资格系统。

## 21.2 Identity 示例

### 21.2.1 创建模型

![2026-12-23-22-29-41](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-23-22-29-41.png)

- Identity Entity Models

```csharp
namespace ContactsManager.Core.Domain.IdentityEntities
{
    public class ApplicationUser : IdentityUser<Guid>
    {
        public string? PersonName { get; set; }
    }

    public class ApplicationRole : IdentityRole<Guid>
    {
    }
}
```
- DTO

```csharp
public class RegisterDTO
{
    [Required(ErrorMessage = "Name is required")]
    public string PersonName { get; set; }

    [Required(ErrorMessage = "Email is required")]
    [EmailAddress(ErrorMessage = "Invalid email format")]
    public string Email { get; set; }

    [Required(ErrorMessage = "Phone is required")]
    [RegularExpression(@"^\+?[1-9]\d{1,14}$", ErrorMessage = "Invalid phone format")]
    public string PhoneNumber { get; set; }

    [Required(ErrorMessage = "Password is required")]
    [DataType(DataType.Password)]
    public string Password { get; set; }

    [Required(ErrorMessage = "Confirm password is required")]
    [DataType(DataType.Password)]
    [Compare("Password", ErrorMessage = "Passwords do not match")]
    public string ConfirmPassword { get; set; }
}
```

- IdentityDbContext

```csharp
public class ApplicationDbContext : IdentityDbContext<ApplicationUser, ApplicationRole, Guid>
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options) { }
}
```

### 21.2.2 注册视图

- Controller和Action

```csharp
[Route("[controller]/[action]")]
public class AccountController : Controller
{
    [HttpGet]
    public IActionResult Register()
    {
        return View();
    }

    [HttpPost]
    public IActionResult Register(RegisterDTO model)
    {
        return RedirectToAction(nameof(PersonsController.Index), "Persons");
    }
}
```

- View

```html
@model RegisterDTO
@{
    ViewBag.Title = "Register";
}

<div class="text-grey">
    <span>Contacts</span>
    <i class="fa-solid fa-caret-right"></i>
    <span>Register</span>
</div>

<div class="form-container">
    Already have an account? <a href="@Url.Action("Login", "Account")">Login</a>
    <h2 class="text-large">Register</h2>

    <form asp-controller="Account" asp-action="Register" method="post">

        @*PersonName*@
        <div class="form-field flex">
            <div class="w-25">
                <label asp-for="PersonName" class="form-label pt">Name</label>
            </div>
            <div class="flex-1">
                <input asp-for="PersonName" class="form-input" />
                <span asp-validation-for="PersonName" class="text-red"></span>
            </div>
        </div>

        @*PhoneNumber*@
        <div class="form-field flex">
            <div class="w-25">
                <label asp-for="PhoneNumber" class="form-label pt">PhoneNumber</label>
            </div>
            <div class="flex-1">
                <input asp-for="PhoneNumber" class="form-input" />
                <span asp-validation-for="PhoneNumber" class="text-red"></span>
            </div>
        </div>

        @*Email*@
        <div class="form-field flex">
            <div class="w-25">
                <label asp-for="Email" class="form-label pt">Email</label>
            </div>
            <div class="flex-1">
                <input asp-for="Email" class="form-input" />
                <span asp-validation-for="Email" class="text-red"></span>
            </div>
        </div>

        @*Password*@
        <div class="form-field flex">
            <div class="w-25">
                <label asp-for="Password" class="form-label pt">Password</label>
            </div>
            <div class="flex-1">
                <input asp-for="Password" class="form-input" />
                <span asp-validation-for="Password" class="text-red"></span>
            </div>
        </div>

        @*ConfirmPassword*@
        <div class="form-field flex">
            <div class="w-25">
                <label asp-for="ConfirmPassword" class="form-label pt">Confirm Password</label>
            </div>
            <div class="flex-1">
                <input asp-for="ConfirmPassword" class="form-input" />
                <span asp-validation-for="ConfirmPassword" class="text-red"></span>
            </div>
        </div>

        @*Register Button*@
        <div class="from-field flex">
            <div class="w-25"></div>
            <div class="flex-1">
                <button type="submit" class="button button-green-back">Register</button>
                <div asp-validation-summary="All" class="text-red"></div>
                @if (ViewBag.Errors != null)
                {
                    <div class="text-red">
                        <ul>
                            @foreach (var error in ViewBag.Errors)
                            {
                                <li>@error</li>
                            }
                        </ul>
                    </div>
                }
            </div>
        </div>

    </form>
</div>

@*Client-Side Validation*@
@section scripts {
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.js" asp-fallback-test=“window.jQuery”
            asp-fallback-src=”~/js/jquery.min.js”
            integrity="sha512-894YE6QWD5I59HgZOGReFYm4dnWc1Qt5NtvYSaNcOP+u1T9qYdvdihz0PPSiiqn/+/3e7Jo4EaG7TubfWGUrMQ=="
            crossorigin="anonymous" referrerpolicy="no-referrer"></script>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-validate/1.19.4/jquery.validate.min.js"
            asp-fallback-test="window.jQuery.validate" asp-fallback-src="~/js/jquery.validate.min.js"
            integrity="sha512-FOhq9HThdn7ltbK8abmGn60A/EMtEzIzv1rvuh+DqzJtSGq8BRdEN0U+j0iKEIffiw/yEtVuladk6rsG4X6Uqg=="
            crossorigin="anonymous" referrerpolicy="no-referrer"></script>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-validation-unobtrusive/3.2.12/jquery.validate.unobtrusive.min.js"
            asp-fallback-test="window.jQuery.validate.unobtrusive" asp-fallback-src="~/js/jquery.validate.unobtrusive.min.js"
            integrity="sha512-o6XqxgrUsKmchwy9G5VRNWSSxTS4Urr4loO6/0hYdpWmFUfHqGzawGxeQGMDqYzxjY9sbktPbNlkIQJWagVZQg=="
            crossorigin="anonymous" referrerpolicy="no-referrer"></script>
}
```

### 21.2.3 添加 Identity

![2026-12-23-22-30-10](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-23-22-30-10.png)

```csharp
// Add Identity services with custom user and role entities
services.AddIdentity<ApplicationUser, ApplicationRole>()
    .AddEntityFrameworkStores<ApplicationDbContext>()
    .AddDefaultTokenProviders()
    .AddUserStore<UserStore<ApplicationUser, ApplicationRole, ApplicationDbContext, Guid>>()
    .AddRoleStore<RoleStore<ApplicationRole, ApplicationDbContext, Guid>>();
```

### 21.2.4 用户管理器 UserManager

![2026-12-23-22-30-21](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-23-22-30-21.png)

```csharp
[Route("[controller]/[action]")]
public class AccountController : Controller
{
    private readonly UserManager<ApplicationUser> userManager;
    public AccountController(UserManager<ApplicationUser> userManager)
    {
        this.userManager = userManager;
    }

    [HttpGet]
    public IActionResult Register()
    {
        return View();
    }

    [HttpPost]
    public async Task<IActionResult> Register(RegisterDTO model)
    {
        if (!ModelState.IsValid)
        {
            ViewBag.Errors = ModelState.Values.SelectMany(v => v.Errors).Select(e => e.ErrorMessage);
            return View(model);
        }
        ApplicationUser user = new ApplicationUser
        {
            UserName = model.Email,
            Email = model.Email,
            PhoneNumber = model.PhoneNumber,
            PersonName = model.PersonName
        };
        IdentityResult result = await userManager.CreateAsync(user, model.Password);
        if (result.Succeeded)
        {
            return RedirectToAction(nameof(PersonsController.Index), "Persons");
        }
        else
        {
            //ViewBag.Errors = result.Errors.Select(e => e.Description);
            //return View(model);
            foreach (IdentityError error in result.Errors)
            {
                ModelState.AddModelError("Register", error.Description);
            }
        }
        return View(model);
    }
}
```

### 21.2.5 登录管理器 SignInManager

- Program.cs

```csharp
// Identifying action method based route
app.UseRouting();
// Reading Identity Cookies
app.UseAuthentication();
// Execute the filter pipiline (action+filters)
app.MapControllers();
app.Run();
```

- Controller

```csharp

[Route("[controller]/[action]")]
public class AccountController : Controller
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly SignInManager<ApplicationUser> _signInManager;
    public AccountController(UserManager<ApplicationUser> userManager, SignInManager<ApplicationUser> signInManager)
    {
        this._userManager = userManager;
        this._signInManager = signInManager;
    }

    [HttpGet]
    public IActionResult Register()
    {
        return View();
    }

    [HttpPost]
    public async Task<IActionResult> Register(RegisterDTO model)
    {
        if (!ModelState.IsValid)
        {
            ViewBag.Errors = ModelState.Values.SelectMany(v => v.Errors).Select(e => e.ErrorMessage);
            return View(model);
        }
        ApplicationUser user = new ApplicationUser
        {
            UserName = model.Email,
            Email = model.Email,
            PhoneNumber = model.PhoneNumber,
            PersonName = model.PersonName
        };
        IdentityResult result = await _userManager.CreateAsync(user, model.Password);
        if (result.Succeeded)
        {
            // Sign in the user after successful registration
            await _signInManager.SignInAsync(user, isPersistent: false);
            return RedirectToAction(nameof(PersonsController.Index), "Persons");
        }
        else
        {
            //ViewBag.Errors = result.Errors.Select(e => e.Description);
            //return View(model);
            foreach (IdentityError error in result.Errors)
            {
                ModelState.AddModelError("Register", error.Description);
            }
        }
        return View(model);
    }
}
```

### 21.2.6 登录登出按钮

```html
<div class="navbar account-links">
    <ul>
        @if (User.Identity?.IsAuthenticated == true)
        {
            <li>
                <i class="fa-solid fa-user"></i>
                @User.Identity.Name
            </li>
            <li>
                <a asp-controller="Account" asp-action="Logout">Logout</a>
            </li>
        }
        else
        {
            <li>
                <a asp-controller="Account" asp-action="Register">Register</a>
            </li>
            <li>
                <a asp-controller="Account" asp-action="Login">Login</a>
            </li>
        }
    </ul>
</div>
```

### 21.2.7 活跃导航链接

为选中的导航链接添加下划线类.nav-active

```csharp
<div class="navbar mb">
    <ul>

        @if (ViewBag.CurrentUrl == "~/Persons/Index")
        {
            <li><a asp-controller="Persons" asp-action="Index" class="nav-active">Persons</a></li>
        }
        else
        {
            <li><a asp-controller="Persons" asp-action="Index">Persons</a></li>
        }

        @if (ViewBag.CurrentUrl == "~/Countries/UploadFromExcel")
        {
            <li><a asp-controller="Countries" asp-action="UploadFromExcel" class="nav-active">Upload Countries from Excel</a></li>
        }
        else
        {
            <li><a asp-controller="Countries" asp-action="UploadFromExcel">Upload Countries from Excel</a></li>
        }
    </ul>
</div>
```

### 21.2.8 密码复杂性配置

![2026-12-24-21-12-54](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-24-21-12-54.png)

```csharp
// Add Identity services with custom user and role entities
services.AddIdentity<ApplicationUser, ApplicationRole>(option =>
{
    // Password complexity options configuration
    option.Password.RequiredLength = 6;
    option.Password.RequireNonAlphanumeric = false;
    option.Password.RequireUppercase = false;
    option.Password.RequireLowercase = false;
    option.Password.RequireDigit = false;
    option.Password.RequiredUniqueChars = 3;
})
    .AddEntityFrameworkStores<ApplicationDbContext>()
    .AddDefaultTokenProviders()
    .AddUserStore<UserStore<ApplicationUser, ApplicationRole, ApplicationDbContext, Guid>>()
    .AddRoleStore<RoleStore<ApplicationRole, ApplicationDbContext, Guid>>();
```

### 21.2.9 登录视图

- LoginDTO

```csharp
public class LoginDTO
{
    [Required(ErrorMessage = "Email is required")]
    [EmailAddress(ErrorMessage = "Invalid email format")]
    [DataType(DataType.EmailAddress)]
    public string Email { get; set; }

    [Required(ErrorMessage = "Password is required")]
    [DataType(DataType.Password)]
    public string Password { get; set; }  
}
```

- 登录视图 Login View

```html
@model LoginDTO
@{
 ViewBag.Title = "Login";
 ViewBag.CurrentUrl = "~/Account/Login";
}

<div class="text-grey">
 <span>Contacts</span>
 <i class="fa-solid fa-caret-right"></i>
    <span>Login</span>
</div>

<div class="form-container">
 Not Yet Registered? <a asp-action="Register" asp-controller="Account" class="link-hover">Register</a>
 <h2 class="text-large">Login</h2>

 <form asp-controller="Account" asp-action="Login" method="post">

  @*Email*@
  <div class="form-field flex">
   <div class="w-25">
    <label asp-for="Email" class="form-label pt">Email</label>
   </div>
   <div class="flex-1">
    <input asp-for="Email" class="form-input" />
    <span asp-validation-for="Email" class="text-red"></span>
   </div>
  </div>

  @*Password*@
  <div class="form-field flex">
   <div class="w-25">
    <label asp-for="Password" class="form-label pt">Password</label>
   </div>
   <div class="flex-1">
    <input asp-for="Password" class="form-input" />
    <span asp-validation-for="Password" class="text-red"></span>
   </div>
  </div>

  @*Login button*@
  <div class="form-field flex">
   <div class="w-25"></div>
   <div class="flex-1">
    <button class="button button-green-back" type="submit">Login</button>

    <div asp-validation-summary="All" class="text-red"></div>

    @if (ViewBag.Errors != null)
    {
     <div class="text-red ml">
      <ul>
       @foreach (string error in ViewBag.Errors)
       {
        <li class="ml">@error</li>
       }
      </ul>
     </div>
    }
   </div>
  </div>

 </form>
</div>

@section scripts
 {
 <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.js" asp-fallback-test="window.jQuery" asp-fallback-src="~/jquery.min.js"></script>

 <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-validate/1.19.4/jquery.validate.min.js" asp-fallback-test="window.jQuery.validator" asp-fallback-src="~/jquery.validate.min.js"></script>

 <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-validation-unobtrusive/3.2.12/jquery.validate.unobtrusive.min.js" asp-fallback-test="window.jQuery.validator.unobstrusive" asp-fallback-src="~/jquery.validate.unobtrusive.min.js"></script>
}
```

- 登录方法 Login Method

```csharp
[HttpGet]
public IActionResult Login()
{
    return View();
}

[HttpPost]
public async Task<IActionResult> Login(LoginDTO model)
{
    if (!ModelState.IsValid)
    {
        ViewBag.Errors = ModelState.Values.SelectMany(v => v.Errors).Select(e => e.ErrorMessage);
        return View(model);
    }
    var result = await _signInManager.PasswordSignInAsync(model.Email, model.Password, isPersistent: false, lockoutOnFailure: false);
    if (result.Succeeded)
    {
        return RedirectToAction(nameof(PersonsController.Index), "Persons");
    }
    else
    {
        ModelState.AddModelError("Login", "Invalid login attempt.");
        return View(model);
    }
}
```

- 注销方法 Logout Method

```csharp
public async Task<IActionResult> Logout()
{
    await _signInManager.SignOutAsync();
    //return RedirectToAction(nameof(PersonsController.Index), "Persons");
    return RedirectToAction(nameof(Login));
}
```

### 21.2.10 授权策略

![2026-12-26-21-38-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-26-21-38-58.png)

- 启用授权中间件

```csharp
// Identifying action method based route
app.UseRouting();
// Reading Identity Cookies
app.UseAuthentication();
// Enabling Authorization for the authenticated users
app.UseAuthorization();
// Execute the filter pipiline (action+filters)
app.MapControllers();
```

- 配置授权策略

```csharp
// 配置仅登录用户可以访问的全局授权策略
services.AddAuthorization(option =>
{
    option.FallbackPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build();
});

// 配置应用程序 Cookie 的登录路径
services.ConfigureApplicationCookie(option =>
{
    option.LoginPath = "/Account/Login";
});
```

根据FallbackPolicy策略配置，默认情况下它对所有操作方法应用授权过滤器，但对于AccountController和HomeController此类控制器，我们必须允许匿名用户方法，即无需登录，为此，需要在相应的控制器上应用AllowAnymous特性以启动豁免。

- 应用豁免

```csharp
//豁免Account控制器中的所有操作方法
[Route("[controller]/[action]")]
[AllowAnonymous]
public class AccountController : Controller
{
    [HttpGet]
    public IActionResult Register()
    {
        ...
    }

    [HttpPost]
    public async Task<IActionResult> Register(RegisterDTO model)
    {
        ...
    }

    [HttpGet]
    public IActionResult Login()
    {
       ...
    }

    [HttpPost]
    public async Task<IActionResult> Login(LoginDTO model)
    {
        ...
    }

    public async Task<IActionResult> Logout()
    {
        ...
    }
}

// 豁免Home控制器中的错误信息操作方法
public class HomeController : Controller
{
    [Route("Error")]
    [AllowAnonymous]
    public IActionResult Error()
    {
        ViewBag.ErrorMessage = HttpContext.Features.Get<IExceptionHandlerFeature>()?.Error?.Message.ToString();
        return View("Error");//Views/Home/Error.cshtml
    }
}
```

### 21.2.11 ReturnUrl

在 ASP.NET Core 中，`ReturnUrl` 是一个非常重要的安全与用户体验机制，主要用于**在用户完成某个操作后，将其重定向回原本想要访问的页面**。

![2026-12-26-22-13-45](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-26-22-13-45.png)

![2026-12-26-22-13-55](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-26-22-13-55.png)

#### 核心作用

`ReturnUrl` 最常见的场景是**身份验证**：

1. 用户访问受保护资源（如 `/Orders/Detail`）
2. 系统检测到用户未登录，将其重定向到登录页，并附带 `?ReturnUrl=/Orders/Detail`
3. 用户登录成功后，系统读取 `ReturnUrl`，将其重定向回 `/Orders/Detail`

这样用户就不会在登录后"丢失"原本的访问目标。

#### 典型工作流程

```csharp
// 1. 未授权时，Authorization 中间件自动重定向
// GET /Orders/Detail  →  302 /Account/Login?ReturnUrl=%2FOrders%2FDetail

// 2. 登录页接收并保存 ReturnUrl
[HttpGet]
public IActionResult Login(string returnUrl = "/")
{
    ViewData["ReturnUrl"] = returnUrl;
    return View();
}

// 3. 登录成功后跳转
[HttpPost]
public async Task<IActionResult> Login(LoginViewModel model, string returnUrl = "/")
{
    if (ModelState.IsValid)
    {
        // ... 验证用户 ...
        if (!string.IsNullOrEmpty(returnUrl) && Url.IsLocalUrl(returnUrl))
        {
            return LocalRedirect(returnUrl);
        }
        return RedirectToAction("Index", "Home");
    }
    return View(model);
}
```

#### 关键安全要点：防止开放重定向

`ReturnUrl` 最大的风险是**开放重定向（Open Redirect）**攻击。攻击者可能构造：

```
/Account/Login?ReturnUrl=https://evil.com/phishing
```

用户登录后会被重定向到恶意站点。因此**必须验证 `ReturnUrl` 是本地 URL**：

```csharp
if (Url.IsLocalUrl(returnUrl))
{
    return LocalRedirect(returnUrl);
}
```

`Url.IsLocalUrl()` 会拒绝绝对 URL、协议相对 URL（`//evil.com`）等，只允许站内相对路径。

#### 在 ASP.NET Core Identity 中的体现

使用内置 Identity 时，`ReturnUrl` 由框架自动处理：

```csharp
// Identity 的 Login.cshtml.cs 中
if (Url.IsLocalUrl(returnUrl))
{
    return LocalRedirect(returnUrl);
}
```

同时 `[Authorize]` 特性、Cookie 认证中间件都会自动生成带 `ReturnUrl` 的重定向。

#### 其他使用场景

| 场景 | 说明 |
|------|------|
| 登录/注册后跳转 | 最常见，如上所述 |
| 邮箱确认、密码重置 | 完成后跳回指定页面 |
| 支付流程 | 支付完成后返回订单页 |
| 多步表单 | 中途登录后回到表单步骤 |
| 外部登录回调 | `ExternalLoginCallback` 也带 `returnUrl` |

#### 小结

`ReturnUrl` 的本质是**"记住用户原本想去哪"**，它提升了用户体验，但因为涉及重定向，**必须用 `Url.IsLocalUrl()` 校验**，否则会引入开放重定向安全漏洞。这是 ASP.NET Core 认证流程中一个既实用又需要谨慎处理的设计。

### 21.2.12 远程验证

当你想在服务器端执行验证逻辑，但你希望在不重新加载或刷新页面的情况下发送文本框的数据时，可以使用远程验证。

![2026-12-26-23-28-39](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-26-23-28-39.png)

**安装NuGet包**

```bash
dotnet add package Microsoft.AspNetCore.Mvc.ViewFeatures --version 2.3.15
```

`Microsoft.AspNetCore.Mvc.ViewFeatures` 命名空间中的远程验证特性主要是 **`[Remote]` 特性**。它用于实现客户端验证，但验证逻辑需调用服务器端方法来完成，典型场景是检查用户名、邮箱等是否已被占用。

#### 核心工作机制

在模型属性上标注 `[Remote]`，并指定控制器和操作方法。客户端（通常借助 jQuery Validation 的非侵入式验证）会在用户输入时自动向该服务器方法发起异步请求。服务器方法按约定返回 JSON 结果：

*   **返回 `true`**：表示输入有效。
*   **返回 `false`、`undefined` 或 `null`**：表示输入无效，显示默认错误消息。
*   **返回其他字符串**：表示输入无效，并将该字符串作为自定义错误消息显示。

#### 基本用法示例

**1. 模型标注**
```csharp
[Remote(action: "VerifyEmail", controller: "Users")]
public string Email { get; set; }
```

**2. 服务器验证方法**
```csharp
[AcceptVerbs("GET", "POST")]
public IActionResult VerifyEmail(string email)
{
    if (!_userService.VerifyEmail(email))
    {
        return Json($"Email {email} is already in use.");
    }
    return Json(true);
}
```

#### 关键特性：`AdditionalFields`

当验证需要结合多个字段的值时，可使用 `AdditionalFields` 属性。例如，验证“名+姓”组合是否已存在：

```csharp
[Remote(action: "VerifyName", controller: "Users", AdditionalFields = nameof(LastName))]
public string FirstName { get; set; }

[Remote(action: "VerifyName", controller: "Users", AdditionalFields = nameof(FirstName))]
public string LastName { get; set; }
```

对应的服务器方法需同时接收这两个参数。若需验证两个以上附加字段，可用逗号分隔的常量字符串指定。

#### 注意事项

远程验证依赖前端校验库的规则绑定。在动态加载表单（如模态框）的场景下，新插入的 DOM 元素可能不会自动绑定远程验证规则，需要手动调用 `$.validator.unobtrusive.parse()` 重新解析表单。此外，远程验证的异步特性可能导致首次点击提交时被阻断，需等待验证请求返回后才能正常提交。

### 21.2.13 路由类型

在 ASP.NET Core 中，路由主要可以分为 **两种基本类型**（按注册方式），以及在此基础上衍生出的几种**常见路由形式**。

#### 21.2.13.1 按注册方式分：两种基本类型

##### 1. 传统路由（Conventional Routing）/ 约定路由

![2026-12-27-18-38-58](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-27-18-38-58.png)

- 在 `Program.cs` 或 `Startup.cs` 中通过 `MapControllerRoute` 统一注册。
- 使用路由模板，如 `{controller=Home}/{action=Index}/{id?}`。
- 主要用于 **MVC 控制器 + 视图** 场景。
- 特点：一个模板匹配所有控制器，按约定解析 controller/action。

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
```

##### 2. 特性路由（Attribute Routing）

- 直接在 Controller 或 Action 上用 `[Route]`、`[HttpGet]` 等特性标注。
- 每个 Action 显式声明自己的 URL 模板。
- 主要用于 **Web API**，也常用于 MVC。
- 特点：精确、灵活、可读性强。

```csharp
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult Get(int id) { ... }
}
```

#### 21.2.13.2 按端点类型/使用场景分：常见路由形式

在 ASP.NET Core 3.0+ 的 **端点路由（Endpoint Routing）** 体系下，常见有以下几种：

| 类型 | 注册方法 | 典型场景 |
|------|----------|----------|
| **MVC 约定路由** | `MapControllerRoute` | MVC 页面 |
| **MVC 特性路由** | `MapControllers` + `[Route]` | MVC / API |
| **Web API 路由** | `MapControllers` | RESTful API |
| **Razor Pages 路由** | `MapRazorPages` | 页面型应用（基于文件路径） |
| **最小 API 路由** | `MapGet` / `MapPost` 等 | 轻量级 API（.NET 6+） |
| **Blazor 路由** | `MapBlazorHub` / `@page` | Blazor 组件 |
| **SignalR Hub 路由** | `MapHub<T>` | 实时通信 |
| **gRPC 路由** | `MapGrpcService<T>` | gRPC 服务 |
| **自定义端点路由** | `Map` / `MapMethods` | 自定义处理 |

#### 21.2.13.3 补充概念（不是"类型"，但常被问到）

- **端点路由（Endpoint Routing）**：.NET Core 3.0+ 的统一路由机制，所有上述路由最终都转化为 Endpoint。
- **路由约束（Route Constraints）**：如 `{id:int}`、`{slug:alpha}`，用于限制匹配。
- **通配符路由**：`{*path}` 捕获剩余路径。
- **区域路由（Areas）**：`{area:exists}/{controller}/{action}`。
- **路由参数可选/默认值**：`{id?}`、`{controller=Home}`。

#### 21.2.13.4 小结

- **严格来说，ASP.NET Core 路由按注册方式分只有两种：约定路由 和 特性路由。**
- 但在实际开发中，按端点类型/场景可分为 **MVC 路由、Web API 路由、Razor Pages 路由、最小 API 路由、Blazor 路由、SignalR/gRPC 路由** 等多种形式，它们统一在 **端点路由** 框架下工作。

### 21.2.14 用户角色

![2026-12-27-20-56-47](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-27-20-56-47.png)

- 创建用户角色枚举

```csharp
public enum UserTypeOptions
{
    User,Admin
}
```

- 为注册模型类添加用户角色选项

```csharp
public class RegisterDTO
{
    [Required(ErrorMessage = "Name is required")]
    public string PersonName { get; set; }

    [Required(ErrorMessage = "Email is required")]
    [EmailAddress(ErrorMessage = "Invalid email format")]
    [Remote(action: "IsEmailValid", controller: "Account", ErrorMessage = "Email is not valid")]
    public string Email { get; set; }

    [Required(ErrorMessage = "Phone is required")]
    [RegularExpression(@"^\+?[1-9]\d{1,14}$", ErrorMessage = "Invalid phone format")]
    public string PhoneNumber { get; set; }

    [Required(ErrorMessage = "Password is required")]
    [DataType(DataType.Password)]
    public string Password { get; set; }

    [Required(ErrorMessage = "Confirm password is required")]
    [DataType(DataType.Password)]
    [Compare("Password", ErrorMessage = "Passwords do not match")]
    public string ConfirmPassword { get; set; }

    public UserTypeOptions UserType { get; set; } = UserTypeOptions.User;
}
```

- 更新注册视图并新增用户角色单选按钮

```html
@*UserType*@
<div class="form-field flex">
    <div class="w-25">
        <label asp-for="UserType" class="form-label pt">User Type</label>
    </div>
    <div class="flex-1">
        <input type="radio" asp-for="UserType" id="User" value="User" checked/>
        <label for="User">User</label>
        <input type="radio" asp-for="UserType" id="Admin" value="Admin"/>
        <label for="Admin">Admin</label>
    </div>
</div>
```

- 更新控制器中的注册方法

```csharp
[AllowAnonymous]
public class AccountController : Controller
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly SignInManager<ApplicationUser> _signInManager;
    private readonly RoleManager<ApplicationRole> _roleManager;
    public AccountController(UserManager<ApplicationUser> userManager, SignInManager<ApplicationUser> signInManager, RoleManager<ApplicationRole> roleManager)
    {
        this._userManager = userManager;
        this._signInManager = signInManager;
        this._roleManager = roleManager;
    }

    [HttpGet]
    public IActionResult Register()
    {
        return View();
    }

    [HttpPost]
    public async Task<IActionResult> Register(RegisterDTO model)
    {
        if (!ModelState.IsValid)
        {
            ViewBag.Errors = ModelState.Values.SelectMany(v => v.Errors).Select(e => e.ErrorMessage);
            return View(model);
        }
        ApplicationUser user = new ApplicationUser
        {
            UserName = model.Email,
            Email = model.Email,
            PhoneNumber = model.PhoneNumber,
            PersonName = model.PersonName
        };
        IdentityResult result = await _userManager.CreateAsync(user, model.Password);
        if (result.Succeeded)
        {
            // Check status of radio button
            if (model.UserType==UserTypeOptions.Admin)
            {
                // Create 'Admin' role if it doesn't exist
                if (await _roleManager.FindByNameAsync(UserTypeOptions.Admin.ToString()) is null)
                {
                    ApplicationRole role = new ApplicationRole() { Name = UserTypeOptions.Admin.ToString() };
                    await _roleManager.CreateAsync(role);
                }
                // Add the new user into 'Admin' role
                await _userManager.AddToRoleAsync(user, UserTypeOptions.Admin.ToString());
            }
            else
            {
                // Add the new user into 'User' role
                await _userManager.AddToRoleAsync(user, UserTypeOptions.User.ToString());
            }
            // Sign in the user after successful registration
            await _signInManager.SignInAsync(user, isPersistent: false);
            return RedirectToAction(nameof(PersonsController.Index), "Persons");
        }
        else
        {
            //ViewBag.Errors = result.Errors.Select(e => e.Description);
            //return View(model);
            foreach (IdentityError error in result.Errors)
            {
                ModelState.AddModelError("Register", error.Description);
            }
        }
        return View(model);
    }
}
```

### 21.2.15 区域Area

![2026-12-27-22-45-41](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-27-22-45-41.png)

在 ASP.NET Core 中，**Area（区域）** 是一种用于将大型应用程序按功能模块组织成独立子应用的结构化机制。它的核心作用包括：

1. **模块化组织**
   将控制器、视图、模型等按业务功能划分到不同 Area 中（如 `Admin`、`Shop`、`Identity`），每个 Area 拥有自己独立的 MVC 目录结构，避免所有内容都堆在默认的 `Controllers`/`Views` 下。

![2026-12-27-23-17-22](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-27-23-17-22.png)

2. **配置路由**

使用时需在 `Program.cs` 中配置区域路由（如 `MapControllerRoute` 添加 `area` 路由值），并在视图中注意 `_ViewImports.cshtml` 和 `_ViewStart.cshtml` 的作用范围。

```csharp
// Configure the default route for MVC controllers
app.MapControllerRoute(name: "default", pattern: "{controller=Home}/{action=Index}/{id?}");
// Configure the route for areas
app.MapControllerRoute(
    name: "areas",
    pattern: "{area:exists}/{controller=Home}/{action=Index}/{id?}"
);
```

3. **路由隔离与命名空间区分**

Area 会为路由自动加上区域前缀（如 `/Admin/Home/Index`），并通过 `[Area("Admin")]` 特性标记控制器，使不同 Area 中同名的控制器不会冲突，便于按模块管理路由。

```csharp
[Area("Admin")]
public class HomeController : Controller
{
    public IActionResult Index()
    {
        return View();
    }
}
```

4. **权限与功能边界清晰**

常用于区分前台与后台、不同业务子系统，便于针对区域配置授权策略、中间件或布局，降低耦合。

```csharp
// Admin
var user = await _userManager.FindByEmailAsync(model.Email);
if (user != null)
{
    if (await _userManager.IsInRoleAsync(user, UserTypeOptions.Admin.ToString()))
    {
        return RedirectToAction(nameof(Areas.Admin.Controllers.HomeController.Index), "Home", new { area = "Admin" });
    }
}
```

5. **便于团队协作与维护**

大型项目可按 Area 拆分职责，减少命名冲突，提高代码可读性和可维护性。

- 跳转到特定区域的特定视图

```html
@if (User.IsInRole("Admin"))
{
    <li><a asp-controller="Admin" asp-action="Index" area="Admin">Admin Home</a></li>
}
```

- 跳转回根级别控制器的特定视图

```html
<a asp-controller="Persons" asp-action="Index" area="">Go to Persons List</a>
```

### 21.2.16 基于角色的身份验证

![2026-12-27-23-47-46](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-27-23-47-46.png)

在 ASP.NET Core 中，**基于角色的身份验证（Role-based Authorization）** 是在用户已通过身份认证（Authentication）的前提下，根据用户所属角色决定其能否访问特定资源或执行特定操作的授权机制。其核心要点如下：

1. **基本概念**

- **认证（Authentication）**：确认用户身份（如登录）。
- **授权（Authorization）**：确认已认证用户是否有权限访问资源。
- 基于角色的授权属于授权环节，通过角色（Role）作为权限载体，简化权限管理。

2. **角色声明与存储**

- 角色通常以 **Claims** 形式存储在用户的 `ClaimsPrincipal` 中（如 `ClaimTypes.Role`）。
- 角色来源可以是 ASP.NET Core Identity 的角色表、外部身份提供者（如 Azure AD、JWT 中的 `role` 声明）或自定义角色存储。

3. **使用方式**

- **特性方式（Attribute）**：在控制器或 Action 上使用 `[Authorize(Roles = "Admin")]`，多个角色用逗号分隔（满足其一即可）。

     直接在控制器或 Action 上标注角色：

    ```csharp
    [Authorize(Roles = "Admin")]
    public class AdminController : Controller
    {
        public IActionResult Index() => View();
    }

    public class HomeController : Controller
    {
        // 多个角色：满足其一即可
        [Authorize(Roles = "Admin,Manager")]
        public IActionResult Dashboard() => View();
    }
    ```

- **策略方式（Policy）**：通过 `AddAuthorization` 配置基于角色的策略（如 `RequireRole("Admin")`），再使用 `[Authorize(Policy = "AdminOnly")]`。

先在 `Program.cs` 中注册策略：

    ```csharp
    builder.Services.AddAuthorization(options =>
    {
        options.AddPolicy("AdminOnly", policy =>
            policy.RequireRole("Admin"));

        options.AddPolicy("AdminOrManager", policy =>
            policy.RequireRole("Admin", "Manager"));
    });
    ```

再在控制器/Action 上引用策略：

    ```csharp
    [Authorize(Policy = "AdminOnly")]
    public class AdminController : Controller
    {
        public IActionResult Index() => View();
    }

    public class HomeController : Controller
    {
        [Authorize(Policy = "AdminOrManager")]
        public IActionResult Dashboard() => View();
    }
    ```

- **代码方式（Code / Imperative）**：在中间件或过滤器中使用 `User.IsInRole("Admin")` 进行判断。

   在中间件、过滤器或 Action 中通过 `User.IsInRole` 判断：

    ```csharp
    public class HomeController : Controller
    {
        public IActionResult Settings()
        {
            if (!User.Identity?.IsAuthenticated ?? true)
                return Challenge();

            if (!User.IsInRole("Admin"))
                return Forbid();   // 已认证但无权限，返回 403

            return View();
        }
    }
    ```

    也可以在自定义中间件中判断：

    ```csharp
    app.Use(async (context, next) =>
    {
        if (context.Request.Path.StartsWithSegments("/admin")
            && !context.User.IsInRole("Admin"))
        {
            context.Response.StatusCode = StatusCodes.Status403Forbidden;
            return;
        }
        await next();
    });
    ```

> 三种方式都依赖 `UseAuthentication()` 在 `UseAuthorization()` 之前执行，且角色需以 `ClaimTypes.Role` 声明形式存在于 `ClaimsPrincipal` 中（`IsInRole` 和 `RequireRole` 均基于此）。

4. **配置与中间件**

- 在 `Program.cs` 中注册认证与授权服务（如 `AddAuthentication`、`AddAuthorization`），并在管道中启用 `UseAuthentication()` 和 `UseAuthorization()`，顺序不能颠倒。

5. **特点与适用场景**

- 优点是简单直观、易于理解，适合权限模型较固定的中小型应用。
- 缺点是角色粒度较粗，角色爆炸时难以维护；复杂场景可结合**基于策略（Policy）**或**基于资源（Resource-based）**授权使用。

简言之，基于角色的身份验证是“先认证用户是谁，再根据其角色决定能做什么”，是 ASP.NET Core 授权体系中最基础、最常用的一种方式。

### 21.2.17 自定义授权策略

**创建策略**

```csharp
// 配置全局授权策略
services.AddAuthorization(option =>
{
    option.FallbackPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build();
    option.AddPolicy("NotAuthorized", policy => policy.RequireAssertion(context =>
    {
        // Check if the user is authenticated
        if (!context.User.Identity.IsAuthenticated)
        {
            return true; // User is not authenticated, allow access to NotAuthorized policy
        }
        // User is authenticated, deny access to NotAuthorized policy
        return false;
    }));
});
```

**应用策略**

```csharp
 [HttpGet]
 [Authorize("NotAuthorized")]
 public IActionResult Register()
 {
     return View();
 }
```

## 21.3 HTTPS

### 21.3.1 HTTPS原理

HTTPS（HyperText Transfer Protocol Secure）是在HTTP的基础上加入**TLS/SSL加密层**，确保客户端（浏览器）与服务器之间的通信安全。其核心原理可以概括为以下几个步骤：

![2026-12-29-22-50-05](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-29-22-50-05.png)

![2026-12-29-22-50-18](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-29-22-50-18.png)

#### 1. 建立TCP连接
客户端与服务器先完成TCP三次握手，建立基础连接。

#### 2. TLS握手（核心环节）

**① 客户端发起请求（ClientHello）**
- 客户端发送支持的TLS版本、加密算法套件列表、一个随机数（Client Random）。

**② 服务器响应（ServerHello）**
- 服务器选定TLS版本和加密套件，返回自己的**数字证书**（含公钥）和另一个随机数（Server Random）。

**③ 验证证书**
- 客户端用内置的CA（证书颁发机构）公钥验证服务器证书的合法性，确认服务器身份可信，并从中提取服务器公钥。

**④ 密钥交换**
- 客户端生成一个预主密钥（Pre-Master Secret），用服务器公钥加密后发送给服务器（在RSA密钥交换模式下；现代TLS 1.3多采用ECDHE等前向安全算法）。
- 服务器用私钥解密得到预主密钥。

**⑤ 生成会话密钥**
- 双方各自用 Client Random + Server Random + Pre-Master Secret，通过约定算法派生出**对称会话密钥**（Session Key）。

**⑥ 握手完成**
- 双方发送Finished消息，验证握手过程未被篡改，此后进入加密通信阶段。

#### 3. 加密数据传输
- 后续所有HTTP请求和响应，都用**对称加密**（如AES）配合会话密钥进行加密传输，保证机密性；同时用MAC（消息认证码）保证完整性，防止篡改。

#### 4. 核心思想总结

| 环节 | 使用技术 | 作用 |
|------|----------|------|
| 身份认证 | 数字证书 + CA | 确认服务器真实身份 |
| 密钥交换 | 非对称加密（RSA/ECDHE） | 安全协商会话密钥 |
| 数据传输 | 对称加密（AES等） | 高效加密通信内容 |
| 完整性保护 | MAC/HMAC | 防止数据被篡改 |

**一句话概括**：HTTPS通过**非对称加密**安全地协商出**对称密钥**，再用**对称加密**高效传输数据，并用**数字证书**验证服务器身份，从而同时实现机密性、完整性和身份认证。

### 21.3.2 为ASP.NET Core项目启用HTTPS

```csharp
// Configure the HSTS middleware and HTTPS redirection
app.UseHsts();
app.UseHttpsRedirection();
```
此外，还需要在启动配置文件`Properties/launchSettings.json`中将`applicationUrl`选项配置为https。

## 21.4 XSRF

XSRF(跨站请求伪造-CSRF)是一种从另一个域名向同一网络服务器发送请求的过程，利用该服务器已有的认证信息。

![2026-12-29-23-56-12](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-29-23-56-12.png)

![2026-12-29-23-56-27](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-29-23-56-27.png)

![2026-12-29-23-56-38](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-29-23-56-38.png)

![2026-12-29-23-56-48](https://cdn.jsdelivr.net/gh/ankium/mindnotes@assets/bags/2026-12-29-23-56-48.png)

在ASP.NET Core中全局启用反伪造令牌:

```csharp
services.AddControllersWithViews(options =>
{
    // Add global action filter for response headers
    options.Filters.Add(new ResponseHeaderActionFilterFactory("My-Key-From-Global", "My-Value-From-Global", 2));
    // Add global action filter for antiforgery token validation
    options.Filters.Add(new AutoValidateAntiforgeryTokenAttribute());
});
```

# 第22章 Web API

ASP.NET Core 中的 Web API 是一种用于构建 HTTP 服务的框架，它基于 ASP.NET Core 平台，专门用于创建 RESTful 风格的应用程序编程接口（API）。以下是其核心要点简述：

## 21.1 **基本概念**
- **Web API** 在 ASP.NET Core 中通过 **Controller**（控制器）或 **Minimal API**（最小 API）两种方式实现。
- 控制器继承自 `ControllerBase`（而非 MVC 的 `Controller`），不涉及视图渲染，专注于返回数据（通常是 JSON）。
- 默认使用 **System.Text.Json** 进行序列化，也可配置 Newtonsoft.Json。

## 21.2 **两种实现方式**
- **基于控制器的 API**：使用 `[ApiController]` 特性标注控制器，提供自动模型验证、参数绑定推断等便利功能。路由通常通过 `[Route("api/[controller]")]` 和 `[HttpGet]`、`[HttpPost]` 等特性定义。
- **Minimal API**（.NET 6+）：通过 `app.MapGet()`、`app.MapPost()` 等方法在 `Program.cs` 中直接定义端点，代码更简洁，适合小型服务。

## 21.3 **核心特性**
- **内容协商**：根据客户端 `Accept` 头自动返回 JSON、XML 等格式。
- **模型绑定与验证**：自动从路由、查询字符串、请求体绑定参数，并支持 DataAnnotations 验证。
- **依赖注入**：原生支持构造函数注入和 Minimal API 的参数注入。
- **中间件管道**：可集成认证（JWT、OAuth）、授权、CORS、日志、异常处理等中间件。
- **OpenAPI/Swagger 支持**：通过 `Swashbuckle` 或内置的 `Microsoft.AspNetCore.OpenApi` 生成 API 文档。

## 21.4 **典型代码示例（控制器方式）**
```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll() => Ok(new[] { "Product1", "Product2" });

    [HttpGet("{id}")]
    public IActionResult GetById(int id) => Ok($"Product {id}");
}
```

## 21.5 **适用场景**
- 前后端分离架构中的后端服务
- 微服务之间的通信接口
- 移动应用、第三方系统集成的 HTTP 接口
- 需要轻量级、高性能 HTTP 端点的场景（Minimal API 尤其适合）

## 21.6 **与 MVC 的区别**
- Web API 不返回 View，只返回数据（`IActionResult` 或对象）。
- 控制器基类为 `ControllerBase`，不包含视图相关功能。
- 默认启用 `[ApiController]` 的行为约定（如自动 400 响应）。

总体而言，ASP.NET Core Web API 是构建现代 HTTP 服务的核心工具，兼具控制器模式的规范性和 Minimal API 的简洁性，并深度集成于 ASP.NET Core 的依赖注入、中间件和配置体系中。
