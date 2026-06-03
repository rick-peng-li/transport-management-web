<!-- Git 仓库地址：git@github.com:rick-peng-li/transport-management-web.git -->

# transport-management-web

## 项目简介

transport-management-web 是一个基于 MERN 技术栈实现的运输管理示例项目，面向货运车辆信息展示与维护场景。系统围绕 Lorry、Truck、Van 三类车辆提供统一的数据管理能力，支持车辆信息查询、新增、编辑、删除、按车辆编号搜索，以及导出 PDF 报表。

当前项目采用前后端分离结构：

- 前端使用 React 构建管理界面与车辆展示页面
- 后端使用 Express 提供 REST API
- 数据存储使用 MongoDB，并通过 Mongoose 建模
- 根目录使用 concurrently 统一启动前后端服务

## 主要功能

- 首页展示三类车辆入口：Lorry、Truck、Van
- 按车辆类型查看运输车辆列表
- 新增车辆信息
- 编辑指定车辆信息
- 删除车辆信息
- 按车辆 ID 搜索过滤数据
- 将当前列表导出为 PDF 报表

## 技术架构

### 前端

- React 18
- React Router DOM 6
- Axios
- Ant Design
- React Bootstrap / Bootstrap
- jsPDF + jspdf-autotable
- Create React App

### 后端

- Node.js
- Express 4
- Mongoose
- CORS
- dotenv
- Nodemon

### 数据层

MongoDB 中的车辆数据模型主要包含以下字段：

- `vehicleID`：车辆 ID
- `vehicleType`：车辆类型
- `vehicleNumber`：车牌号/车辆编号
- `phoneNumber`：联系电话
- `driverID`：司机编号
- `unitFee`：单位运输费用
- `deliverArea`：配送区域
- `mapUrl`：地图地址

## 项目结构

```text
transport-management-web/
├─ BACKEND/
│  ├─ controllers/        # 业务控制器
│  ├─ models/             # MongoDB 数据模型
│  ├─ routes/             # 接口路由
│  ├─ server.js           # 后端服务入口
│  └─ package.json
├─ frontend/
│  ├─ public/
│  ├─ src/
│  │  ├─ component/
│  │  │  ├─ listpage/     # 首页车辆分类入口
│  │  │  ├─ navbar/       # 顶部导航
│  │  │  └─ Screens/      # 各车辆类型页面、更新页面
│  │  ├─ App.js           # 前端路由入口
│  │  └─ index.js         # React 启动入口
│  └─ package.json
├─ package.json           # 根目录并行启动脚本
└─ README.md
```

## 页面与接口说明

### 前端页面

- `/`：车辆分类首页
- `/Lorry`：Lorry 列表与管理页
- `/Truck`：Truck 列表与管理页
- `/Van`：Van 列表与管理页
- `/Lorryupdate/:id`：Lorry 编辑页

### 后端接口

统一前缀：`http://localhost:5000/deliverVehicle`

- `POST /add`：新增车辆
- `GET /`：获取所有车辆
- `GET /:id`：获取单个车辆详情
- `PUT /:id`：更新车辆信息
- `DELETE /:id`：删除车辆

## 运行环境

建议使用以下环境：

- Node.js 18 及以上
- npm 9 及以上
- MongoDB 本地实例或可访问的 MongoDB 服务

## 安装依赖

项目包含根目录、前端、后端三套依赖，首次运行前需要分别安装。

```bash
npm install
npm install --prefix frontend
npm install --prefix BACKEND
```

## 环境变量配置

后端通过 `BACKEND/.env` 读取数据库连接配置，至少需要提供：

```env
MONGO_URL=你的 MongoDB 连接字符串
```

说明：

- 后端默认监听 `5000` 端口
- 前端代码中接口地址写死为 `http://localhost:5000`
- 如果修改后端端口，需要同步调整前端接口请求地址

## 启动方式

### 方式一：根目录同时启动前后端

在项目根目录执行：

```bash
npm start
```

该命令会同时执行：

- `npm start --prefix frontend`
- `npm start --prefix BACKEND`

启动后默认访问地址：

- 前端：http://localhost:3000
- 后端：http://localhost:5000

### 方式二：分别启动前后端

启动前端：

```bash
npm start --prefix frontend
```

启动后端：

```bash
npm start --prefix BACKEND
```

## 开发说明

- 前端使用 Create React App，适合快速开发单页应用
- 当前前端按车辆类型拆分为多个页面组件，页面逻辑较为直观
- 后端采用典型的 `routes -> controllers -> models` 分层结构，便于后续扩展
- PDF 导出能力由 jsPDF 与 `jspdf-autotable` 实现
- 当前项目更适合作为运输管理场景的教学示例、课程作业或基础业务原型

## 已知实现特点

- 前端目前主要提供 Lorry 的独立更新页，Truck 与 Van 页面以列表管理为主
- 前端接口地址为本地固定地址，部署前建议抽离为配置项
- 根目录新增了统一 `.gitignore`，用于忽略依赖、构建产物、环境变量和编辑器缓存文件
