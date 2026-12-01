# 后端
## Optional 工具处理 null

用于处理 double 等包装类型，避免 NPE。注意：Optional 处理 String 时不会处理空格问题。

```java
double total = Optional.ofNullable(a).orElse(0D)
             + Optional.ofNullable(b).orElse(0D)
             + Optional.ofNullable(c).orElse(0D);

Integer.valueOf(1).equals(finishmark)
```

---

## StringUtils 工具处理 String

### 1、判空类（最高频）

```java
StringUtils.isBlank(str);      // null, "", "   " => true
StringUtils.isNotBlank(str);
StringUtils.isEmpty(str);      // null, "" => true
StringUtils.isNotEmpty(str);
StringUtils.hasText(str)       // 判断是否有值
```

### 2、默认值

```java
StringUtils.defaultString(str);            // null -> ""
StringUtils.defaultIfBlank(str, "default");
StringUtils.defaultIfEmpty(str, "default");
```

### 3、裁剪 & 清洗

```java
StringUtils.trim(str);        // null-safe trim
StringUtils.trimToNull(str);  // "" / "   " -> null
StringUtils.trimToEmpty(str); // null -> ""
```

### 4、比较

```java
StringUtils.equals(a, b);        // null-safe
StringUtils.equalsIgnoreCase(a, b);
```

### 5、其他常见

```java
StringUtils.join(list, ",");
StringUtils.split(str, ",");
StringUtils.contains(str, "a");
```

### String 用 Objects.toString 快速去 null

> ⚠️ 注意：`Objects.toString` 会把 null 以字符串形式输出 `"null"`

```java
String machgroupuid = Objects.toString(
        wkWorksheetitemdetailPojo.getMachgroupuid(), ""
);

params.put("filterstr", StringUtils.defaultString(qpfilter));
```

### 举例

```java
this.userid = StringUtils.defaultString(loginUser.getUserid());
this.isadmin = Optional.ofNullable(loginUser.getIsadmin()).orElse(0);
this.realname = StringUtils.defaultString(loginUser.getRealname());
this.avatar = StringUtils.defaultString(loginUser.getAvatar());

this.deptid = Optional.ofNullable(loginUser.getTenantinfo())
        .map(TenantInfo::getDeptid)
        .orElse("");
```

---

## EasyPOI 导出 Excel

### 1、读取静态表格文件

```java
@ApiOperation(value = "BOM明细导出 注意必须是xls 不能xslx", notes = "导出项目、报价、BOM明细数据到模版Excel，包含8个分类Sheet页", produces = "application/json")
@RequestMapping(value = "/exportBomDetail", method = RequestMethod.GET)
@InksConfig
public void exportBomDetail(String key, HttpServletRequest request, HttpServletResponse response, @RequestParam(defaultValue = "") String tempUrl) {
    try {
        // 获得用户数据
        LoginUser loginUser = tokenService.getLoginUser(ServletUtils.getRequest());
        String tid = loginUser.getTenantid();

        // 获取报价数据
        CostQuotationPojo quotation = costQuotationService.getEntity(key, tid);
        // 获取项目主表数据
        CostProjectPojo mainProject = null;
        if (quotation != null && StringUtils.isNotBlank(quotation.getParentid())) {
            mainProject = costProjectService.getEntity(quotation.getParentid(), tid);
            if (mainProject != null) {
                // {{project.cbddatestr}} 修改时间格式 Fri Sep 19 00:00:00 CST 2025 ---> 2025-09-19
                Date cbddate = mainProject.getCbddate();
                SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
                String formattedDate = sdf.format(cbddate);
                mainProject.setCbddatestr(formattedDate);
            }
        }

        // 准备模板数据
        Map<String, Object> map = new HashMap<>();
        map.put("project", mainProject != null ? mainProject : new CostProjectPojo());
        // Modify - 返回历史报价单列表（按CBD日期降序，传入的报价单在首位）
        map.put("quotation", quotation != null
                ? getHistoricalQuotationList(quotation, tid)
                : Collections.singletonList(new CostQuotationPojo()));

        // 查询各分类的BOM明细数据 - 使用报价ID查询
        map.put("plastic", getPlasticList(key, tid));      // 塑料件
        map.put("metal", getMetalList(key, tid));          // 金属件
        map.put("electro", getElectroList(key, tid));      // 电子件
        map.put("accessory", getAccessoryList(key, tid));  // 辅料/配件
        map.put("packaging", getPackagingList(key, tid));  // 包装

        // 财务管理利润 - 完整列表和前3条单独数据
        List<CostFomPojo> fomList = getFomList(key, tid);
        map.put("fom", fomList);
        map.put("fom1", !fomList.isEmpty() ? fomList.get(0) : new CostFomPojo());
        map.put("fom2", !fomList.isEmpty() && fomList.size() > 1 ? fomList.get(1) : new CostFomPojo());
        map.put("fom3", !fomList.isEmpty() && fomList.size() > 2 ? fomList.get(2) : new CostFomPojo());

        // 加工成本按 TypeCode 分组，用于模板不同区域的数据填充
        Map<String, List<CostProcessingPojo>> processingGrouped = getProcessingListGrouped(key, tid);
        map.putAll(processingGrouped);

        // 投资成本按 TypeCode 分组，用于模板不同区域的数据填充
        Map<String, List<CostInvestmentPojo>> investGrouped = getInvestListGrouped(key, tid);
        map.putAll(investGrouped);

        // 读取classpath资源文件模版（跨平台兼容）
        TemplateExportParams exportParams;
        if (StringUtils.isBlank(tempUrl)) {
            // 从 resources/static/1039.xls 读取模板
            ClassPathResource resource = new ClassPathResource("static/1039.xls");
            // 创建临时文件以兼容 TemplateExportParams
            java.io.File tempFile = java.io.File.createTempFile("template_1039_", ".xls");
            tempFile.deleteOnExit();
            try (InputStream inputStream = resource.getInputStream();
                 java.io.FileOutputStream fos = new java.io.FileOutputStream(tempFile)) {
                byte[] buffer = new byte[8192];
                int bytesRead;
                while ((bytesRead = inputStream.read(buffer)) != -1) {
                    fos.write(buffer, 0, bytesRead);
                }
            }
            exportParams = new TemplateExportParams(tempFile.getAbsolutePath(), true);
            log.info("使用默认classpath模板: static/1039.xls (临时文件: {})", tempFile.getAbsolutePath());
        } else {
            // 使用自定义URL路径
            exportParams = new TemplateExportParams(tempUrl, true);
            log.info("使用自定义模板路径: {}", tempUrl);
        }
    }
}
```

### 2、导出文件

```java
System.out.println("最终导出map:" + JSON.toJSONString(map, true));

Workbook workbook = ExcelExportUtil.exportExcel(exportParams, map);
// 强制 Excel 打开时重新计算公式
workbook.setForceFormulaRecalculation(true);
// 后处理：将文本格式的数字转换为真实数字
convertTextNumbersToNumeric(workbook);
String fileName = "BOM明细-" + Optional.ofNullable(mainProject != null ? mainProject.getProductname() : null).orElse(quotation != null ? quotation.getId() : "未知");
POIUtil.downloadWorkbook(workbook, request, response, fileName);
```

### 3、解决 EasyPOI 模板导出，单元格文本格式导致数字计算问题

```java
/**
 * 将Workbook中所有文本格式的数字单元格转换为数值格式
 * 解决EasyPOI模板导出时，模板单元格为文本格式导致的数字计算问题
 *
 * @param workbook 待处理的工作簿
 */
private void convertTextNumbersToNumeric(Workbook workbook) {
    if (workbook == null) {
        return;
    }

    try {
        DataFormat format = workbook.createDataFormat();
        int convertedCount = 0;

        // 遍历所有sheet
        for (int i = 0; i < workbook.getNumberOfSheets(); i++) {
            Sheet sheet = workbook.getSheetAt(i);
            if (sheet == null) {
                continue;
            }

            // 遍历所有行
            for (Row row : sheet) {
                if (row == null) {
                    continue;
                }

                // 遍历所有单元格
                for (Cell cell : row) {
                    if (cell == null) {
                        continue;
                    }

                    // 只处理字符串类型的单元格
                    if (cell.getCellType() == CellType.STRING) {
                        String cellValue = cell.getStringCellValue();
                        if (StringUtils.isNotBlank(cellValue)) {
                            try {
                                // 尝试将字符串解析为数字
                                double numericValue = Double.parseDouble(cellValue.trim());

                                // 克隆原单元格样式（保留所有原样式属性）
                                CellStyle originalStyle = cell.getCellStyle();
                                CellStyle newStyle = workbook.createCellStyle();
                                newStyle.cloneStyleFrom(originalStyle);

                                // 只修改数据格式为数值格式（保留2位小数）
                                newStyle.setDataFormat(format.getFormat("0.00"));

                                // 设置数值和新样式
                                cell.setCellValue(numericValue);
                                cell.setCellStyle(newStyle);
                                convertedCount++;
                            } catch (NumberFormatException e) {
                                // 不是数字，保持原样
                            }
                        }
                    }
                }
            }
        }
        log.info("已完成文本数字转换，处理了 {} 个Sheet，转换了 {} 个单元格", workbook.getNumberOfSheets(), convertedCount);
    } catch (Exception e) {
        log.warn("文本数字转换过程中发生异常: {}", e.getMessage());
    }
}
```

### 4、导出 Excel 方法

```java
public static void downloadWorkbook(Workbook workbook, HttpServletRequest request, HttpServletResponse response, String fileName) throws IOException {
    threadLocal.remove();
    String suffix = ".xls";
    if (!(workbook instanceof HSSFWorkbook)) {
        suffix = ".xlsx";
    }

    response.setHeader("content-Type", "application/vnd.ms-excel");
    response.setHeader("Content-Disposition", "attachment;filename=\"" + getFileName(request, fileName) + suffix + "\"");
    response.setHeader("Pragma", "No-cache");
    response.setCharacterEncoding("UTF-8");
    workbook.write(response.getOutputStream());
    workbook.close();
}
```

### 5、图片处理

```java
/**
 * 查询塑料件BOM明细（包含图片）
 */
private List<CostPlasticPojo> getPlasticList(String parentId, String tenantId) {
    try {
        QueryParam queryParam = new QueryParam();
        queryParam.setTenantid(tenantId);
        queryParam.setPageSize(10000);
        queryParam.setOrderBy("rownum");
        queryParam.setOrderType(0);
        queryParam.setFilterstr(" and Cost_Plastic.Parentid='" + parentId + "'");
        if (queryParam.getOrderBy() == null || "".equals(queryParam.getOrderBy()))
            queryParam.setOrderBy("Cost_Plastic.CreateDate");
        List<CostPlasticPojo> pojolist = costPlasticService.getPageList(queryParam).getList();
        LoginUser loginUser = tokenService.getLoginUser(ServletUtils.getRequest());
        String token = loginUser.getToken();
        for (CostPlasticPojo pojo : pojolist) {
            if (StringUtils.isNotBlank(pojo.getPhoto())) {
                try {
                    List<ImageInfo> imgs =
                            JSON.parseArray(pojo.getPhoto(), ImageInfo.class);

                    if (imgs != null && !imgs.isEmpty()
                            && StringUtils.isNotBlank(imgs.get(0).getUrl())) {

                        String url = imgs.get(0).getUrl() + "?sec=" + token;
                        byte[] bytes = ImageUtils.readFile(url);

                        if (bytes != null && bytes.length > 0) {
                            ImageEntity image = new ImageEntity(bytes, 100, 100);
                            pojo.setImage(image);
                        }
                    }
                } catch (Exception e) {
                    log.error("图片加载失败, partname={}", pojo.getPartname(), e);
                }
            }
        }

        return pojolist;
    } catch (Exception e) {
        log.error("查询塑料件BOM明细失败: {}", e.getMessage(), e);
        return Collections.emptyList();
    }
}
```

### 6、Excel 表格定义

```java
@Excel(
        name = "PHOTO",
        type = 2,
        width = 25,
        height = 100
)
private ImageEntity image;
```

表格内拿取数据：

```
{{!fe:plastic t.partname}}
{{!fe:plastic t.qty}}
{{!fe:plastic t.totalcny}}
{{!fe:plastic t.totalpercentage}}
{{!fe:plastic t.image}}
{{!fe:plastic t.compoundsupplier}}
{{!fe:plastic t.compoundsupplierref}}
{{!fe:plastic t.origincountry}}
{{!fe:plastic t.rawmaterialfamily}}
{{!fe:plastic t.color}}
{{!fe:plastic t.grade}}
```

---

## 跨域配置

```java
package inks.service.sa.sot.config;

import org.springframework.boot.web.servlet.FilterRegistrationBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.Ordered;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
import org.springframework.web.filter.CorsFilter;

@Configuration
public class CorsConfig {

    @Bean
    public FilterRegistrationBean<CorsFilter> corsFilter() {
        // 创建 CORS 配置对象
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowCredentials(true);  // 允许请求携带认证信息（如 Cookies）
        config.addAllowedOriginPattern("*");  // 允许所有来源（域）访问
        config.addAllowedHeader("*");  // 允许所有请求头
        config.addAllowedMethod("*");  // 允许所有请求方法
        config.setMaxAge(1800L); // 解决跨域请求两次，预检请求的有效期，单位为秒

        // 创建基于 URL 的 CORS 配置源，并注册配置
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);

        // 创建 CORS 过滤器的注册对象
        FilterRegistrationBean<CorsFilter> bean = new FilterRegistrationBean<>(new CorsFilter(source));
        bean.setOrder(Ordered.HIGHEST_PRECEDENCE); // 设置过滤器的执行顺序为最高，确保优先执行
        return bean;
    }
}
```

---

## BeanUtils 拷贝对象过滤 null

```java
String[] nullProps = BeanUtils.getNullPropertyNames(source);
BeanUtils.copyProperties(source, target, nullProps);

public static String[] getNullPropertyNames(Object source) {
    BeanWrapper bw = new BeanWrapperImpl(source);
    return Arrays.stream(bw.getPropertyDescriptors())
            .map(PropertyDescriptor::getName)
            .filter(name -> bw.getPropertyValue(name) == null)
            .toArray(String[]::new);
}
```

---

## DTO/VO 差分

| 类型 | 用途 |
|:---|:---|
| **DTO** | 用于"层与层"之间数据传输的对象 |
| **VO** | 返回给前端或展示层的数据对象 |

---

## SpringBoot 相关通用

### 1、@ConfigurationProperties 配置 yaml 内容

```java
@Component
@ConfigurationProperties(prefix = "inks")
public class SwaggerProperties {
    /**
     * 是否启用 Swagger/Knife4j
     * 默认为 false，需要显式开启
     */
    private Boolean swagger = false;

    public Boolean getSwagger() { return swagger; }
    public void setSwagger(Boolean swagger) { this.swagger = swagger; }
}
```

yaml 中如下填写：

```yaml
inks:
  swagger: true
```

### 2、多环境配置（dev / test / prod）

```yaml
spring:
  application:
    name: sale
  profiles:
    active: dev
```

配置后读取 `application-dev.yml`

### 3、@RestControllerAdvice 统一异常处理

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(Exception.class)
    public Result<?> handle(Exception e) {
        return Result.fail(e.getMessage());
    }
}
```

- `@RestControllerAdvice`：全局 Controller 增强，专门用来做统一异常处理，返回 JSON
- `@ExceptionHandler(Exception.class)`：声明「这个方法处理哪种异常」，`Exception.class` 是兜底

### 4、JSR-303 参数校验

```java
@PostMapping("/order")
public Result<?> create(@Valid @RequestBody OrderDTO dto) {
    ...
}

public class OrderDTO {

    @NotNull(message = "用户ID不能为空")
    private Long userId;

    @Min(value = 1, message = "数量必须大于等于1")
    private Integer quantity;
}
```

| 注解 | 说明 |
|:---|:---|
| `@NotNull` | 不能为 null |
| `@NotBlank` | 不能为空字符串（**推荐用于 String**） |
| `@NotEmpty` | 集合 / 字符串不能为空 |
| `@Min` / `@Max` | 数值范围 |
| `@Size` | 长度范围 |
| `@Pattern` | 正则校验 |
| `@Email` | 邮箱 |
| `@DecimalMin` | BigDecimal 最小值 |

> ⚠️ **区别重点：**
> - String 👉 用 `@NotBlank`
> - Integer / Long 👉 用 `@NotNull` + `@Min`

### 5、@Transactional 事务
#### 参数
```java
@Transactional( 
	value = "", 
	transactionManager = "", 
	propagation = Propagation.REQUIRED, 
	isolation = Isolation.DEFAULT, 
	timeout = 30, 
	readOnly = false,
	rollbackFor = Exception.class, 
	noRollbackFor = {} 
)
```
##### value / transactionManager
指定使用哪个事务管理器。
单数据库不用配置，在多数据数据库情况下指定使用
@Transactional( transactionManager="orderTxManager" )
##### propagation（事务传播行为）
加入事务 = 当前方法不自己创建新的事务，而是使用调用方已经开启的那个事务。多个方法共享同一个事务边界。是指加入同一个数据库连接

| 值             | 含义                              |
| ------------- | ------------------------------- |
| REQUIRED      | 加入已有事务，没有则创建（默认）                |
| REQUIRES_NEW  | 创建新事务，暂停旧事务，适合操作日志、审计记录、消息记录    |
| SUPPORTS      | 有事务加入，没有事务普通执行，适合查询方法。          |
| NOT_SUPPORTED | 暂停事务，无事务执行，存在事务时暂停，然后执行方法，避免长事务 |
| MANDATORY     | 必须存在事务，必须有事务，否则抛异常              |
| NEVER         | 必须不存在事务，必须没有事务，否则抛异常            |
| NESTED        | 嵌套事务，如下层事务失败回滚下层，上层继续           |
##### 三、isolation（事务隔离级别）

| 值                | 说明                           |
| ---------------- | ---------------------------- |
| DEFAULT          | 数据库默认                        |
| READ_UNCOMMITTED | 读未提交，高性能，但是会出现脏读、不可重复读、幻读    |
| READ_COMMITTED   | 读已提交，解决脏读、但是会出现不可重复读、幻读      |
| REPEATABLE_READ  | 可重复读，解决脏读、不可重复读，MYSQL默认使用    |
| SERIALIZABLE     | 串行化，最隔离，所有事务排队，解决全部问题，但是性能最低 |
###### 脏读（Dirty Read）
一个事务读取到了另一个事务**还没有提交的数据**。
![](static/dirtryread.png)
READ_UNCOMMITTED可能产生，其他不会

###### 不可重复读（Non-Repeatable Read）
一个事务内，同一条数据读取两次，结果不一样。**同一条数据，值变化了**
![](static/repeatable.png)

###### 幻读（Phantom Read）
一个事务两次查询同一个范围，返回的记录数量不同。
![](static/phantomRead.png)

|问题|关注点|例子|
|---|---|---|
|脏读|数据内容|读到了别人未提交的数据|
|不可重复读|同一行数据变化|同一条记录值改变|
|幻读|数据数量变化|查询结果多了一行|

|隔离级别|脏读|不可重复读|幻读|
|---|---|---|---|
|READ_UNCOMMITTED|❌可能|❌可能|❌可能|
|READ_COMMITTED|✅解决|❌可能|❌可能|
|REPEATABLE_READ|✅解决|✅解决|部分解决|
|SERIALIZABLE|✅解决|✅解决|✅解决|
脏读： 看到了别人没提交的数据 （数据真假问题） 
不可重复读： 同一条数据前后不一样 （数据修改问题） 
幻读： 同一个条件查询，数量变了 （数据新增删除问题）
##### timeout（事务超时时间）
事务超出时间后回滚，默认由数据库决定TIMEOUT_DEFAULT
##### readOnly（只读）
默认false，允许增删改，开启true后只查询，减少数据库检查，关闭Hibernate脏检查，不禁止修改
##### rollbackFor（回滚异常）
Spring默认只回滚RuntimeException Error，比如Exception（）不回滚
改为@Transactional( rollbackFor = Exception.class )后所有异常都回滚，常用
##### rollbackForClassName
@Transactional( rollbackForClassName="java.lang.Exception" )等价rollbackFor=Exception.class

| 方式                   | 优点    |
| -------------------- | ----- |
| rollbackFor          | 编译检查  |
| rollbackForClassName | 动态字符串 |

一般不用。

##### noRollbackFor（不回滚）
控制哪些异常不回滚，noRollbackFor = BusinessException.class
##### 优先级关系
@Transactional( 
	propagation = Propagation.REQUIRED, 
	isolation = Isolation.READ_COMMITTED, 
	timeout = 10, 
	readOnly = false, 
	rollbackFor = Exception.class
)
执行顺序如下
![](static/rollback.png)

---

## JSON 序列化时字段是否输出

对象转 JSON 时，为 null 的字段不序列化（不出现在 JSON 里）：

```java
@JsonInclude(JsonInclude.Include.NON_NULL)
private Double amount;

// 这个类里 所有字段 都生效
@JsonInclude(JsonInclude.Include.NON_NULL)
public class UserDTO {
    private String name;
    private Integer age;
}
```

---

## @RequestParam 注解

- `defaultValue` 使用时可省略 `required = false`
- 简单参数：写 `@RequestParam` 更规范
- JSON 请求体：必须用 `@RequestBody`

```java
// 参数名映射
@RequestParam("git_url") String gitUrl

// 默认值
@RequestParam(defaultValue = "master") String branch

// required 是否必须
@RequestParam(required = false)

// 可替换写法
@RequestParam(required = false, defaultValue = "master") String branch
// 等价于
@RequestParam(defaultValue = "master") String branch
```

---

## Mapper 层 @Param 注解

JDK8 编译时加了 `-parameters` 参数后 Java 会在字节码里保留方法参数真实名称，MyBatis 就能通过反射拿到。

| 情况 | 参数名称 |
|:---|:---|
| 单个参数 | 任意名称都可 |
| 多个参数无 @Param | param1, param2 |
| 多个参数有 @Param | 指定名称 |
| Map 参数 | key 就是参数名 |
| 对象参数 | 属性名 |

---

## JAVA 发送 HTTP 请求

### GET 请求

```java
String apiUrl = String.format(
        "https://gitee.com/api/v5/repos/%s/%s/contents/%s?access_token=%s&ref=%s",
        owner, repo, path, token, branch
);

RestTemplate restTemplate = new RestTemplate();

ResponseEntity<Map> response =
        restTemplate.getForEntity(apiUrl, Map.class);

Map body = response.getBody();

if (body == null) {
    throw new RuntimeException("远程文件不存在");
}
```

### POST 请求

```java
String apiUrl = String.format(
        "https://gitee.com/api/v5/repos/%s/%s/contents/%s?access_token=%s&ref=%s",
        owner, repo, path, token, branch
);
RestTemplate restTemplate = new RestTemplate();

// 1️⃣ 请求体
Map<String, Object> body = new HashMap<>();
body.put("name", "demo");

// 2️⃣ 请求头
HttpHeaders headers = new HttpHeaders();
headers.setContentType(MediaType.APPLICATION_JSON);

// 3️⃣ 封装成 HttpEntity
HttpEntity<Map<String, Object>> entity =
        new HttpEntity<>(body, headers);

// 4️⃣ 发请求
ResponseEntity<Map> response =
        restTemplate.exchange(
                apiUrl,
                HttpMethod.POST,
                entity,
                Map.class
        );
```

---

## JAVA 函数式编程（Stream）写法举例

### 基础语法

**1️⃣ 创建流**

```java
list.stream()
array.stream()
Stream.of(1, 2, 3)
```

**2️⃣ 中间操作（不产生结果）**

| 操作 | 说明 |
|:---|:---|
| `filter` | 过滤 `.filter(x -> x > 10)` |
| `map` | 映射（转换）`.map(x -> x.getName())` 把对象转换成别的对象 |
| `flatMap` | 扁平化，常用于 `List<List<T>>` → `List<T>` |
| `distinct` | 去重 |
| `sorted` | 排序 `.sorted(Comparator.comparing(User::getAge))` |
| `limit` | 截断 `.limit(5)` |
| `skip` | 跳过 `.skip(10)` |

**3️⃣ 终止操作（产生结果）**

| 操作 | 说明 |
|:---|:---|
| `collect` | `.collect(Collectors.toList())` / `.toSet()` / `.toMap()` / `.groupingBy()` / `.partitioningBy()` |
| `forEach` | `.forEach(System.out::println)` |
| `count` | `.count()` |
| `anyMatch` | 只要有一个满足就 true |
| `allMatch` | 全部满足才 true |
| `noneMatch` | 全不满足才 true |
| `findFirst` | 返回 Optional |
| `findAny` | 返回 Optional |
| `max` / `min` | `.max(Comparator.comparing(User::getAge))` |

### 示例数据类

```java
class MatBomdetailPojo {
    private String goodsid;
    private String materialid;
    private Integer qty;
    private Integer status; // 1=启用 0=禁用
    private String deptId;
}
```

### 1、过滤 + 转换

只要启用状态的 BOM，返回 materialid 列表：

```java
List<String> materialIds =
        bomList.stream()
                .filter(item -> item.getStatus() == 1)
                .map(MatBomdetailPojo::getMaterialid)
                .collect(Collectors.toList());
```

### 2、转 Map

根据 materialid 建立快速索引：

```java
Map<String, MatBomdetailPojo> materialMap =
        bomList.stream()
                .collect(Collectors.toMap(
                        MatBomdetailPojo::getMaterialid,
                        item -> item
                ));

// 防止 key 重复（企业必写）
Map<String, MatBomdetailPojo> materialMap =
        bomList.stream()
                .collect(Collectors.toMap(
                        MatBomdetailPojo::getMaterialid,
                        item -> item,
                        (oldValue, newValue) -> newValue
                ));
```

### 3、分组（统计场景）

按部门分组：

```java
Map<String, List<MatBomdetailPojo>> deptGroup =
        bomList.stream()
                .collect(Collectors.groupingBy(
                        MatBomdetailPojo::getDeptId
                ));
// { "D01": [obj1, obj2], "D02": [obj3] }

// 统计每个部门多少条 BOM
Map<String, Long> deptCount =
        bomList.stream()
                .collect(Collectors.groupingBy(
                        MatBomdetailPojo::getDeptId,
                        Collectors.counting()
                ));
// { "D01": 5, "D02": 3 }
```

### 4、过滤 + 排序 + 限制数量

取启用状态，按数量倒序，取前 5 条：

```java
List<MatBomdetailPojo> top5 =
        bomList.stream()
                .filter(item -> item.getStatus() == 1)
                .sorted((a, b) -> b.getQty() - a.getQty())
                .limit(5)
                .collect(Collectors.toList());
```

### 5、数据扁平化

```java
// List<List<MatBomdetailPojo>> nestedList;
List<MatBomdetailPojo> flatList =
        nestedList.stream()
                .flatMap(List::stream)
                .collect(Collectors.toList());
```

### 6、判断是否存在

```java
boolean exists =
        bomList.stream()
                .anyMatch(item ->
                        Objects.equals(item.getMaterialid(), "M001"));
```

### 7、查找第一条（替代 for + break）

```java
Optional<MatBomdetailPojo> first =
        bomList.stream()
                .filter(item -> item.getStatus() == 1)
                .findFirst();
```

### 8、求和

```java
int totalQty =
        bomList.stream()
                .filter(item -> item.getQty() != null)
                .mapToInt(MatBomdetailPojo::getQty)
                .sum();
```

### 9、综合举例（分组内排序）

> 只要启用状态 → 去掉当前 goodsid → 按 dept 分组 → 每组按 qty 倒序排序

```java
Map<String, List<MatBomdetailPojo>> result =
        bomList.stream()
                .filter(item -> item.getStatus() == 1)
                .filter(item -> !Objects.equals(item.getGoodsid(), goodsid))
                .collect(Collectors.groupingBy(
                        MatBomdetailPojo::getDeptId,
                        Collectors.collectingAndThen(
                                Collectors.toList(),
                                list -> list.stream()
                                        .sorted((a, b) -> b.getQty() - a.getQty())
                                        .collect(Collectors.toList())
                        )
                ));
```

### 10、举例：查出 ids

```java
List<MatPacksnPojo> lst = matPacksnMapper.getPageList(queryParam);
Set<String> goodsIds = lst.stream().map(MatPacksnPojo::getGoodsid).collect(Collectors.toSet());
```

---

## JAVA JSON 拆分

```java
// 解析前端传入的 JSON
JSONObject requestJson = JSONObject.parseObject(json);

// 获取参数
String api = (String) requestJson.get("api");
String callback = (String) requestJson.get("callback");
String authcode = (String) requestJson.get("authcode");
Object queryParams = requestJson.get("queryParam");
```

---

## SpringUtil 说明使用

静态方法无法调用 RedisService Spring 实例，使用 SpringUtil 临时救场（当你没法使用 `@Autowired` 或 `@Resource` 时）。

```java
public static List<JSONObject> getImportTemplatesFromRedis(LoginUser loginUser, String id) {
    String keyPrefix = getImportTemplateKeyPrefix(loginUser.getTenantid());
    // 静态方法无法调用RedisService Spring实例，使用SpringUtil
    RedisService redisService = SpringUtil.getBean(RedisService.class);
}
```

---

## 线程的基础使用方式

### 1、多线程日志打印

> 下载文件需要5秒，日志打印需要1秒，要求日志打印在下载完成之前完成

```java
public static void main(String[] args) {
    new Thread(() -> {
        download();
    }).start();

    printLog();
}

public static void download() {
    try {
        System.out.println("开始下载");
        Thread.sleep(5000);
        System.out.println("下载完成");
    } catch (Exception e) { }
}

public static void printLog() {
    System.out.println("打印日志");
}
```

### 2、多线程下载

> 单线程：每个任务3秒，串行共9秒
> 多线程：每个任务3秒，并行共3秒

```java
public static void main(String[] args) throws Exception {
    // 单线程下载，每个任务需要3秒钟，串行执行总共需要9秒钟
    task("任务1");
    task("任务2");
    task("任务3");

    System.out.println("-----------------------------多线程开始-----------------------------");

    // 多线程下载，每个任务需要3秒钟，并行执行总共只需要3秒钟
    new Thread(() -> task2("任务1")).start();
    new Thread(() -> task2("任务2")).start();
    new Thread(() -> task2("任务3")).start();
}

public static void task(String name) throws Exception {
    System.out.println(name + "开始");
    Thread.sleep(3000);
    System.out.println(name + "结束");
}

public static void task2(String name) {
    try {
        System.out.println(name + "开始");
        Thread.sleep(3000);
        System.out.println(name + "结束");
    } catch (Exception e) { }
}
```

### 3、线程池的基础说明

```java
public static void main(String[] args) {
    // 创建线程池，创建一个固定3个线程的线程池
    ExecutorService pool = Executors.newFixedThreadPool(3);

    // 总共有5个任务
    for (int i = 1; i <= 5; i++) {
        // Lambda 里只能使用最终变量
        int num = i;
        // 把任务交给线程池执行
        pool.execute(() -> {
            System.out.println(
                    Thread.currentThread().getName()
                            + " 执行任务 "
                            + num);
            try {
                Thread.sleep(2000);
            } catch (Exception e) { }
        });
    }
    // 关闭线程，线程池不再接收新任务
    pool.shutdown();
}
```

---

## Lambda 表达式基础使用示例

```java
public static void main(String[] args) {
    Consumer<String> consumer = new Consumer<String>() {
        @Override
        public void accept(String s) {
            System.out.println(s);
        }
    };
    Consumer<String> consumer2 = s -> System.out.println(s);
    Consumer<String> consumer3 = System.out::println;

    consumer.accept("22222");
    consumer2.accept("22222");
    consumer3.accept("22222");

    List<Integer> objects = new ArrayList<>(Arrays.asList(2, 1, 3, 4));
    objects.sort(Comparator.comparingInt(a -> a));
    objects.forEach(System.out::println);
}
```

---

## Java 中各个时间方法总结

| 类型 | 示例 | 包含内容 | 推荐场景 |
|:---|:---|:---|:---|
| `Date` | 2026-06-05 16:35:20 | 日期+时间 | 兼容旧代码，SimpleDateFormat 线程不安全 |
| `LocalDate` | 2026-06-05 | 只有日期 | 检查日期、生效日期 |
| `LocalTime` | 16:35:20 | 只有时间 | 预警时间点、班次 |
| `LocalDateTime` | 2026-06-05 16:35:20 | 日期+时间 | 创建时间、触发时间（**推荐**） |

---

## Map 的常见方法

### merge

```java
Map<String, Integer> userCountMap = new HashMap<>();
userCountMap.merge("U001", 2, Integer::sum);
userCountMap.merge("U001", 3, Integer::sum);
userCountMap.merge("U001", 4, Integer::sum);
// U001 = 2 → 2+3=5 → 5+4=9
// { "U001": 9 }

// 等价写法
userCountMap.put(
    userId,
    userCountMap.getOrDefault(userId, 0) + hitCount
);
```

### put() 和 putIfAbsent()

- `put()`：如果 key 存在则覆盖
- `putIfAbsent()`：如果 key 不存在则新增，存在则保留不覆盖

### getOrDefault()

不存在返回默认值：

```java
Integer value = map.getOrDefault("B", 0);
```

### containsKey() 和 containsValue()

```java
if (map.containsKey("A")) { /* 存在 */ }

// containsValue 效率较低，需要遍历
map.containsValue(10);
```

### computeIfAbsent 和 computeIfPresent

```java
// 分组：{ IT=[张三] }
Map<String, List<String>> map = new HashMap<>();
map.computeIfAbsent("IT", k -> new ArrayList<>()).add("张三");

// 如果存在则计算：A = 原值 + 10
map.computeIfPresent("A", (k, v) -> v + 10);
```

### forEach() 遍历和 entrySet() 遍历

```java
map.forEach((k, v) -> {
    System.out.println(k + "=" + v);
});



// entrySet 效率最高
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + "=" + entry.getValue());
}
```

## str字符串分隔改为数组
```java
String idStr = this.matGoodsMapper.getToolGoodsIds(key, tid);  
Set<String> ids = new HashSet<>();  
if (idStr != null && !idStr.isEmpty()) {  
    ids.addAll(Arrays.stream(idStr.split(","))  
            .map(String::trim)  
            .filter(s -> !s.isEmpty())  
            .collect(Collectors.toSet()));  
}  
return matGoodsMapper.getListByIdsBatch(ids, tid);
```
## AOP相关
#### 1、切点说明，execution表示按照方法匹配
常见可选 
**execution()**  execution( 修饰符 返回值 包.类.方法(参数) )
**within()**  根据类/包匹配，比如@Pointcut("within(com.xxx.service..*)")下面所有类的所有方法
**@annotation()**  被某个注解标记的方法 ，常是用于权限，日志
```java
//定义
@Target(ElementType.METHOD) @Retention(RetentionPolicy.RUNTIME) public @interface LoginCheck { }

//使用
@LoginCheck
public User getUser(){

}

//AOP
@Pointcut("@annotation(com.xxx.LoginCheck)") public void loginCheck(){}


```
**args()** 根据方法参数类型匹配，比如@Pointcut("args(User,String)") public void userParam(){}
用于匹配参数是User的方法，比如public void save(User user,String name)

---

```java
/** 切点：所有 controller 包下的 public 方法 */ 
// 切点表达式， 定义哪些方法需要被拦截
// 第一个*表示返回任意值，后续是包路径，两个点表示匹配下面的任意子包
// 双.后面的*表示任意类名，.*表示方法名，(..)表示任意参数
@Pointcut("execution(public * zzz.service.forum.controller..*.*(..))")  
public void controllerLayer() {  
}
```
上述表达式是指：拦截 zzz.service.forum.controller 包及其子包下面所有 Controller 类的所有 public 方法，无论返回值和参数。

**controllerLayer**方法相当于定义了一种类型，下方为使用  
```java
@Around("controllerLayer()")  
public Object around(ProceedingJoinPoint joinPoint) throws Throwable {

try {  
//执行原方法
    return joinPoint.proceed();  
} finally {  
    UserContext.clear();  
}

}
```
---
#### 通知类型（Advice）的区分
常见的通知类型（Advice）主要有 **5 种**：

| 类型   | 注解                | 执行时机                 | 是否能阻止目标方法执行 | 是否能获取返回值 | 是否能捕获异常 |
| ---- | ----------------- | -------------------- | ----------- | -------- | ------- |
| 前置通知 | `@Before`         | 目标方法执行**之前**         | ❌ 可以抛异常阻止   | ❌        | ❌       |
| 后置通知 | `@After`          | 目标方法执行**之后**（无论成功失败） | ❌           | ❌        | ❌       |
| 返回通知 | `@AfterReturning` | 目标方法**正常返回之后**       | ❌           | ✅        | ❌       |
| 异常通知 | `@AfterThrowing`  | 目标方法**抛异常之后**        | ❌           | ❌        | ✅       |
| 环绕通知 | `@Around`         | 包围目标方法执行（前后都有）       | ✅           | ✅        | ✅       |
##### 1. `@Before` 前置通知
执行目标方法之前调用。
不能拿到：
- 返回值
- 异常信息
但是可以：
- 获取方法名
- 获取参数
比如joinPoint.getSignature().getName();，常用于权限检查、参数校验、请求日志
```java
@Before("controllerLayer()") 
public void before(JoinPoint joinPoint) { 
	System.out.println("方法执行前"); 
}
```
---
##### 2. `@After` 后置通知
无论是否成功异常都会进入，常用于清理资源、释放锁、关闭资源
```java
@After("controllerLayer()") 
public void after(){ 
	System.out.println("结束"); 
}
```
---
##### `3、@AfterReturning` 返回通知
只有成功后会进入，比如throw new Exception()后 不进入
常用场景：记录操作日志、数据脱敏、统计成功次数
```java
@AfterReturning( pointcut="controllerLayer()", returning="result" ) 
public void afterReturning(Object result){ 
	System.out.println(result); 
}
```
---
##### 4、`@AfterThrowing` 异常通知
只有异常时会进入，正常返回时不进入
常用场景：异常日志、告警、异常统计
```java
@AfterThrowing( pointcut="controllerLayer()", throwing="e" ) 
public void error(Exception e){ 
	log.error(e.getMessage()); 
}
```
---
##### 5、`@Around` 环绕通知
joinPoint.proceed();为方法执行，常用场景：登录鉴权、接口耗时统计、事务控制、缓存处理
```java
@Around("controllerLayer()") 
public Object around( ProceedingJoinPoint joinPoint ) throws Throwable { 
	System.out.println("执行前"); 
	Object result = joinPoint.proceed();
	System.out.println("执行后"); 
	return result; 
}
```
## WebSocket说明
```java
@Configuration  
@EnableWebSocket  
public class WebSocketConfig implements WebSocketConfigurer {  
  
    @Resource  
    private ChatWebSocketHandler chatHandler;  
  
    @Resource  
    private NotifyWebSocketHandler notifyHandler;  
  
    @Override  
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {  
        registry.addHandler(chatHandler, "/ws/chat")  
                .setAllowedOrigins("*");  
        // 用户通知通道：私信等实时推送  
        registry.addHandler(notifyHandler, "/ws/notify")  
                .setAllowedOrigins("*");  
    }  
}
```
## 常用递归处理父 ID

```java
if (StringUtils.isNotBlank(uidgroupguid)) {
    List<MatGroupPojo> list = this.matGoodsService.getAllGroupGuid(loginUser.getTenantid());
    HashSet<String> ids = new HashSet<>();
    findChildren(uidgroupguid, list, ids);
    qpfilter += " AND Mat_Goods.UidGroupGuid IN ('" + String.join("','", ids) + "')";
}

// 递归查所有子节点
public void findChildren(String parentId, List<MatGroupPojo> list, Set<String> ids) {
    ids.add(parentId);
    for (MatGroupPojo group : list) {
        if (parentId.equals(group.getParentid())) {
            findChildren(group.getId(), list, ids);
        }
    }
}
```
## Redisson redis锁的使用
Redisson 是 Redis 官方推荐生态中的 Java 客户端之一，它对 Redis 进行了高级封装。
- 加锁 解锁  锁续期  锁重入 锁竞争等待 异常释放
```java
<!--    Redisson 分布式锁(RLock)    -->  
<dependency>  
    <groupId>org.redisson</groupId>  
    <artifactId>redisson</artifactId>  
    <version>3.23.4</version>  
</dependency>
```
Redisson 会自动读取 Spring Redis 配置。
```yaml
spring: 
	redis: 
		host: 127.0.0.1 
		port: 6379
```

```java
String key = "quickOutput:" + quickWipqtyPojo.getWipid() + ":" + quickWipqtyPojo.getWpid();  
// 获取Redisson分布式锁  
RLock rLock = redissonClient.getLock(key);
try {
	// 尝试加锁，不等待；watchdog自动续期，防止死锁  
	locked = rLock.tryLock(0, TimeUnit.SECONDS);  
	if (!locked) {  
	    return R.fail("接口繁忙，请稍后再试！");  
	}  
} finally {  
    // 延迟1秒后释放锁，确保事务提交完成  
    if (locked) {  
        Thread.sleep(1000);  
        if (rLock.isHeldByCurrentThread()) {  
            rLock.unlock();  
        }  
    }  
}
```
## @Async和线程池
**异步线程无法继承当前线程事务。**
#### 区别表

| 对比项     | 手动线程池（ThreadPoolExecutor）         | @Async       |
| ------- | --------------------------------- | ------------ |
| 本质      | Java线程池API                        | Spring异步调用机制 |
| 控制方式    | 手动提交任务                            | 注解触发异步       |
| 调用方式    | `executor.execute()` / `submit()` | 方法加 `@Async` |
| 依赖      | JDK                               | Spring       |
| 是否需要线程池 | 需要自己创建                            | 默认有，也可以指定    |
| 线程生命周期  | 自己管理                              | Spring管理     |
| 灵活性     | ⭐⭐⭐⭐⭐                             | ⭐⭐⭐          |
| 简洁性     | ⭐⭐⭐                               | ⭐⭐⭐⭐⭐        |
| 适合批量任务  | ✅非常适合                             | 一般           |
| 适合简单异步  | 一般                                | ✅非常适合        |
#### @Async
![](static/mrp.png)
```java
@EnableAsync
@Configuration
public class AsyncConfig {


@Bean("mrpExecutor")
public Executor mrpExecutor(){

    ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

    executor.setCorePoolSize(10);
    executor.setMaxPoolSize(20);
    executor.initialize();

    return executor;
}

}

// 使用
@Async("mrpExecutor") 
public void pullMrpitem(){

}
```
#### 手动线程池
支持使用AtomicInteger原子自增判断
AtomicInteger counter = new AtomicInteger(0); // 用于计数已处理的任务数量
线程池内int currentCount = counter.incrementAndGet(); // 增加计数器
```java
//创建
ThreadPoolExecutor executor = new ThreadPoolExecutor( 10, 20, 60, TimeUnit.SECONDS, new LinkedBlockingQueue<>(1000) );

//原子计数
AtomicInteger counter = new AtomicInteger(0); // 用于计数已处理的任务数量

//提交任务
for (WkMrpitemPojo wkMrpitemPojo : mrpItemMergeList) {  
    // 提交任务到线程池  
    executor.execute(() -> {  
        pullMrpitem();  
        int currentCount = counter.incrementAndGet(); // 增加计数器  
        
        PrintColor.zi("已处理任务数量：" + currentCount + " / " + size);
        
        // 更新Redis中的进度信息 避免频繁更新，每50次  
        if (currentCount % 50 == 0 || currentCount == size) {  
            missionMsg.put("finish", currentCount);  
            this.redisService.setCacheObject(state_redisKey
            , missionMsg, 10L, TimeUnit.MINUTES);  
        }  
    });  
}

```
## `ConcurrentHashMap`实现spring缓存
private final Map<String, Map<String, String>> configCache = new ConcurrentHashMap<>();

定义的是一个**基于内存的本地缓存（Local Cache）**，具体来说是：

> 使用 `ConcurrentHashMap` 实现的线程安全二级 Map 缓存。
### 和 Redis 的区别

|      | ConcurrentHashMap |  Redis  |
| :--: | :---------------: | :-----: |
|  位置  |       JVM内存       |  独立服务   |
|  速度  |        最快         |   较快    |
|  共享  |       单实例共享       |  多实例共享  |
| 重启丢失 |         是         | 否(可持久化) |
|  适合  |      配置、小数据       |  分布式缓存  |
| 网络开销 |         无         |    有    |
本质是：

> **把经常读取、变化不频繁的数据加载到当前应用 JVM 内存中，通过两层 Map 快速查询。**

| 级别   | 位置    | 速度  |
| ---- | ----- | --- |
| 一级缓存 | JVM   | 最快  |
| 二级缓存 | Redis | 快   |
| 三级缓存 | DB    | 慢   |
可使用JVM + Redis + 数据库组合
JVM读不到去读redis，redis读不到去读DB，如果有则同步上一级
#### 使用举例
```java
private final Map<String, Map<String, String>> configCache = new ConcurrentHashMap<>();
//检查缓存是否存在，不存早则读取DB回写
// 检查缓存是否有效  
if (!forceRefresh && isCacheValid(cacheKey)) {  
    log.debug("从缓存获取OSS配置, tenantId: {}", tenantId);  
    return configCache.get(cacheKey);  
}  
  
// 从数据库获取配置  
Map<String, String> config = loadConfigFromDatabase(tenantId);  
  
// 更新缓存  
configCache.put(cacheKey, config);


```
使用configCache.clear();清除缓存

## java精度问题相关
BigDecimal表示二进制浮点数
不要直接 new BigDecimal(double)，应该new BigDecimal(string)否则会出现精度问题
或者BigDecimal a = BigDecimal.valueOf(0.1);
### BigDecimal加减乘除
```java
//   add() subtract() multiply() divide()
BigDecimal a = new BigDecimal("10.50"); 
BigDecimal b = new BigDecimal("2.00");

a.add(b);

a.subtract(b);

a.multiply(b);

a.divide(b);


```
不指定舍入规则，要求结果必须是**有限小数**。比如
new BigDecimal("10") .divide(new BigDecimal("3"));
会抛出异常ArithmeticException: Non-terminating decimal expansion

divide除法指定小数位和舍入方式
a.divide(b, 4, RoundingMode.HALF_UP)

| RoundingMode  | 中文名称     | 规则                    | 正数示例 `1.235 → 保留2位` | 负数示例 `-1.235 → 保留2位` | 常见场景              |
| ------------- | -------- | --------------------- | ------------------- | -------------------- | ----------------- |
| `UP`          | 远离 0 舍入  | 只要有非 0 小数就进位          | `1.24`              | `-1.24`              | 很少使用              |
| `DOWN`        | 向 0 舍入   | 直接截断，不进位              | `1.23`              | `-1.23`              | 截断数量              |
| `CEILING`     | 向正无穷     | 向更大的方向舍入              | `1.24`              | `-1.23`              | 上取整               |
| `FLOOR`       | 向负无穷     | 向更小的方向舍入              | `1.23`              | `-1.24`              | 下取整               |
| `HALF_UP`     | **四舍五入** | `5` 及以上进位             | **`1.24`**          | **`-1.24`**          | **最常用，金额/BOM/数量** |
| `HALF_DOWN`   | 五舍六入     | 正好 `5` 不进位，超过 `5` 才进位 | `1.23`              | `-1.23`              | 较少使用              |
| `HALF_EVEN`   | 银行家舍入    | 正好 `5` 时向偶数位靠拢        | `1.24`              | `-1.24`              | 金融/统计             |
| `UNNECESSARY` | 不允许舍入    | 必须能够精确表示，否则抛异常        | 异常                  | 异常                   | 强制精确计算            |

new BigDecimal("123.4500") .stripTrailingZeros();    stripTrailingZeros()方法去除末尾无意义的0，可能变成科学计数法形式

compareTo判断数值的大小

| 内容                 | 含义         | 示例                           |
| ------------------ | ---------- | ---------------------------- |
| BigDecimal         | 精确十进制计算    | `new BigDecimal("10.25")`    |
| precision          | 有效数字总数     | `123.45 → 5`                 |
| scale              | 小数位数       | `123.45 → 2`                 |
| setScale           | 调整小数位      | `123.456 → 123.46`           |
| RoundingMode       | 舍入规则       | `HALF_UP`                    |
| divide             | 除法         | `a.divide(b, 4, HALF_UP)`    |
| compareTo          | 数值比较       | `a.compareTo(b)`             |
| equals             | 数值+scale比较 | `1.0 != 1.00`                |
| stripTrailingZeros | 去掉末尾0      | `1.2300 → 1.23`              |
| valueOf            | 推荐从基本类型转换  | `BigDecimal.valueOf(double)` |

---
## RabbitMQ

> MQ（Message Queue，消息队列）：用一条队列把「发消息的」和「处理消息的」隔开——生产者只管把消息丢进去，消费者按自己的节奏取出来处理。
> 解决三件事：**异步**（慢操作挪到后台，用户不用等）、**解耦**（上下游互不认识，加需求只改订阅方）、**削峰**（请求先排队，数据库按自己的速度消费）。

可运行 demo：`0-other\rabbit-demo`（Spring Boot 2.5.3 + spring-boot-starter-amqp，带网页演示台，边点按钮边看控制台日志）。

### 1、核心概念与流转关系

```text
生产者 Producer ──发消息──> 交换机 Exchange ──按绑定规则──> 队列 Queue ──取消息──> 消费者 Consumer
                                │
                          绑定 Binding（routingKey → 队列）
```

| 概念             | 快递类比  | 说明                                          |
| -------------- | ----- | ------------------------------------------- |
| Producer 生产者   | 寄件人   | 发消息的一方，发完通常就不管了                             |
| Message 消息     | 包裹    | = body（消息体）+ headers（属性与自定义头，如 TTL、fail 标记） |
| Exchange 交换机   | 分拣中心  | 消息的第一站，**自己不存货**，只按绑定规则分发                   |
| Binding 绑定     | 分拣规则表 | 队列向交换机声明「这类消息给我」                            |
| RoutingKey 路由键 | 地址    | 生产者发消息时带的标签，交换机拿它对照绑定规则                     |
| Queue 队列       | 货架    | 真正存消息的地方，先进先出；**一条消息只会被一个消费者取走**            |
| Consumer 消费者   | 收件人   | `@RabbitListener` 监听队列，来一条处理一条              |
| Ack 确认         | 签收    | 消费者回执“处理完了”，Broker 才删消息；没 ack 的消息可以重新投递     |

要点：**交换机不存消息，队列才存**；想让「大家都收到」不是靠消费者复制，而是**绑多个队列**（fanout）。
交换机 4 种类型：

| 类型      | 规则                               | 记忆                     |
| ------- | -------------------------------- | ---------------------- |
| fanout  | 无视 routingKey，绑了就发（消息复制给每个队列）    | 大喇叭广播                  |
| direct  | routingKey 与 bindingKey **完全相等** | 精确投递                   |
| topic   | 支持 `*`（一个词）、`#`（零或多个词）通配         | 模糊匹配，`order.#` 收所有订单消息 |
| headers | 按消息头匹配，性能差                       | 知道有这东西就行               |

### 2、Spring Boot 接入

队列/交换机用 `QueueBuilder` / `ExchangeBuilder` 声明成 `@Bean`，应用启动连上 Broker 时由内置的 RabbitAdmin **自动创建**，不用去管理台手动建。

```java
@Bean
public Queue helloQueue() {
    return QueueBuilder.durable("demo.hello.queue").build();   // durable：队列持久化，重启不丢
}

@Bean
public Binding bindError() {
    return BindingBuilder.bind(directQueueError()).to(directExchange()).with("error");
}
```

```java
// 发送：exchange 传 "" 表示走默认交换机，此时 routingKey 写队列名 = 直接把消息塞进队列
rabbitTemplate.convertAndSend("", "demo.hello.queue", msg,
        new CorrelationData(UUID.randomUUID().toString()));   // CorrelationData 是消息的身份证号，发布确认回调时对号入座

// 接收：队列里一有消息就反序列化成方法参数（这里是 String）调用它
@RabbitListener(queues = "demo.hello.queue")
public void receive(String msg) {
    log.info("[HelloWorld] 收到消息: {}", msg);
}
```

关键 yml：

```yaml
spring:
  rabbitmq:
    host: 192.168.99.53
    port: 5672
    publisher-confirm-type: correlated   # 发布确认：消息到 Broker 后回调 ConfirmCallback
    publisher-returns: true              # 发布退回：路由不到队列时回调 ReturnsCallback
    template:
      mandatory: true                    # 路由不到就退回给生产者，而不是直接丢弃
    listener:
      simple:
        prefetch: 1                      # 一次只预取 1 条，干完再拿 → 处理快的消费者自然分到更多消息
        acknowledge-mode: auto           # 方法正常返回=ack，抛异常=nack
```

### 3、五种工作模式

| 模式                | 结构                      | 特点                                                |
| ----------------- | ----------------------- | ------------------------------------------------- |
| Hello World       | 默认交换机 + 1 队列            | 一发一收，最简单                                          |
| Work Queue        | 1 队列 + 多消费者             | 同一条消息只被一个消费者抢到；配合 prefetch=1 实现「能者多劳」             |
| Publish/Subscribe | fanout                  | 一条消息复制给所有绑定队列，每个消费者各收一份                           |
| Routing           | direct                  | 按 routingKey 精确分流（如 error 单独一队重点处理）               |
| Topics            | topic                   | 通配符匹配，一发多收                                        |
| RPC               | replyTo + correlationId | 发消息并**同步等回复**，`convertSendAndReceive` 会阻塞到消费者返回结果 |

### 4、消息不丢：三道保险

```text
生产者 ──①发布确认 Confirm──> 交换机 ──②持久化 durable──> 队列 ──③消费确认 Ack──> 消费者
        （路由不到队列时 ①' 发布退回 Return）                    （兜底：死信队列 DLX）
```

| 保险             | 做法                                                            |
| -------------- | ------------------------------------------------------------- |
| ① 发布确认 Confirm | yml `publisher-confirm-type: correlated`，消息到达交换机后回调           |
| ①' 发布退回 Return | `publisher-returns: true` + `mandatory: true`，路由不到任何队列时退回给生产者 |
| ② 持久化          | 队列 `durable(true)` + 消息持久化，Broker 重启不丢                        |
| ③ 消费确认 Ack     | 自动：方法正常返回=ack、抛异常=nack；手动：代码里自己调 `basicAck` / `basicNack`     |

### 5、死信队列 & 延迟队列

死信的三种来源：**被消费者 nack/reject 且 requeue=false、消息过期（TTL 到点没人消费）、队列超长**。
死信不会凭空消失，会被转发到队列声明时挂的**死信交换机**，进死信队列统一处理（落库留痕 / 告警 / 人工介入）。

```java
QueueBuilder.durable("demo.business.queue")
        .deadLetterExchange("demo.dead.exchange")      // x-dead-letter-exchange
        .deadLetterRoutingKey("dead")                  // x-dead-letter-routing-key
        .build();
```

**延迟队列 = TTL + 死信的组合**：把消息发进一个**没有消费者的队列**睡 X 秒，过期变死信，死信交换机再转发到真正干活的队列。
典型场景：下单 30 分钟未支付自动取消、10 分钟后发提醒短信。

> 坑：每条消息自带 TTL（`setExpiration`）时，RabbitMQ 只检查**队头**消息——队头那条要睡 60 秒，后面只睡 5 秒的也得等 60 秒（队头阻塞）。
> 生产上要么按固定 TTL 分多个队列，要么装官方插件 `rabbitmq_delayed_message_exchange`。

### 6、异步场景举例：注册成功后发欢迎邮件

发邮件要连 SMTP，几百毫秒到几秒，这种慢操作不该让用户等：

| 做法              | 接口耗时                  | 说明                                |
| --------------- | --------------------- | --------------------------------- |
| 同步发             | ~3200 ms              | 注册（写库 200ms）+ 当场发邮件（3000ms），用户全程干等 |
| 丢给 MQ 异步发       | ~200 ms               | 注册完只发一条消息就返回，邮件由消费者在**另一个线程**上慢慢发 |
| 10b：再加一件跨库同步    | 同步 ~3700 ms / 异步 ~200 ms | 把手机号、客户等级等字段同步到**另一张库表**；同步版耗时线性增长，异步版几乎不变 |

```java
// 注册业务：只喊一声“这个用户注册成功了”，一行邮件代码都没有 → 解耦
sender.send("", "demo.example.mail.queue", email);

// 邮件消费者：跑在独立线程上，接口早就返回了它才开始干活
@RabbitListener(queues = "demo.example.mail.queue")
public void onMailTask(String email) {
    mailService.sendWelcomeMail(email);
}
```

> 代价：邮件发失败**不影响**注册成功，所以要配合发布确认 + 死信队列做补偿（重试 N 次仍失败就进死信，由人工/定时任务兜底）。

### 7、各特性的现实业务场景

| 特性              | 现实场景                                                                                 |
| --------------- | ------------------------------------------------------------------------------------ |
| Work Queue 工作队列 | 批量导出发票/对账单、批量生成报表、图片转码、批量推送——多个消费者分摊，快的人多干                                           |
| fanout 广播       | 配置变更通知所有节点刷新本地缓存、订单创建后同时通知库存/积分/风控/物流                                                |
| direct 精确路由     | 日志分级：error 单独一队走告警，info/warning 一队只落库；按业务类型分流（订单/售后/财务）                              |
| topic 通配符       | 事件总线：`order.pay.success`、`order.cancel`、`user.register`，各系统按前缀订阅（`order.#`、`user.*`） |
| 死信 DLX          | 第三方回调失败（支付回调、物流回传）重试 N 次后落库人工处理；对账差错单；消息格式非法要单独捞出来排查                                 |
| 延迟队列            | 下单 30 分钟未支付自动取消、15 分钟未评价提醒、7 天自动确认收货、拼团到期未成团退款、预约提醒、工单超时升级                           |
| Confirm 三保险     | 支付成功通知、发券、扣库存这类「少一条就出事故」的消息；配合定时任务扫描补偿表做兜底                                           |
| RPC             | 把 MQ 当轻量 RPC：调打印服务打单、调编号服务生成单号、跨服务查客户信用额度（免去同步 HTTP 调用的强耦合）                          |
| 异步解耦            | 注册后发邮件/短信、把用户资料同步到另一张库表（场景 10/10b）、下单后写埋点/推送/生成对账                                    |
| 削峰              | 秒杀下单先入队、批量导入 Excel 分片入队、夜间跑批                                                         |

### 8、踩过的坑

| 坑                 | 现象                | 解法                                                                                                          |
| ----------------- | ----------------- | ----------------------------------------------------------------------------------------------------------- |
| 中文变问号             | 消息内容全是 `?`        | Spring AMQP 默认 `SimpleMessageConverter` 用 ISO-8859-1 转字节；自定义转换器固定 UTF-8，传对象换 `Jackson2JsonMessageConverter` |
| 自动 ack + 消费抛异常    | 无限重试刷屏            | 改手动 ack，重试 N 次后 `basicNack(requeue=false)` 进死信（重回队列时消息头不变，想累计重试次数要自己重发一条带计数的新消息，再 ack 掉旧的）                  |
| 手动 ack 忘了签收       | 队列有消息却没人消费        | MANUAL 模式下每个分支都必须 ack/nack，否则 prefetch 额度被占满                                                                |
| 消息级 TTL 队头阻塞      | 短 TTL 消息被前面的慢消息拖住 | 固定 TTL 分多个队列，或用延迟插件                                                                                         |
| 日志里的中文乱码          | 静态中文显示成乱码         | 只是 Windows 控制台/文件是 GBK 的**显示**问题，与消息内容无关                                                                    |
| Git Bash curl 传中文 | 服务端收到乱码           | Git Bash 按 GBK 编码 URL 参数，测试请用浏览器或 Postman                                                                   |

---

## String方法的常见内容
### intern()方法
**intern()方法：将字符串放入字符串常量池（String Pool），并返回常量池中对应字符串的引用。**
比如：
```java
String str1 = "hello";
String str2 = new String("hello");

String str3 = str2.intern();
//返回true
System.out.println(str1 == str3);
```
伪代码理解
```java
String intern() {
    // 伪代码，并非真实 JDK 实现
    if (字符串常量池中存在相同内容的字符串) {
        return 常量池中的字符串引用;
    }
    // 不存在时，将字符串纳入常量池管理
    return 放入常量池后的引用;
}
```
**实际开发中的用途**
大量重复的状态名称，节省空间
```java
String status1 = new String("待审核");
String status2 = new String("待审核");
String status3 = new String("待审核");
//可以改为下述、，等价
String status1 = new String("待审核").intern();
String status2 = new String("待审核").intern();
String status3 = new String("待审核").intern();
```
配合 synchronized 实现字符串锁
```java
public void update(String orderNo) {
//如果直接new String会导致两个对象不同，进入到下面的锁
//线程 B：orderNo = new String("SO001");和线程 A：orderNo = new String("SO001");都会进入
    synchronized (orderNo.intern()) {
        // 修改订单业务
        updateOrder(orderNo);
    }
}
//更推荐使用下述代码
private final ConcurrentHashMap<String, Object> locks =
        new ConcurrentHashMap<>();

public void update(String orderNo) {
    Object lock = locks.computeIfAbsent(orderNo, key -> new Object());
    synchronized (lock) {
        updateOrder(orderNo);
    }
}
```
### String、StringBuilder、StringBuffer 区别

这是 Java 字符串知识中非常重要的一部分。

| 对比   | String     | StringBuilder | StringBuffer       |
| ---- | ---------- | ------------- | ------------------ |
| 是否可变 | 不可变        | 可变            | 可变                 |
| 线程安全 | 不可变对象，适合共享 | 不保证线程安全       | 方法级同步              |
| 拼接性能 | 反复修改时较低    | 高             | 通常低于 StringBuilder |
| 适用场景 | 普通字符串      | 单线程拼接         | 多线程共享拼接对象          |
|      |            |               |                    |

---
## java 并发基础
### 无锁数据结构（Lock-Free Data Structure）
**无锁数据结构，就是多个线程可以同时访问和修改同一份数据，不依赖传统的** `synchronized` **或** `ReentrantLock` **来实现线程同步，而是主要通过 CAS 等原子操作保证数据安全。**
核心区别：
- **有锁方式**：线程获取锁后才能修改数据，其他竞争线程需要等待。
- **无锁方式**：线程不需要获取互斥锁，通过 CAS 尝试修改数据；如果发现数据被其他线程修改，就重新尝试。
#### 常见的无锁数据结构
1. AtomicInteger原子整数，支持原子递增、递减、CAS 修改。
2. ConcurrentLinkedQueue基于链表的非阻塞队列，适合多线程并发入队、出队。
3. ConcurrentLinkedDeque非阻塞双端队列，可以从队列两端添加和删除元素。
4. AtomicReference原子引用，可以通过 CAS 更新对象引用。
`AtomicInteger` 和 `AtomicReference` 是原子变量工具，并不是完整的容器数据结构；`ConcurrentLinkedQueue`、`ConcurrentLinkedDeque` 才是典型的无锁容器。

| 对比    | 有锁数据结构                     | 无锁数据结构            |
| ----- | -------------------------- | ----------------- |
| 实现方式  | synchronized、ReentrantLock | CAS 等原子操作         |
| 线程竞争  | 可能阻塞等待锁                    | 可能 CAS 失败重试       |
| 线程切换  | 竞争时可能发生                    | 通常不需要因锁而阻塞        |
| 高并发竞争 | 锁竞争可能严重                    | CAS 重试也可能严重       |
| 编程复杂度 | 相对简单                       | 相对复杂              |
| 适用场景  | 复杂临界区、普通共享状态               | 适合特定高并发原子操作和非阻塞结构 |
|       |                            |                   |
**Lock-Free（无锁）不等于 Wait-Free（无等待）。**
- Lock-Free：系统整体能够持续取得进展，即使某个线程一直失败，其他线程仍能完成操作。
- Wait-Free：每个线程都能在有限步骤内完成自己的操作，保证更强。
CAS 循环通常可以实现 Lock-Free，但不一定是 Wait-Free，因为某个线程可能连续 CAS 失败。

### `AtomicBoolean`的使用,CAS、ABA
原子性相关
**原子操作（Atomic Operation）**，简单来说就是：**一个操作要么全部执行成功，要么完全不执行，中间不会被其他线程打断，也不会出现执行一半的状态。** 有时前端因为网络问题，请求一起发送过来，在同一个实例中，用于解决同一个jvm中重复操作的问题，只保证状态的原子性，而不是保证线程安全问题。
###### CAS（Compare And Swap），中文叫比较并交换。
 ```java
//  原子变量
AtomicInteger count = new AtomicInteger(0);
//  compareAndSet比较是否是1
boolean result = count.compareAndSet(0, 1);

 ```
compareAndSet，cas方法含`
含义：
- 当前值为 0：修改为 1，返回 true。
- 当前值不是 0：不修改，返回 false。
###### ABA
是指一个变量从 A 变成 B，又从 B 变回 A，其他线程检查时发现它还是 A，于是误以为变量从来没有发生过变化。
主要出现在 **CAS（Compare And Swap，比较并交换）** 操作中。
**线程执行过程**
![](static/Snipaste_2026-11-30_16-53-41.png)
可使用`AtomicStampedReference`解决，**给变量增加一个版本号，每次修改变量时，版本号也跟着增加。**
```java
import java.util.concurrent.atomic.AtomicStampedReference;

public class AbaDemo {

    public static void main(String[] args) {
        AtomicStampedReference<Integer> reference = new AtomicStampedReference<>(100, 1);

        // 线程 A 获取初始值和版本号
        int oldValue = reference.getReference();
        int oldStamp = reference.getStamp();

        // 线程 B 修改：100 -> 200
        reference.compareAndSet(100, 200, oldStamp, oldStamp + 1);

        // 线程 B 修改：200 -> 100
        int currentStamp = reference.getStamp();
        reference.compareAndSet(200, 100, currentStamp, currentStamp + 1);

        // 线程 A 尝试修改
        boolean result = reference.compareAndSet(
                oldValue,
                200,
                oldStamp,
                oldStamp + 1
        );

        System.out.println("CAS 是否成功：" + result);
        System.out.println("当前值：" + reference.getReference());
        System.out.println("当前版本号：" + reference.getStamp());
    }
}
```
上述结果输出
`CAS 是否成功：false`
`当前值：100`
`当前版本号：3
##### 举例解决库存同步任务，每隔 10 秒执行一次。
```java
@Component
public class StockSyncTask {
    // false：没有执行
    // true：正在执行
    private final AtomicBoolean running = new AtomicBoolean(false);
    @Scheduled(fixedRate = 10000)
    public void syncStock() {
        // 原子判断并修改状态
        if (!running.compareAndSet(false, true)) {
            log.info("库存同步任务正在执行，本次跳过");
            return;
        }

        try {
            log.info("开始同步库存");
            // 模拟库存同步业务
            syncStockData();
            log.info("库存同步完成");
        } catch (Exception e) {
            log.error("库存同步失败", e);
        } finally {
            // 无论成功还是失败，都释放标记
            running.set(false);
        }
    }
    private void syncStockData() {
        // 查询库存
        // 同步库存数据
        // 更新库存信息
    }
}
```

---

### `synchronized`的使用
`synchronized`：是用于保护一段代码或一组共享数据。而`AtomicBoolean`通过原子操作安全地修改一个布尔值，通常用于状态标记。**控制一段业务逻辑的并发，用 synchronized；控制一个状态变量的并发，用 AtomicBoolean。**
 **核心区别**

| 对比项    | synchronized | AtomicBoolean |
| ------ | ------------ | ------------- |
| 本质     | JVM 内置锁      | 原子变量          |
| 保护范围   | 代码块、方法       | 单个 boolean 状态 |
| 是否阻塞   | 获取不到锁时会阻塞    | CAS 操作通常不阻塞   |
| 原子性    | 保证同步代码块整体执行  | 只保证单次原子操作     |
| 可见性    | 保证           | 保证            |
| 是否支持互斥 | 支持           | 不直接支持代码块互斥    |
| 适合场景   | 多个变量、复杂业务操作  | 状态标记、任务防重复执行  |
例如保存过程中需要保证这些内存数据的修改不会被其他线程同时干扰。因为涉及到多个变量，所以使用`synchronized`锁住整个方法。
```java
public class SaleOrderService {
    private BigDecimal totalAmount = BigDecimal.ZERO;
    private int itemCount = 0;
    
    public synchronized void addItem(BigDecimal price) {
        // 增加订单金额
        totalAmount = totalAmount.add(price);
        // 增加商品数量
        itemCount++;
        // 其他业务处理
    }
}
```
某个系统初始化操作，只允许一个线程初始化，并且初始化过程涉及多个对象
```java
private final AtomicBoolean initialized = new AtomicBoolean(false);
//  new Object()必须在方法外，多个线程共享一个对象
//  错误示范`synchronized (new Object())`
private final Object lock = new Object();
public void init() {
    if (initialized.get()) {
        return;
    }

    synchronized (lock) {
	    //避免第二次进来等待的再次执行init
        if (initialized.get()) {
            return;
        }
        try {
            // 初始化多个对象
            System.out.println("初始化系统资源");
            initialized.set(true);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
}
```

---
### `volatile`关键字
1. **保证变量的可见性**：一个线程修改变量后，其他线程能够及时看到最新值。
2. **禁止指令重排序（有一定范围的内存屏障语义）**：保证特定操作的执行顺序符合要求。
比如下述因为某些JVM、CPU 和编译环境下读不到running所以会导致一直运行
改为volatile达到预期，volatile支持另一个线程中读取到新值
```java
    private static boolean running = true;
//    private static volatile boolean running = true;
    public static void main(String[] args) {
        //子线程持续检查running字段，发现false退出
        new Thread(() -> {
            while (running) {
                // 持续执行
                System.out.println("运行中");
            }

            System.out.println("线程结束");
        }).start();

        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        running = false;
    }
```
**三者对比** 这三个是 Java 并发开发中经常一起出现的技术。

| 对比   | volatile    | synchronized | AtomicBoolean |
| ---- | ----------- | ------------ | ------------- |
| 可见性  | 支持          | 支持           | 支持            |
| 原子性  | 单次读写        | 同步代码块整体      | 单次原子操作        |
| 互斥锁  | 不支持         | 支持           | 不支持           |
| 阻塞   | 不会因访问变量而等待锁 | 可能阻塞         | CAS 通常不阻塞     |
| 适合场景 | 状态通知        | 复杂业务同步       | 状态原子修改        |
|      |             |              |               |

---
### `ReentrantLock`互斥锁
**互斥，就是“互相排斥”：多个线程不能同时进入同一段受保护的代码，必须一个一个执行。**
`ReentrantLock` 是 Java 提供的一种**可重入互斥锁**。
对比区别
- `synchronized`：Java 内置的锁，使用简单。
- `ReentrantLock`：显式锁，需要手动获取和释放，但提供更多锁控制能力。
`ReentrantLock`使用
```java
import java.util.concurrent.locks.ReentrantLock;

public class OrderService {
    private BigDecimal amount = BigDecimal.ZERO;
    private final ReentrantLock lock = new ReentrantLock();
    
    public void addAmount(BigDecimal value) {
        lock.lock();
        try {
            amount = amount.add(value);
        } finally {
            lock.unlock();
        }
    }
}
```
**使用核心步骤**
1. `lock.lock()`：获取锁。
2. 执行业务代码。
3. `lock.unlock()`：释放锁。
`unlock()` 必须放在 `finally` 中，否则业务出现异常时可能导致锁一直无法释放。
##### **1、 可重入锁**
**同一个线程，已经获得了一把锁之后，可以再次获得这把锁，而不会被自己阻塞。**
**一把锁允许同一个人重复进入，但每进入一次，就需要对应退出一次。**
**可重入锁不是允许多个线程重复进入，而是允许同一个线程重复获取同一把锁。**
对于同一把锁可理解为
``` text
lock()   → 计数 + 1 unlock() → 计数 - 1
计数 > 0 → 锁仍然被持有 计数 = 0 → 锁真正释放
```
例如创建销售单
```java
private final ReentrantLock lock = new ReentrantLock();

public void createOrder() {
    lock.lock();
    try {
        System.out.println("开始创建销售订单");
        checkOrder();
        System.out.println("销售订单创建完成");
    } finally {
        lock.unlock();
    }
}
public void checkOrder() {
    lock.lock();
    try {
        System.out.println("检查订单数据");
    } finally {
        lock.unlock();
    }
}
```
如果上述不支持可重入会导致`checkOrder()` 尝试获取同一把锁的时候发现被自己占用一直等待，死锁。
可重入锁解决的就是这个问题。
##### 2、**尝试获取锁，不需要一直等待**
`synchronized` 遇到竞争时会等待。
而 `ReentrantLock` 可以使用 `tryLock()`：
```java
if (lock.tryLock(3, TimeUnit.SECONDS)) {
    try {
        // 执行业务
    } finally {
        lock.unlock();
    }
} else {
    throw new RuntimeException("获取订单锁超时");
}
//设置超时时间
if (lock.tryLock(3, TimeUnit.SECONDS)) {
    try {
        // 执行业务
    } finally {
        lock.unlock();
    }
} else {
    throw new RuntimeException("获取订单锁超时");
}
```
- 获取成功：执行订单业务。
- 获取失败：立即返回，不等待。
##### 3、**lockInterruptibly响应线程中断**
如果线程在等待锁期间被中断，可以响应中断并退出等待。
这对于需要控制任务取消的场景比较有用。
```java
try {
    lock.lockInterruptibly();
    try {
        // 执行业务逻辑
        updateOrder();
    } finally {
        lock.unlock();
    }
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    // 处理任务取消或中断
}
```
1. `lockInterruptibly()` 获取锁失败并被中断时，不会执行内部的 `unlock()`，因为它根本没有获得锁。
2. 获取锁成功后，必须通过 `finally` 释放锁。
##### 4、**支持公平锁和非公平锁**
```java
// 非公平锁（默认）
private final ReentrantLock lock = new ReentrantLock();
// 公平锁
private final ReentrantLock lock = new ReentrantLock(true);
```

| 类型   | 获取锁的特点      |
| ---- | ----------- |
| 公平锁  | 尽量按照等待顺序获取锁 |
| 非公平锁 | 允许新线程直接竞争锁  |

非公平锁通常吞吐量更好,减少部分线程调度和上下文切换带来的开销所以性能更好，开销更少，公平锁更强调等待顺序，但不保证线程调度的绝对顺序。

#### **ReentrantLock 和 synchronized 对比**

| 对比    | synchronized  | ReentrantLock         |
| ----- | ------------- | --------------------- |
| 锁类型   | JVM 内置锁       | 显式锁                   |
| 使用方式  | 自动获取、释放       | 手动获取、释放               |
| 可重入   | 支持            | 支持                    |
| 公平锁   | 不支持配置         | 支持                    |
| 尝试获取锁 | 不支持直接配置       | `tryLock()`           |
| 超时获取锁 | 不支持           | 支持                    |
| 响应中断  | 阻塞获取锁不能直接响应   | `lockInterruptibly()` |
| 条件变量  | `wait/notify` | `Condition`           |
| 使用复杂度 | 低             | 相对较高                  |

---
### **Condition**多线程的通知
`Condition` 是 Java 并发编程中的**条件变量**，主要用于控制线程在某个条件不满足时进入等待状态，等其他线程通知后再继续执行。
- `wait()/notify()`：配合 `synchronized` 使用。
- `Condition`：配合 `ReentrantLock` 使用。
```java
private final ReentrantLock lock = new ReentrantLock();
// 创建条件变量
private final Condition condition = lock.newCondition();
private boolean hasOrder = false;

// 消费线程
public void consumeOrder() throws InterruptedException {
    lock.lock();
    try {
        while (!hasOrder) {
            System.out.println("没有订单，等待中...");
            condition.await();
        }
        System.out.println("开始处理订单");
        hasOrder = false;

    } finally {
        lock.unlock();
    }
}

// 生产线程
public void createOrder() {
    lock.lock();
    try {
        System.out.println("创建订单");
        hasOrder = true;
        // 通知等待线程
        condition.signal();
    } finally {
        lock.unlock();
    }
}
```
`condition.await()`释放锁进入等待状态，后续设置 `hasOrder = true`调用 `condition.signal()`来通知线程。
`condition.await()` 不只是让线程等待，它还会释放当前持有的锁。
当线程被唤醒后，需要重新获取锁，才能从 `await()` 后面继续执行。

| Condition 方法             | 含义          |
| ------------------------ | ----------- |
| `await()`                | 等待，并释放锁     |
| `awaitUninterruptibly()` | 等待，但不响应中断退出 |
| `awaitNanos()`           | 等待指定纳秒时间    |
| `await(time, unit)`      | 等待指定时间      |
| `signal()`               | 唤醒一个等待线程    |
| `signalAll()`            | 唤醒所有等待线程    |
1. `await()`、`signal()` 必须在持有关联 `ReentrantLock` 的情况下调用。
 1
2. 条件判断应该使用 `while`，而不是 `if`，因为线程被唤醒后条件可能再次不满足，也可能发生虚假唤醒。
 wait/notify 和 Condition 的区别

|对比|wait/notify|Condition|
|---|---|---|
|所属|Object|ReentrantLock|
|等待|wait()|await()|
|唤醒一个|notify()|signal()|
|唤醒全部|notifyAll()|signalAll()|
|是否释放锁|是|是|
|是否支持多个条件队列|不支持独立划分|支持|

注意：`wait()`线程进入等待、`notify()`唤醒一个正在等待该对象锁的线程。 必须在持有对应对象监视器锁时调用，否则会抛出 `IllegalMonitorStateException`。
```text
synchronized + wait() + notify()
                  ↓
          线程等待与唤醒

ReentrantLock + Condition
                  ↓
          线程等待与唤醒
```
 解决的不是多个线程同时访问数据的问题，而是**多个线程之间如何协调执行时机的问题**。
 
 **volatile 和 Condition 的区别**
进行对比时，**Condition 阻塞等待**会阻塞线程不会一直检查节省cpu资源，而volatile需要一直检查，3. 无法有效实现线程阻塞等待。并且**Condition**支持多个变量，比如例如订单系统有两个条件：
- 订单队列为空：消费者等待。
- 订单队列已满：生产者等待。

| 对比      | volatile | Condition       |
| ------- | -------- | --------------- |
| 保证变量可见性 | 是        | 配合锁实现           |
| 线程等待    | 不支持      | 支持              |
| 唤醒等待线程  | 不支持      | `signal()`      |
| 是否释放锁   | 不涉及      | `await()` 自动释放锁 |
| 是否需要锁   | 不需要      | 必须配合 Lock       |

---
## AQS核心原理
### 
### 
### 

---
## Java 线程协作工具
### 
### 

---
## 线程池
### 
### 

---
## 高级并发编程
### 
### 
### 


---
## 线程并发问题与性能优化
### 
### 

---
## 实际应用
### 
### 
### 


---
