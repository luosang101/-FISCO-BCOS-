# ReagentTrace-FISCOBCOS
**基于 FISCO BCOS 国产联盟链的实验室试剂全生命周期溯源系统**  
毕业设计顶配 · 真实上链验证 · 15000+ 行技术文档

![Stars](https://img.shields.io/github/stars/luosang101/ReagentTrace-FISCOBCOS?style=social)
![FISCO BCOS](https://img.shields.io/badge/Blockchain-FISCO%20BCOS%202.9-blue)
![Vue3](https://img.shields.io/badge/Vue-3.x-brightgreen)
![Spring Boot](https://img.shields.io/badge/SpringBoot-2.7-green)

## 项目亮点
- 国产联盟链 FISCO BCOS 真实上链（四节点 PBFT）
- 采购 → 入库 → 出库关键数据写入区块链
- 双写架构 + 自动降级（MySQL + 区块链）
- 完整溯源链路（输入批次号即可查全流程）
- 四种角色权限 + 库存预警

## 技术栈
| 层级   | 技术选型                              |
|--------|---------------------------------------|
| 前端   | Vue3 + Element Plus + Axios          |
| 后端   | Spring Boot 2.7 + MyBatis Plus + JWT |
| 数据库 | MySQL 8.0                             |
| 区块链 | FISCO BCOS 2.9 + Solidity 0.6.10      |

## 真实运行截图
<div align="center">
  <img src="https://s1.imagehub.cc/images/2025/11/25/login.jpg" width="49%" alt="登录页"/>  
  <img src="https://s1.imagehub.cc/images/2025/11/25/dashboard.jpg" width="49%" alt="首页看板"/>  
  <img src="https://s1.imagehub.cc/images/2025/11/25/trace.jpg" width="98%" alt="溯源查询"/>  
</div>

## 区块链真实上链记录
交易哈希: 0x1745c557bc18cf5bec6126f1170ef8d58a9f04249f31320cfec516b5d05637f2
合约地址: 0xf9c79920cb404c3e1b268358e15143fc5d4b6023
区块高度: 5

## 🚀 快速安装 & 运行
1. 下载 [v1.0 ZIP](https://github.com/luosang101/ReagentTrace-FISCOBCOS/releases/tag/v1.0)（85 MB）
2. 解压 → cd blockchain/fisco-bcos/nodes/127.0.0.1 → bash start_all.sh（启动链）
3. cd backend → mvn spring-boot:run（后端，端口 8888）
4. cd frontend → npm install && npm run serve（前端，端口 8080）
5. 浏览器: http://localhost:8080 | 账号: admin/123456

**环境要求**：JDK 8+、Node 18+、MySQL 8.0

## 项目结构
ReagentTrace-FISCOBCOS/
├── backend/          # Spring Boot 后端
├── frontend/         # Vue3 前端
├── blockchain/       # FISCO BCOS + Solidity
├── database/         # MySQL SQL
└── docs/             # 12 份技术文档
