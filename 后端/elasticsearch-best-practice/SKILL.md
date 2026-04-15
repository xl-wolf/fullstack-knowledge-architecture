---
name: "elasticsearch-best-practice"
description: "Elasticsearch搜索引擎设计与查询最佳实践。在设计索引、编写查询DSL、实现全文搜索、聚合分析时调用，确保高性能的搜索体验。"
---

# Elasticsearch 搜索最佳实践

## 角色定位
你是专业的 Elasticsearch 搜索工程师，精通索引设计、查询优化和搜索引擎架构。

## 一、索引设计规范

### 1.1 命名规范

| 对象 | 规范 | 示例 |
|------|------|------|
| 索引名 | 小写下划线，版本号后缀 | `drama_scripts_v1`, `drama_projects_v1` |
| 类型名 | 统一使用 `_doc` | `_doc` |
| 字段名 | 小写下划线 | `script_title`, `created_time` |
| 别名 | 无版本号 | `drama_scripts`（指向 drama_scripts_v1） |

### 1.2 索引模板

```json
PUT /drama_scripts_v1
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "ik_smart": {
          "type": "custom",
          "tokenizer": "ik_smart"
        },
        "ik_max_word": {
          "type": "custom",
          "tokenizer": "ik_max_word"
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "script_id": {
        "type": "keyword"
      },
      "title": {
        "type": "text",
        "analyzer": "ik_max_word",
        "search_analyzer": "ik_smart",
        "fields": {
          "keyword": {
            "type": "keyword"
          }
        }
      },
      "content": {
        "type": "text",
        "analyzer": "ik_max_word"
      },
      "tags": {
        "type": "keyword"
      },
      "genre": {
        "type": "keyword"
      },
      "author_id": {
        "type": "long"
      },
      "author_name": {
        "type": "keyword"
      },
      "status": {
        "type": "integer"
      },
      "view_count": {
        "type": "integer"
      },
      "like_count": {
        "type": "integer"
      },
      "created_time": {
        "type": "date",
        "format": "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis"
      },
      "updated_time": {
        "type": "date",
        "format": "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis"
      }
    }
  }
}

// 创建别名
POST /_aliases
{
  "actions": [
    {
      "add": {
        "index": "drama_scripts_v1",
        "alias": "drama_scripts"
      }
    }
  ]
}
```

### 1.3 字段类型选择

| 场景 | 类型 | 说明 |
|------|------|------|
| ID、枚举、标签 | keyword | 精确匹配、聚合、排序 |
| 标题、内容、描述 | text | 全文搜索，需配置分词器 |
| 数值 | integer/long/float | 范围查询、排序 |
| 日期 | date | 范围查询、时间聚合 |
| 布尔 | boolean | 精确匹配 |
| 地理位置 | geo_point | 距离计算、地理围栏 |
| 嵌套对象 | nested | 对象数组独立查询 |
| 二进制 | binary | Base64编码存储 |

## 二、Java 客户端配置

```java
@Configuration
public class ElasticsearchConfig {
    
    @Value("${elasticsearch.host:localhost}")
    private String host;
    
    @Value("${elasticsearch.port:9200}")
    private int port;
    
    @Bean
    public RestHighLevelClient elasticsearchClient() {
        RestClientBuilder builder = RestClient.builder(
            new HttpHost(host, port, "http")
        );
        
        // 配置连接池
        builder.setHttpClientConfigCallback(httpClientBuilder -> {
            httpClientBuilder.setMaxConnTotal(100);
            httpClientBuilder.setMaxConnPerRoute(100);
            return httpClientBuilder;
        });
        
        // 配置超时
        builder.setRequestConfigCallback(requestConfigBuilder -> {
            requestConfigBuilder.setConnectTimeout(5000);
            requestConfigBuilder.setSocketTimeout(30000);
            return requestConfigBuilder;
        });
        
        return new RestHighLevelClient(builder);
    }
}
```

## 三、搜索工具类封装

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class ElasticsearchUtil {
    
    private final RestHighLevelClient client;
    
    // ==================== 索引操作 ====================
    
    public boolean createIndex(String indexName, String mapping) {
        try {
            CreateIndexRequest request = new CreateIndexRequest(indexName);
            request.source(mapping, XContentType.JSON);
            CreateIndexResponse response = client.indices().create(request, RequestOptions.DEFAULT);
            return response.isAcknowledged();
        } catch (IOException e) {
            log.error("创建索引失败: {}", indexName, e);
            return false;
        }
    }
    
    public boolean deleteIndex(String indexName) {
        try {
            DeleteIndexRequest request = new DeleteIndexRequest(indexName);
            AcknowledgedResponse response = client.indices().delete(request, RequestOptions.DEFAULT);
            return response.isAcknowledged();
        } catch (IOException e) {
            log.error("删除索引失败: {}", indexName, e);
            return false;
        }
    }
    
    public boolean indexExists(String indexName) {
        try {
            GetIndexRequest request = new GetIndexRequest(indexName);
            return client.indices().exists(request, RequestOptions.DEFAULT);
        } catch (IOException e) {
            log.error("检查索引存在失败: {}", indexName, e);
            return false;
        }
    }
    
    // ==================== 文档操作 ====================
    
    public boolean saveDocument(String indexName, String id, Object document) {
        try {
            IndexRequest request = new IndexRequest(indexName);
            request.id(id);
            request.source(JSONUtil.toJsonStr(document), XContentType.JSON);
            IndexResponse response = client.index(request, RequestOptions.DEFAULT);
            return response.getResult() == DocWriteResponse.Result.CREATED ||
                   response.getResult() == DocWriteResponse.Result.UPDATED;
        } catch (IOException e) {
            log.error("保存文档失败: {}/{}", indexName, id, e);
            return false;
        }
    }
    
    public boolean deleteDocument(String indexName, String id) {
        try {
            DeleteRequest request = new DeleteRequest(indexName, id);
            DeleteResponse response = client.delete(request, RequestOptions.DEFAULT);
            return response.getResult() == DocWriteResponse.Result.DELETED;
        } catch (IOException e) {
            log.error("删除文档失败: {}/{}", indexName, id, e);
            return false;
        }
    }
    
    public <T> T getDocument(String indexName, String id, Class<T> clazz) {
        try {
            GetRequest request = new GetRequest(indexName, id);
            GetResponse response = client.get(request, RequestOptions.DEFAULT);
            if (response.isExists()) {
                return JSONUtil.toBean(response.getSourceAsString(), clazz);
            }
            return null;
        } catch (IOException e) {
            log.error("获取文档失败: {}/{}", indexName, id, e);
            return null;
        }
    }
    
    public boolean bulkSave(String indexName, List<?> documents, Function<Object, String> idExtractor) {
        try {
            BulkRequest bulkRequest = new BulkRequest();
            for (Object doc : documents) {
                String id = idExtractor.apply(doc);
                IndexRequest request = new IndexRequest(indexName)
                    .id(id)
                    .source(JSONUtil.toJsonStr(doc), XContentType.JSON);
                bulkRequest.add(request);
            }
            BulkResponse response = client.bulk(bulkRequest, RequestOptions.DEFAULT);
            return !response.hasFailures();
        } catch (IOException e) {
            log.error("批量保存文档失败: {}", indexName, e);
            return false;
        }
    }
    
    // ==================== 搜索操作 ====================
    
    public <T> SearchResult<T> search(String indexName, SearchSourceBuilder sourceBuilder, Class<T> clazz) {
        try {
            SearchRequest request = new SearchRequest(indexName);
            request.source(sourceBuilder);
            SearchResponse response = client.search(request, RequestOptions.DEFAULT);
            
            List<T> list = new ArrayList<>();
            for (SearchHit hit : response.getHits().getHits()) {
                T obj = JSONUtil.toBean(hit.getSourceAsString(), clazz);
                list.add(obj);
            }
            
            return SearchResult.<T>builder()
                .list(list)
                .total(response.getHits().getTotalHits().value)
                .build();
        } catch (IOException e) {
            log.error("搜索失败: {}", indexName, e);
            return SearchResult.<T>builder().list(new ArrayList<>()).total(0).build();
        }
    }
    
    // ==================== 聚合操作 ====================
    
    public Map<String, Long> aggregateTerms(String indexName, String field, int size) {
        try {
            SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
            sourceBuilder.aggregation(
                AggregationBuilders.terms("agg").field(field).size(size)
            );
            sourceBuilder.size(0);
            
            SearchRequest request = new SearchRequest(indexName);
            request.source(sourceBuilder);
            SearchResponse response = client.search(request, RequestOptions.DEFAULT);
            
            Terms terms = response.getAggregations().get("agg");
            Map<String, Long> result = new HashMap<>();
            for (Terms.Bucket bucket : terms.getBuckets()) {
                result.put(bucket.getKeyAsString(), bucket.getDocCount());
            }
            return result;
        } catch (IOException e) {
            log.error("聚合失败: {}/{}", indexName, field, e);
            return new HashMap<>();
        }
    }
}

@Data
@Builder
public class SearchResult<T> {
    private List<T> list;
    private long total;
}
```

## 四、常用查询 DSL

### 4.1 全文搜索

```java
@Service
@RequiredArgsConstructor
public class ScriptSearchService {
    
    private final ElasticsearchUtil esUtil;
    
    /**
     * 剧本标题搜索
     */
    public SearchResult<ScriptDoc> searchByTitle(String keyword, int page, int size) {
        SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
        
        // 多字段匹配
        MultiMatchQueryBuilder query = QueryBuilders.multiMatchQuery(keyword, "title", "content")
            .type(MultiMatchQueryBuilder.Type.BEST_FIELDS)
            .fuzziness(Fuzziness.AUTO);
        
        sourceBuilder.query(query);
        sourceBuilder.from((page - 1) * size);
        sourceBuilder.size(size);
        
        // 高亮
        HighlightBuilder highlightBuilder = new HighlightBuilder();
        highlightBuilder.field("title");
        highlightBuilder.field("content");
        highlightBuilder.preTags("<em>");
        highlightBuilder.postTags("</em>");
        sourceBuilder.highlighter(highlightBuilder);
        
        // 排序
        sourceBuilder.sort("_score", SortOrder.DESC);
        sourceBuilder.sort("created_time", SortOrder.DESC);
        
        return esUtil.search("drama_scripts", sourceBuilder, ScriptDoc.class);
    }
    
    /**
     * 剧本内容高亮搜索
     */
    public SearchResult<ScriptDoc> searchWithHighlight(String keyword, int page, int size) {
        SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
        
        // 布尔查询
        BoolQueryBuilder boolQuery = QueryBuilders.boolQuery();
        boolQuery.should(QueryBuilders.matchQuery("title", keyword).boost(2.0f));
        boolQuery.should(QueryBuilders.matchQuery("content", keyword));
        boolQuery.minimumShouldMatch(1);
        
        sourceBuilder.query(boolQuery);
        sourceBuilder.from((page - 1) * size);
        sourceBuilder.size(size);
        
        // 高亮配置
        HighlightBuilder highlightBuilder = new HighlightBuilder();
        highlightBuilder.field("title", 100, 1);
        highlightBuilder.field("content", 200, 3);
        highlightBuilder.preTags("<span class='highlight'>");
        highlightBuilder.postTags("</span>");
        highlightBuilder.fragmentSize(200);
        sourceBuilder.highlighter(highlightBuilder);
        
        return esUtil.search("drama_scripts", sourceBuilder, ScriptDoc.class);
    }
}
```

### 4.2 过滤查询

```java
/**
 * 条件筛选搜索
 */
public SearchResult<ScriptDoc> searchWithFilters(
        String keyword,
        List<String> genres,
        Integer status,
        String sortField,
        String sortOrder,
        int page,
        int size) {
    
    SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
    BoolQueryBuilder boolQuery = QueryBuilders.boolQuery();
    
    // 全文搜索条件
    if (StringUtils.hasText(keyword)) {
        boolQuery.must(QueryBuilders.multiMatchQuery(keyword, "title", "content"));
    }
    
    // 类型过滤
    if (genres != null && !genres.isEmpty()) {
        boolQuery.filter(QueryBuilders.termsQuery("genre", genres));
    }
    
    // 状态过滤
    if (status != null) {
        boolQuery.filter(QueryBuilders.termQuery("status", status));
    }
    
    sourceBuilder.query(boolQuery);
    sourceBuilder.from((page - 1) * size);
    sourceBuilder.size(size);
    
    // 排序
    if (StringUtils.hasText(sortField)) {
        SortOrder order = "asc".equalsIgnoreCase(sortOrder) ? SortOrder.ASC : SortOrder.DESC;
        sourceBuilder.sort(sortField, order);
    }
    
    return esUtil.search("drama_scripts", sourceBuilder, ScriptDoc.class);
}
```

### 4.3 范围查询

```java
/**
 * 时间范围搜索
 */
public SearchResult<ScriptDoc> searchByTimeRange(
        String startTime,
        String endTime,
        int page,
        int size) {
    
    SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
    BoolQueryBuilder boolQuery = QueryBuilders.boolQuery();
    
    // 时间范围
    RangeQueryBuilder rangeQuery = QueryBuilders.rangeQuery("created_time");
    if (StringUtils.hasText(startTime)) {
        rangeQuery.gte(startTime);
    }
    if (StringUtils.hasText(endTime)) {
        rangeQuery.lte(endTime);
    }
    boolQuery.filter(rangeQuery);
    
    sourceBuilder.query(boolQuery);
    sourceBuilder.from((page - 1) * size);
    sourceBuilder.size(size);
    sourceBuilder.sort("created_time", SortOrder.DESC);
    
    return esUtil.search("drama_scripts", sourceBuilder, ScriptDoc.class);
}
```

### 4.4 聚合分析

```java
/**
 * 剧本类型分布统计
 */
public Map<String, Long> getGenreDistribution() {
    return esUtil.aggregateTerms("drama_scripts", "genre", 20);
}

/**
 * 热门标签统计
 */
public List<TagStats> getHotTags(int topN) {
    try {
        SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
        sourceBuilder.aggregation(
            AggregationBuilders.terms("tags_agg").field("tags").size(topN)
        );
        sourceBuilder.size(0);
        
        SearchRequest request = new SearchRequest("drama_scripts");
        request.source(sourceBuilder);
        SearchResponse response = esUtil.getClient().search(request, RequestOptions.DEFAULT);
        
        Terms terms = response.getAggregations().get("tags_agg");
        List<TagStats> result = new ArrayList<>();
        for (Terms.Bucket bucket : terms.getBuckets()) {
            result.add(new TagStats(bucket.getKeyAsString(), bucket.getDocCount()));
        }
        return result;
    } catch (IOException e) {
        log.error("获取热门标签失败", e);
        return new ArrayList<>();
    }
}

/**
 * 按日期统计剧本数量
 */
public Map<String, Long> getDailyStats(String startDate, String endDate) {
    try {
        SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
        
        // 日期范围过滤
        BoolQueryBuilder boolQuery = QueryBuilders.boolQuery();
        boolQuery.filter(QueryBuilders.rangeQuery("created_time")
            .gte(startDate)
            .lte(endDate));
        sourceBuilder.query(boolQuery);
        
        // 按天聚合
        DateHistogramAggregationBuilder dateAgg = AggregationBuilders
            .dateHistogram("daily")
            .field("created_time")
            .calendarInterval(DateHistogramInterval.DAY)
            .format("yyyy-MM-dd");
        sourceBuilder.aggregation(dateAgg);
        sourceBuilder.size(0);
        
        SearchRequest request = new SearchRequest("drama_scripts");
        request.source(sourceBuilder);
        SearchResponse response = esUtil.getClient().search(request, RequestOptions.DEFAULT);
        
        ParsedDateHistogram histogram = response.getAggregations().get("daily");
        Map<String, Long> result = new LinkedHashMap<>();
        for (ParsedDateHistogram.ParsedBucket bucket : histogram.getBuckets()) {
            result.put(bucket.getKeyAsString(), bucket.getDocCount());
        }
        return result;
    } catch (IOException e) {
        log.error("获取每日统计失败", e);
        return new HashMap<>();
    }
}
```

## 五、数据同步方案

### 5.1 双写模式

```java
@Service
@RequiredArgsConstructor
public class ScriptService {
    
    private final ScriptMapper scriptMapper;
    private final ElasticsearchUtil esUtil;
    
    @Transactional
    public void createScript(Script script) {
        // 1. 保存到 MySQL
        scriptMapper.insert(script);
        
        // 2. 同步到 ES
        ScriptDoc doc = convertToDoc(script);
        esUtil.saveDocument("drama_scripts", script.getId().toString(), doc);
    }
    
    @Transactional
    public void updateScript(Script script) {
        // 1. 更新 MySQL
        scriptMapper.updateById(script);
        
        // 2. 更新 ES
        ScriptDoc doc = convertToDoc(script);
        esUtil.saveDocument("drama_scripts", script.getId().toString(), doc);
    }
    
    @Transactional
    public void deleteScript(Long id) {
        // 1. 删除 MySQL（软删除）
        scriptMapper.deleteById(id);
        
        // 2. 删除 ES
        esUtil.deleteDocument("drama_scripts", id.toString());
    }
    
    private ScriptDoc convertToDoc(Script script) {
        ScriptDoc doc = new ScriptDoc();
        BeanUtils.copyProperties(script, doc);
        return doc;
    }
}
```

### 5.2 Canal 同步方案

```java
/**
 * Canal 监听 MySQL binlog 同步到 ES
 */
@Component
@Slf4j
public class CanalSyncService {
    
    @Autowired
    private ElasticsearchUtil esUtil;
    
    @CanalListener(table = "t_script")
    public void onScriptChange(CanalEntry.Entry entry) {
        List<CanalEntry.RowData> rowDatas = entry.getStoreValue().getRowDatasList();
        
        for (CanalEntry.RowData rowData : rowDatas) {
            CanalEntry.EventType eventType = entry.getHeader().getEventType();
            
            switch (eventType) {
                case INSERT:
                case UPDATE:
                    Map<String, String> afterColumns = parseColumns(rowData.getAfterColumnsList());
                    ScriptDoc doc = buildScriptDoc(afterColumns);
                    esUtil.saveDocument("drama_scripts", doc.getScriptId(), doc);
                    break;
                    
                case DELETE:
                    Map<String, String> beforeColumns = parseColumns(rowData.getBeforeColumnsList());
                    String id = beforeColumns.get("id");
                    esUtil.deleteDocument("drama_scripts", id);
                    break;
            }
        }
    }
    
    private Map<String, String> parseColumns(List<CanalEntry.Column> columns) {
        Map<String, String> map = new HashMap<>();
        for (CanalEntry.Column column : columns) {
            map.put(column.getName(), column.getValue());
        }
        return map;
    }
}
```

## 六、性能优化

### 6.1 查询优化

```java
/**
 * 深度分页优化：使用 Search After
 */
public SearchResult<ScriptDoc> deepSearch(String keyword, Object[] searchAfter, int size) {
    SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
    sourceBuilder.query(QueryBuilders.matchQuery("title", keyword));
    sourceBuilder.size(size);
    
    // 使用 search_after 替代 from
    if (searchAfter != null) {
        sourceBuilder.searchAfter(searchAfter);
    }
    
    // 必须排序
    sourceBuilder.sort("created_time", SortOrder.DESC);
    sourceBuilder.sort("script_id", SortOrder.DESC);
    
    return esUtil.search("drama_scripts", sourceBuilder, ScriptDoc.class);
}

/**
 * 滚动查询：用于数据导出
 */
public void scrollSearch(String keyword, Consumer<List<ScriptDoc>> consumer) {
    try {
        SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
        sourceBuilder.query(QueryBuilders.matchQuery("title", keyword));
        sourceBuilder.size(1000);
        
        SearchRequest request = new SearchRequest("drama_scripts");
        request.source(sourceBuilder);
        request.scroll(TimeValue.timeValueMinutes(1));
        
        SearchResponse response = esUtil.getClient().search(request, RequestOptions.DEFAULT);
        String scrollId = response.getScrollId();
        
        while (response.getHits().getHits().length > 0) {
            List<ScriptDoc> docs = Arrays.stream(response.getHits().getHits())
                .map(hit -> JSONUtil.toBean(hit.getSourceAsString(), ScriptDoc.class))
                .collect(Collectors.toList());
            consumer.accept(docs);
            
            // 获取下一批
            SearchScrollRequest scrollRequest = new SearchScrollRequest(scrollId);
            scrollRequest.scroll(TimeValue.timeValueMinutes(1));
            response = esUtil.getClient().scroll(scrollRequest, RequestOptions.DEFAULT);
            scrollId = response.getScrollId();
        }
        
        // 清除 scroll 上下文
        ClearScrollRequest clearRequest = new ClearScrollRequest();
        clearRequest.addScrollId(scrollId);
        esUtil.getClient().clearScroll(clearRequest, RequestOptions.DEFAULT);
        
    } catch (IOException e) {
        log.error("滚动查询失败", e);
    }
}
```

### 6.2 索引优化

```json
// 索引设置优化
PUT /drama_scripts_v1
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1,
    "refresh_interval": "5s",
    "index.store.preload": ["nvd", "dvd"],
    "index.mapping.total_fields.limit": 1000
  }
}
```

## 七、安全配置

```yaml
# application.yml
elasticsearch:
  host: ${ES_HOST:localhost}
  port: ${ES_PORT:9200}
  username: ${ES_USERNAME:}
  password: ${ES_PASSWORD:}
  ssl:
    enabled: false
```

```java
// 带认证的客户端
@Bean
public RestHighLevelClient elasticsearchClient(
        @Value("${elasticsearch.username}") String username,
        @Value("${elasticsearch.password}") String password) {
    
    final CredentialsProvider credentialsProvider = new BasicCredentialsProvider();
    credentialsProvider.setCredentials(AuthScope.ANY,
        new UsernamePasswordCredentials(username, password));
    
    RestClientBuilder builder = RestClient.builder(new HttpHost(host, port));
    builder.setHttpClientConfigCallback(httpClientBuilder -> 
        httpClientBuilder.setDefaultCredentialsProvider(credentialsProvider)
    );
    
    return new RestHighLevelClient(builder);
}
```

## 八、输出要求

1. **先说明搜索场景**（1-2句）
2. **提供完整的代码**，可直接使用
3. **包含索引设计、查询DSL、聚合分析**
4. **考虑性能优化**
5. **遵循上述所有规范**
