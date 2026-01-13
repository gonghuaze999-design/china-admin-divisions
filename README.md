# 中国行政区划数据库 (China Administrative Divisions Database)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Data Records](https://img.shields.io/badge/Records-3%2C306-blue)
![Provinces](https://img.shields.io/badge/Provinces-34-green)
![Last Updated](https://img.shields.io/badge/Updated-2026--01--12-brightgreen)

一个完整、精准的中国行政区划数据库，包含34个省级行政区、365个地级市和2,907个县级行政区的信息，每条记录都包含行政区代码、名称和地理坐标。

## 📊 数据概览

| 指标 | 数值 |
|------|------|
| **总记录数** | 3,306 条 |
| **省级行政区** | 34 个 |
| **地级市** | 365 个 |
| **县级行政区** | 2,907 个 |
| **坐标完整率** | 99.97% |
| **数据格式** | JSON |
| **文件大小** | ~758 KB |

## 🗂️ 文件结构

```
china-admin-divisions/
├── README.md                      # 项目说明文档
├── DATA_STRUCTURE.md              # 数据结构说明
├── API_USAGE.md                   # API使用指南
├── china_admin_divisions.json     # 主数据文件
├── CHANGELOG.md                   # 更新日志
└── LICENSE                        # MIT许可证
```

## 📋 数据结构

每条记录包含以下字段：

```json
{
  "adcode": "110000",
  "name": "北京市",
  "level": "province",
  "lng": 116.4074,
  "lat": 39.9042,
  "parentCode": null
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `adcode` | string | 行政区划代码（6位数字） |
| `name` | string | 行政区名称 |
| `level` | string | 行政级别：`province` \| `city` \| `district` |
| `lng` | number | 经度（东经） |
| `lat` | number | 纬度（北纬） |
| `parentCode` | string \| null | 上级行政区代码 |

## 🚀 快速开始

### 1. 直接使用JSON数据

```javascript
// Node.js
const adminData = require('./china_admin_divisions.json');

// 获取所有省份
const provinces = adminData.filter(d => d.level === 'province');

// 获取特定省份的城市
const beijingCities = adminData.filter(d => 
  d.level === 'city' && d.parentCode === '110000'
);

// 根据名称搜索
const result = adminData.find(d => d.name === '北京市');
```

### 2. 在Web项目中使用

```typescript
// React/Vue/Angular
import adminData from './china_admin_divisions.json';

// 构建省份选择器
const provinces = adminData.filter(d => d.level === 'province');

// 构建城市选择器（基于选中的省份）
const getCitiesByProvince = (provinceCode) => {
  return adminData.filter(d => 
    d.level === 'city' && d.parentCode === provinceCode
  );
};

// 构建区县选择器（基于选中的城市）
const getDistrictsByCity = (cityCode) => {
  return adminData.filter(d => 
    d.level === 'district' && d.parentCode === cityCode
  );
};
```

### 3. 数据库集成

```sql
-- 导入到数据库
CREATE TABLE admin_divisions (
  id INT PRIMARY KEY AUTO_INCREMENT,
  adcode VARCHAR(6) UNIQUE NOT NULL,
  name VARCHAR(100) NOT NULL,
  level ENUM('province', 'city', 'district') NOT NULL,
  lng DECIMAL(10, 6) NOT NULL,
  lat DECIMAL(10, 6) NOT NULL,
  parent_code VARCHAR(6),
  INDEX idx_level (level),
  INDEX idx_parent_code (parent_code)
);

-- 批量导入数据
LOAD DATA LOCAL INFILE 'china_admin_divisions.json' INTO TABLE admin_divisions;
```

## 📚 详细文档

- **[数据结构说明](./DATA_STRUCTURE.md)** - 详细的字段说明和数据格式
- **[API使用指南](./API_USAGE.md)** - 常见查询场景和代码示例
- **[更新日志](./CHANGELOG.md)** - 版本更新历史

## 🔍 数据示例

### 省份数据
```json
{
  "adcode": "110000",
  "name": "北京市",
  "level": "province",
  "lng": 116.4074,
  "lat": 39.9042
}
```

### 城市数据
```json
{
  "adcode": "110100",
  "name": "北京市",
  "level": "city",
  "lng": 116.4074,
  "lat": 39.9042,
  "parentCode": "110000"
}
```

### 区县数据
```json
{
  "adcode": "110101",
  "name": "东城区",
  "level": "district",
  "lng": 116.4219,
  "lat": 39.9309,
  "parentCode": "110100"
}
```

## 💡 常见用途

- ✅ 前端地址选择器（省市县三级联动）
- ✅ 地理位置查询和定位
- ✅ 数据分析和统计
- ✅ 地图应用开发
- ✅ 物流和配送系统
- ✅ 行政区划数据参考

## 📊 数据质量

- ✅ **完整性**：包含所有34个省级行政区及其下属城市和区县
- ✅ **准确性**：行政区代码符合国家标准GB/T 2260
- ✅ **坐标精度**：99.97%的记录包含准确的地理坐标
- ✅ **更新及时**：基于最新的行政区划数据
- ⚠️ **已知问题**：1个县级行政区缺失坐标数据

## 🔄 数据来源和更新

本数据库基于中国国家标准行政区划代码编制，坐标数据来自高德地图API。

**最后更新时间**：2026年1月12日  
**下次计划更新**：根据国家行政区划调整情况

## 📝 使用许可

本项目采用 **MIT 许可证**。详见 [LICENSE](./LICENSE) 文件。

### 使用条款

- ✅ 可用于商业项目
- ✅ 可自由修改和分发
- ✅ 必须保留许可证和版权声明
- ❌ 不提供任何担保

## 🤝 贡献指南

欢迎提交Issue和Pull Request来改进数据库！

### 如何贡献

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开 Pull Request

### 报告问题

如发现数据错误或缺失，请提交Issue并包含以下信息：
- 问题描述
- 涉及的行政区名称和代码
- 建议的修正方案

## 📞 联系方式

- **问题反馈**：提交 GitHub Issue
- **数据更新**：提交 Pull Request
- **其他合作**：邮件联系

## 📖 相关资源

- [国家标准 GB/T 2260 - 行政区划代码](http://www.gb688.cn/bzgk/gb/newGbInfo?hcno=5E6EB6A7B3DD46DE97C67OFD7C6D2291)
- [高德地图 API 文档](https://lbs.amap.com/api/webservice/guide/api/search)
- [GEE 卫星数据分析平台](https://github.com/gonghuaze999/gee-satellite-app)

## 📈 使用统计

![GitHub stars](https://img.shields.io/github/stars/gonghuaze999/china-admin-divisions?style=social)
![GitHub forks](https://img.shields.io/github/forks/gonghuaze999/china-admin-divisions?style=social)

## 🙏 致谢

感谢所有为改进本数据库做出贡献的开发者和用户！

---

**最后更新**：2026年1月12日  
**维护者**：gonghuaze999
