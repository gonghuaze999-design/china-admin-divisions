# API 使用指南

本文档提供了在各种编程环境中使用中国行政区划数据库的详细示例。

## 目录

- [JavaScript/Node.js](#javascriptnodejs)
- [React](#react)
- [Vue](#vue)
- [Python](#python)
- [SQL](#sql)
- [常见场景](#常见场景)

---

## JavaScript/Node.js

### 1. 基础使用

```javascript
// 导入数据
const adminData = require('./china_admin_divisions.json');

// 获取所有省份
const provinces = adminData.filter(d => d.level === 'province');
console.log(provinces);
// 输出: [{ adcode: '110000', name: '北京市', ... }, ...]

// 获取特定省份
const beijing = adminData.find(d => d.adcode === '110000');
console.log(beijing);
// 输出: { adcode: '110000', name: '北京市', level: 'province', ... }
```

### 2. 三级联动选择器

```javascript
class AdminDivisionSelector {
  constructor(data) {
    this.data = data;
  }

  // 获取所有省份
  getProvinces() {
    return this.data.filter(d => d.level === 'province');
  }

  // 获取指定省份的城市
  getCitiesByProvince(provinceCode) {
    return this.data.filter(d => 
      d.level === 'city' && d.parentCode === provinceCode
    );
  }

  // 获取指定城市的区县
  getDistrictsByCity(cityCode) {
    return this.data.filter(d => 
      d.level === 'district' && d.parentCode === cityCode
    );
  }

  // 根据代码获取信息
  getByCode(adcode) {
    return this.data.find(d => d.adcode === adcode);
  }

  // 根据名称搜索
  searchByName(keyword) {
    return this.data.filter(d => d.name.includes(keyword));
  }
}

// 使用
const selector = new AdminDivisionSelector(adminData);
const provinces = selector.getProvinces();
const beijingCities = selector.getCitiesByProvince('110000');
const beijingDistricts = selector.getDistrictsByCity('110100');
```

### 3. 地理位置查询

```javascript
// 获取指定坐标附近的行政区
function findNearestAdmin(lng, lat, maxDistance = 50) {
  return adminData
    .map(d => ({
      ...d,
      distance: calculateDistance(lng, lat, d.lng, d.lat)
    }))
    .filter(d => d.distance <= maxDistance)
    .sort((a, b) => a.distance - b.distance);
}

// 计算两点间距离（单位：km）
function calculateDistance(lng1, lat1, lng2, lat2) {
  const R = 6371; // 地球半径（km）
  const dLat = (lat2 - lat1) * Math.PI / 180;
  const dLng = (lng2 - lng1) * Math.PI / 180;
  const a = Math.sin(dLat / 2) * Math.sin(dLat / 2) +
            Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
            Math.sin(dLng / 2) * Math.sin(dLng / 2);
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
  return R * c;
}

// 使用
const nearby = findNearestAdmin(116.4074, 39.9042, 100);
console.log(nearby);
```

---

## React

### 1. 自定义 Hook

```typescript
import { useState, useEffect } from 'react';
import adminData from './china_admin_divisions.json';

interface AdminDivision {
  adcode: string;
  name: string;
  level: 'province' | 'city' | 'district';
  lng: number;
  lat: number;
  parentCode?: string;
}

export function useAdminDivision() {
  const [provinces, setProvinces] = useState<AdminDivision[]>([]);
  const [cities, setCities] = useState<AdminDivision[]>([]);
  const [districts, setDistricts] = useState<AdminDivision[]>([]);

  useEffect(() => {
    // 初始化省份列表
    const provList = adminData.filter(d => d.level === 'province');
    setProvinces(provList);
  }, []);

  const handleProvinceChange = (provinceCode: string) => {
    const citiesList = adminData.filter(d => 
      d.level === 'city' && d.parentCode === provinceCode
    );
    setCities(citiesList);
    setDistricts([]); // 清空区县列表
  };

  const handleCityChange = (cityCode: string) => {
    const districtsList = adminData.filter(d => 
      d.level === 'district' && d.parentCode === cityCode
    );
    setDistricts(districtsList);
  };

  return {
    provinces,
    cities,
    districts,
    handleProvinceChange,
    handleCityChange
  };
}
```

### 2. 三级选择器组件

```typescript
import React, { useState } from 'react';
import { useAdminDivision } from './useAdminDivision';

export function AdminSelector() {
  const { provinces, cities, districts, handleProvinceChange, handleCityChange } = useAdminDivision();
  const [selectedProvince, setSelectedProvince] = useState('');
  const [selectedCity, setSelectedCity] = useState('');
  const [selectedDistrict, setSelectedDistrict] = useState('');

  return (
    <div className="admin-selector">
      <select 
        value={selectedProvince}
        onChange={(e) => {
          setSelectedProvince(e.target.value);
          handleProvinceChange(e.target.value);
          setSelectedCity('');
          setSelectedDistrict('');
        }}
      >
        <option value="">选择省份</option>
        {provinces.map(p => (
          <option key={p.adcode} value={p.adcode}>
            {p.name}
          </option>
        ))}
      </select>

      <select 
        value={selectedCity}
        onChange={(e) => {
          setSelectedCity(e.target.value);
          handleCityChange(e.target.value);
          setSelectedDistrict('');
        }}
        disabled={!selectedProvince}
      >
        <option value="">选择城市</option>
        {cities.map(c => (
          <option key={c.adcode} value={c.adcode}>
            {c.name}
          </option>
        ))}
      </select>

      <select 
        value={selectedDistrict}
        onChange={(e) => setSelectedDistrict(e.target.value)}
        disabled={!selectedCity}
      >
        <option value="">选择区县</option>
        {districts.map(d => (
          <option key={d.adcode} value={d.adcode}>
            {d.name}
          </option>
        ))}
      </select>
    </div>
  );
}
```

### 3. 地图集成

```typescript
import React, { useEffect, useRef } from 'react';
import adminData from './china_admin_divisions.json';

export function MapWithAdmin() {
  const mapRef = useRef(null);

  const handleLocationSelect = (adcode: string) => {
    const location = adminData.find(d => d.adcode === adcode);
    if (location && mapRef.current) {
      // 使用 Google Maps 或 Leaflet 定位
      mapRef.current.setCenter({ lat: location.lat, lng: location.lng });
      mapRef.current.setZoom(10);
    }
  };

  return (
    <div>
      <div ref={mapRef} style={{ width: '100%', height: '500px' }} />
      <button onClick={() => handleLocationSelect('110000')}>
        定位到北京市
      </button>
    </div>
  );
}
```

---

## Vue

### 1. Vue 3 Composition API

```typescript
import { ref, computed } from 'vue';
import adminData from './china_admin_divisions.json';

export function useAdminDivision() {
  const selectedProvince = ref('');
  const selectedCity = ref('');
  const selectedDistrict = ref('');

  const provinces = computed(() => 
    adminData.filter(d => d.level === 'province')
  );

  const cities = computed(() => 
    adminData.filter(d => 
      d.level === 'city' && d.parentCode === selectedProvince.value
    )
  );

  const districts = computed(() => 
    adminData.filter(d => 
      d.level === 'district' && d.parentCode === selectedCity.value
    )
  );

  return {
    selectedProvince,
    selectedCity,
    selectedDistrict,
    provinces,
    cities,
    districts
  };
}
```

### 2. Vue 组件

```vue
<template>
  <div class="admin-selector">
    <select v-model="selectedProvince">
      <option value="">选择省份</option>
      <option v-for="p in provinces" :key="p.adcode" :value="p.adcode">
        {{ p.name }}
      </option>
    </select>

    <select v-model="selectedCity" :disabled="!selectedProvince">
      <option value="">选择城市</option>
      <option v-for="c in cities" :key="c.adcode" :value="c.adcode">
        {{ c.name }}
      </option>
    </select>

    <select v-model="selectedDistrict" :disabled="!selectedCity">
      <option value="">选择区县</option>
      <option v-for="d in districts" :key="d.adcode" :value="d.adcode">
        {{ d.name }}
      </option>
    </select>
  </div>
</template>

<script setup>
import { useAdminDivision } from './useAdminDivision';

const {
  selectedProvince,
  selectedCity,
  selectedDistrict,
  provinces,
  cities,
  districts
} = useAdminDivision();
</script>
```

---

## Python

### 1. 基础使用

```python
import json

# 加载数据
with open('china_admin_divisions.json', 'r', encoding='utf-8') as f:
    admin_data = json.load(f)

# 获取所有省份
provinces = [d for d in admin_data if d['level'] == 'province']
print(f"省份总数: {len(provinces)}")

# 获取特定省份
beijing = next((d for d in admin_data if d['adcode'] == '110000'), None)
print(f"北京市: {beijing}")

# 获取北京市的城市
beijing_cities = [d for d in admin_data 
                  if d['level'] == 'city' and d['parentCode'] == '110000']
print(f"北京市的城市: {beijing_cities}")
```

### 2. 面向对象方式

```python
import json
from typing import List, Optional

class AdminDivision:
    def __init__(self, adcode: str, name: str, level: str, lng: float, lat: float, parent_code: Optional[str] = None):
        self.adcode = adcode
        self.name = name
        self.level = level
        self.lng = lng
        self.lat = lat
        self.parent_code = parent_code

class AdminDivisionDB:
    def __init__(self, json_file: str):
        with open(json_file, 'r', encoding='utf-8') as f:
            data = json.load(f)
        self.data = [AdminDivision(**d) for d in data]

    def get_provinces(self) -> List[AdminDivision]:
        return [d for d in self.data if d.level == 'province']

    def get_cities_by_province(self, province_code: str) -> List[AdminDivision]:
        return [d for d in self.data 
                if d.level == 'city' and d.parent_code == province_code]

    def get_districts_by_city(self, city_code: str) -> List[AdminDivision]:
        return [d for d in self.data 
                if d.level == 'district' and d.parent_code == city_code]

    def get_by_code(self, adcode: str) -> Optional[AdminDivision]:
        return next((d for d in self.data if d.adcode == adcode), None)

    def search_by_name(self, keyword: str) -> List[AdminDivision]:
        return [d for d in self.data if keyword in d.name]

# 使用
db = AdminDivisionDB('china_admin_divisions.json')
provinces = db.get_provinces()
beijing_cities = db.get_cities_by_province('110000')
```

### 3. Pandas 数据分析

```python
import pandas as pd

# 加载数据
df = pd.read_json('china_admin_divisions.json')

# 按级别统计
print(df['level'].value_counts())

# 获取所有省份
provinces = df[df['level'] == 'province']
print(f"省份总数: {len(provinces)}")

# 获取特定省份的城市
beijing_cities = df[(df['level'] == 'city') & (df['parentCode'] == '110000')]
print(beijing_cities)

# 统计各省的城市数量
cities_by_province = df[df['level'] == 'city'].groupby('parentCode').size()
print(cities_by_province)

# 导出到 CSV
df.to_csv('admin_divisions.csv', index=False, encoding='utf-8-sig')
```

---

## SQL

### 1. MySQL/MariaDB

```sql
-- 创建表
CREATE TABLE admin_divisions (
  id INT PRIMARY KEY AUTO_INCREMENT,
  adcode VARCHAR(6) UNIQUE NOT NULL COMMENT '行政区划代码',
  name VARCHAR(100) NOT NULL COMMENT '行政区名称',
  level ENUM('province', 'city', 'district') NOT NULL COMMENT '行政级别',
  lng DECIMAL(10, 6) NOT NULL COMMENT '经度',
  lat DECIMAL(10, 6) NOT NULL COMMENT '纬度',
  parent_code VARCHAR(6) COMMENT '上级行政区代码',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_level (level),
  INDEX idx_parent_code (parent_code),
  INDEX idx_name (name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- 查询所有省份
SELECT * FROM admin_divisions WHERE level = 'province';

-- 查询北京市的城市
SELECT * FROM admin_divisions 
WHERE level = 'city' AND parent_code = '110000';

-- 查询北京市的区县
SELECT * FROM admin_divisions 
WHERE level = 'district' AND parent_code = '110100';

-- 按名称搜索
SELECT * FROM admin_divisions WHERE name LIKE '%北京%';

-- 统计各级别的数量
SELECT level, COUNT(*) as count FROM admin_divisions GROUP BY level;
```

### 2. PostgreSQL

```sql
-- 创建表
CREATE TABLE admin_divisions (
  id SERIAL PRIMARY KEY,
  adcode VARCHAR(6) UNIQUE NOT NULL,
  name VARCHAR(100) NOT NULL,
  level VARCHAR(20) NOT NULL CHECK (level IN ('province', 'city', 'district')),
  lng DECIMAL(10, 6) NOT NULL,
  lat DECIMAL(10, 6) NOT NULL,
  parent_code VARCHAR(6),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引
CREATE INDEX idx_level ON admin_divisions(level);
CREATE INDEX idx_parent_code ON admin_divisions(parent_code);
CREATE INDEX idx_name ON admin_divisions(name);

-- 导入 JSON 数据
INSERT INTO admin_divisions (adcode, name, level, lng, lat, parent_code)
SELECT 
  data->>'adcode',
  data->>'name',
  data->>'level',
  (data->>'lng')::DECIMAL,
  (data->>'lat')::DECIMAL,
  data->>'parentCode'
FROM json_array_elements(
  pg_read_file('/path/to/china_admin_divisions.json')::json
) AS data;
```

---

## 常见场景

### 场景 1: 构建地址选择器

```javascript
// 获取用户选择的完整地址
function getFullAddress(provinceCode, cityCode, districtCode) {
  const province = adminData.find(d => d.adcode === provinceCode);
  const city = adminData.find(d => d.adcode === cityCode);
  const district = adminData.find(d => d.adcode === districtCode);
  
  return `${province?.name}${city?.name}${district?.name}`;
}

// 使用
const address = getFullAddress('110000', '110100', '110101');
console.log(address); // 输出: 北京市北京市东城区
```

### 场景 2: 地理位置验证

```javascript
// 验证坐标是否在中国范围内
function isInChina(lng, lat) {
  return lng >= 73.5 && lng <= 135.1 && lat >= 18.2 && lat <= 53.6;
}

// 查找坐标所在的行政区（最近的）
function findAdminByCoordinate(lng, lat) {
  if (!isInChina(lng, lat)) return null;
  
  return adminData
    .map(d => ({
      ...d,
      distance: Math.hypot(d.lng - lng, d.lat - lat)
    }))
    .sort((a, b) => a.distance - b.distance)[0];
}
```

### 场景 3: 数据导出和转换

```javascript
// 导出为 CSV 格式
function exportToCSV() {
  const headers = ['adcode', 'name', 'level', 'lng', 'lat', 'parentCode'];
  const csv = [
    headers.join(','),
    ...adminData.map(d => 
      headers.map(h => {
        const value = d[h];
        return typeof value === 'string' ? `"${value}"` : value;
      }).join(',')
    )
  ].join('\n');
  
  return csv;
}

// 导出为 GeoJSON 格式
function exportToGeoJSON() {
  return {
    type: 'FeatureCollection',
    features: adminData.map(d => ({
      type: 'Feature',
      properties: {
        adcode: d.adcode,
        name: d.name,
        level: d.level,
        parentCode: d.parentCode
      },
      geometry: {
        type: 'Point',
        coordinates: [d.lng, d.lat]
      }
    }))
  };
}
```

### 场景 4: 缓存和性能优化

```javascript
// 创建索引以加快查询速度
class OptimizedAdminDB {
  constructor(data) {
    this.data = data;
    this.indexByCode = new Map();
    this.indexByLevel = new Map();
    this.indexByParent = new Map();
    
    // 构建索引
    data.forEach(d => {
      this.indexByCode.set(d.adcode, d);
      
      if (!this.indexByLevel.has(d.level)) {
        this.indexByLevel.set(d.level, []);
      }
      this.indexByLevel.get(d.level).push(d);
      
      if (d.parentCode) {
        if (!this.indexByParent.has(d.parentCode)) {
          this.indexByParent.set(d.parentCode, []);
        }
        this.indexByParent.get(d.parentCode).push(d);
      }
    });
  }
  
  getByCode(code) {
    return this.indexByCode.get(code);
  }
  
  getByLevel(level) {
    return this.indexByLevel.get(level) || [];
  }
  
  getByParent(parentCode) {
    return this.indexByParent.get(parentCode) || [];
  }
}
```

---

## 最佳实践

1. **缓存数据** - 在应用启动时加载数据，避免重复读取
2. **构建索引** - 对频繁查询的字段建立索引
3. **异步加载** - 在 Web 应用中使用异步加载
4. **错误处理** - 始终检查查询结果是否为空
5. **性能测试** - 大数据量操作前进行性能测试

---

**最后更新**：2026年1月12日
