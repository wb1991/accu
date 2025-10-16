# SQL 索引优化建议

## 查询分析

该查询主要涉及员工薪资数据的关联查询，包含多表LEFT JOIN和EXISTS子查询。

## 关键性能瓶颈

### 1. 主表及关联表过滤
- 主表：`pe.T_PE_EMPLOYEE`
- 核心关联表：`PE.T_PE_EMP_ASSIGNATION`
- EXISTS子查询表：`og.T_OG_ORGANIZATION_QUERY`

### 2. 高频过滤条件
- `TENANT_CODE = 'BSTA'` (几乎所有表)
- `DELETE_FLAG = '0'` (几乎所有表)
- 员工分配类型、状态标志等

## 推荐索引方案

### 一、pe.T_PE_EMPLOYEE (员工表)
```sql
-- 主查询过滤条件索引
CREATE INDEX idx_employee_query 
ON pe.T_PE_EMPLOYEE(TENANT_CODE, DELETE_FLAG, EMP_CODE);
```

### 二、PE.T_PE_EMP_ASSIGNATION (员工分配表) ⭐ 最关键
```sql
-- 复合索引优化JOIN和WHERE条件
CREATE INDEX idx_assignation_main 
ON PE.T_PE_EMP_ASSIGNATION(
    EMP_CODE, 
    TENANT_CODE, 
    DELETE_FLAG, 
    ASSIGN_TYPE_CODE, 
    ALIVE_FLAG, 
    ON_WORK_FLAG, 
    MAIN_ASSIGN_FLAG
) INCLUDE (POST_CODE, ORG_CODE);

-- 或者分离为两个索引（根据数据分布选择）
CREATE INDEX idx_assignation_emp 
ON PE.T_PE_EMP_ASSIGNATION(EMP_CODE, TENANT_CODE, DELETE_FLAG);

CREATE INDEX idx_assignation_filter 
ON PE.T_PE_EMP_ASSIGNATION(
    TENANT_CODE, 
    DELETE_FLAG, 
    ASSIGN_TYPE_CODE, 
    ALIVE_FLAG, 
    ON_WORK_FLAG, 
    MAIN_ASSIGN_FLAG
) INCLUDE (EMP_CODE, POST_CODE, ORG_CODE);
```

### 三、pb.T_PB_SALARY_EMP_DETAIL (薪资明细表)
```sql
-- 优化薪资配置关联
CREATE INDEX idx_salary_emp_detail 
ON pb.T_PB_SALARY_EMP_DETAIL(
    EMP_CODE, 
    SALARY_CONFIG_ID, 
    TENANT_CODE, 
    DELETE_FLAG
) INCLUDE (SALARY_PAYROLL_ID);
```

### 四、og.T_OG_ORGANIZATION_QUERY (组织查询表) ⭐ EXISTS子查询优化
```sql
-- 专门优化EXISTS子查询
CREATE INDEX idx_org_query_exists 
ON og.T_OG_ORGANIZATION_QUERY(
    ORG_CODE,
    BUSINESS_AREA_ID,
    TENANT_CODE,
    DELETE_FLAG,
    sub_org_code
);

-- 或者调整顺序（如果sub_org_code过滤性更强）
CREATE INDEX idx_org_query_suborg 
ON og.T_OG_ORGANIZATION_QUERY(
    sub_org_code,
    ORG_CODE,
    BUSINESS_AREA_ID,
    TENANT_CODE,
    DELETE_FLAG
);
```

### 五、pe.T_PE_FIXED_POST (固定岗位表)
```sql
CREATE INDEX idx_fixed_post 
ON pe.T_PE_FIXED_POST(
    POST_CODE, 
    TENANT_CODE, 
    DELETE_FLAG
) INCLUDE (POST_TYPE_ID);
```

### 六、pe.T_PE_POST_TYPE (岗位类型表)
```sql
CREATE INDEX idx_post_type 
ON pe.T_PE_POST_TYPE(GUID) INCLUDE (STANDARD_POST_TYPE_ID);
```

### 七、pe.T_PE_STANDARD_POST_TYPE (标准岗位类型表)
```sql
CREATE INDEX idx_standard_post_type 
ON pe.T_PE_STANDARD_POST_TYPE(
    STANDARD_POST_TYPE_CODE, 
    TENANT_CODE, 
    DELETE_FLAG
);
```

### 八、pb.T_PB_SALARY_CONFIG (薪资配置表)
```sql
CREATE INDEX idx_salary_config 
ON pb.T_PB_SALARY_CONFIG(GUID, DELETE_FLAG) 
INCLUDE (CALC_HRAREA_CODE);
```

### 九、PB.T_PB_PAY_ORG_CAL (薪资组织日历表)
```sql
CREATE INDEX idx_pay_org_cal 
ON PB.T_PB_PAY_ORG_CAL(
    CALC_HRAREA_CODE, 
    TENANT_CODE, 
    DELETE_FLAG
);
```

### 十、OG.T_OG_ORG_FULL_NAME (组织全名表)
```sql
CREATE INDEX idx_org_full_name 
ON OG.T_OG_ORG_FULL_NAME(
    ORG_CODE, 
    BUSINESS_AREA_ID, 
    TENANT_CODE, 
    DELETE_FLAG
);
```

## 优化优先级

### 🔴 高优先级（必须创建）
1. **PE.T_PE_EMP_ASSIGNATION** 的索引 - 主要关联表，WHERE条件最多
2. **og.T_OG_ORGANIZATION_QUERY** 的索引 - EXISTS子查询性能关键

### 🟡 中优先级（强烈建议）
3. **pb.T_PB_SALARY_EMP_DETAIL** 的索引
4. **pe.T_PE_EMPLOYEE** 的索引
5. **pe.T_PE_FIXED_POST** 的索引

### 🟢 低优先级（根据性能测试决定）
6. 其他辅助表的索引

## 额外优化建议

### 1. SQL重写建议
```sql
-- 考虑将 EXISTS 改为 INNER JOIN（如果语义允许）
INNER JOIN (
    SELECT DISTINCT sub_org_code
    FROM og.T_OG_ORGANIZATION_QUERY
    WHERE ORG_CODE = 'BGTA00'
      AND BUSINESS_AREA_ID = '2'
      AND DELETE_FLAG = '0'
      AND TENANT_CODE = 'BSTA'
) op ON op.sub_org_code = ea.ORG_CODE
```

### 2. 统计信息更新
```sql
-- 定期更新关键表的统计信息
ANALYZE TABLE pe.T_PE_EMPLOYEE;
ANALYZE TABLE PE.T_PE_EMP_ASSIGNATION;
ANALYZE TABLE og.T_OG_ORGANIZATION_QUERY;
ANALYZE TABLE pb.T_PB_SALARY_EMP_DETAIL;
```

### 3. 查询提示（如果支持）
考虑添加查询提示来强制使用特定索引或JOIN顺序。

### 4. 分区建议
如果数据量很大，考虑按 `TENANT_CODE` 或时间字段进行分区。

## 验证步骤

1. **创建索引前**：记录当前执行计划和执行时间
   ```sql
   EXPLAIN ANALYZE [原查询]
   ```

2. **逐步创建索引**：先创建高优先级索引

3. **性能对比**：每次创建后测试执行时间

4. **监控索引使用**：确保索引被实际使用
   ```sql
   -- 查看索引使用情况（根据数据库类型调整）
   SELECT * FROM sys.dm_db_index_usage_stats 
   WHERE object_id = OBJECT_ID('表名');
   ```

## 注意事项

⚠️ **索引维护成本**
- 过多索引会影响INSERT/UPDATE/DELETE性能
- 定期检查未使用的索引并删除
- 考虑索引的存储空间占用

⚠️ **索引字段顺序**
- 将过滤性最强的字段放在前面
- 等值条件字段优先于范围条件字段
- 根据实际数据分布调整顺序

⚠️ **数据库版本差异**
- 不同数据库的索引语法可能不同（Oracle/MySQL/PostgreSQL/SQL Server）
- INCLUDE子句不是所有数据库都支持
- 根据实际使用的数据库调整语法
