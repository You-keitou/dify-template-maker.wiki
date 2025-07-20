# ツールインターフェース仕様書

## 1. インターフェース設計原則

### 1.1 設計ガイドライン
- **型安全性**: TypeScriptスタイルの型定義を提供
- **エラー処理**: 明確なエラー型と回復可能性の明示
- **拡張性**: オプショナルパラメータによる後方互換性
- **自己文書化**: 分かりやすい命名と構造

### 1.2 共通仕様
- エンコーディング: UTF-8
- 日時形式: ISO 8601
- エラーコード: 標準HTTPステータスコード準拠

## 2. コアツールインターフェース

### 2.1 analyze_request

**目的**: ユーザーの自然言語入力を構造化された要件に変換

**入力**:
```typescript
interface AnalyzeRequestInput {
  request: string;                    // ユーザーの自然言語入力
  context?: {
    user_id?: string;                // ユーザー識別子
    workspace_id?: string;           // ワークスペース識別子
    previous_requests?: string[];    // 過去の関連リクエスト
  };
  language?: "ja" | "en";           // 入力言語（自動検出可）
}
```

**出力**:
```typescript
interface AnalyzeRequestOutput {
  app_name: string;                  // 推定されたアプリ名
  workflow_type: WorkflowType;       // ワークフロータイプ
  required_nodes: RequiredNode[];    // 必要なノードリスト
  suggested_features?: string[];     // 推奨機能
  complexity_level: ComplexityLevel; // 複雑度評価
  missing_info?: MissingInfo[];      // 不足情報
  confidence_score: number;          // 分析の確信度 (0-1)
}

type WorkflowType = "simple_qa" | "advanced_chat" | "workflow" | "completion" | "agent_chat";
type ComplexityLevel = "simple" | "medium" | "complex";

interface RequiredNode {
  type: string;
  purpose: string;
  config?: Record<string, any>;
  priority: "required" | "recommended" | "optional";
}

interface MissingInfo {
  field: string;
  description: string;
  suggestions?: string[];
}
```

### 2.2 generate_workflow_structure

**目的**: 構造化された要件からワークフローグラフを生成

**入力**:
```typescript
interface GenerateWorkflowInput {
  app_name: string;
  workflow_type: WorkflowType;
  required_nodes: RequiredNode[];
  suggested_features?: string[];
  complexity_level: ComplexityLevel;
  layout_preference?: "horizontal" | "vertical" | "auto";
}
```

**出力**:
```typescript
interface GenerateWorkflowOutput {
  nodes: WorkflowNode[];
  edges: WorkflowEdge[];
  layout_info: {
    width: number;
    height: number;
    node_spacing: number;
  };
  validation_warnings?: string[];
}

interface WorkflowNode {
  id: string;
  data: {
    type: string;
    title: string;
    description?: string;
    config?: Record<string, any>;
  };
  position: {
    x: number;
    y: number;
  };
  dimensions?: {
    width: number;
    height: number;
  };
}

interface WorkflowEdge {
  id: string;
  source: string;
  target: string;
  sourceHandle?: string;  // 条件分岐用
  data?: {
    label?: string;
    condition?: string;
  };
}
```

### 2.3 create_dsl_yaml

**目的**: ワークフロー構造からDify DSL YAMLを生成

**入力**:
```typescript
interface CreateDslInput {
  app_metadata: {
    name: string;
    description?: string;
    icon?: string;
    icon_background?: string;
  };
  workflow_type: WorkflowType;
  nodes: WorkflowNode[];
  edges: WorkflowEdge[];
  features?: string[];
  model_config?: ModelConfig;
  environment_variables?: EnvironmentVariable[];
}

interface ModelConfig {
  provider: string;
  model_name: string;
  parameters?: {
    temperature?: number;
    max_tokens?: number;
    top_p?: number;
  };
}

interface EnvironmentVariable {
  name: string;
  type: "string" | "number" | "boolean";
  default_value?: any;
  required: boolean;
}
```

**出力**:
```typescript
interface CreateDslOutput {
  yaml_content: string;        // 生成されたYAML
  dependencies: Dependency[];  // 検出された依存関係
  warnings?: string[];        // 生成時の警告
  metadata: {
    version: string;          // DSLバージョン
    generated_at: string;     // 生成日時
    checksum: string;         // YAML内容のチェックサム
  };
}

interface Dependency {
  type: "model" | "tool" | "plugin";
  identifier: string;
  version?: string;
  required: boolean;
}
```

### 2.4 validate_dsl

**目的**: 生成されたDSLの妥当性を検証

**入力**:
```typescript
interface ValidateDslInput {
  dsl_yaml: string;
  validation_level?: ValidationLevel;
  custom_rules?: ValidationRule[];
  target_version?: string;  // Difyバージョン
}

type ValidationLevel = "strict" | "normal" | "lenient";

interface ValidationRule {
  name: string;
  type: "error" | "warning" | "info";
  check: (dsl: any) => boolean;
  message: string;
}
```

**出力**:
```typescript
interface ValidateDslOutput {
  valid: boolean;
  issues: ValidationIssue[];
  auto_fixable: string[];      // 自動修正可能な問題ID
  summary: {
    error_count: number;
    warning_count: number;
    info_count: number;
  };
  suggestions?: Suggestion[];
}

interface ValidationIssue {
  id: string;
  level: "error" | "warning" | "info";
  path: string;               // YAML内のパス (例: "workflow.nodes[0].data.type")
  message: string;
  details?: string;
  suggestion?: string;
  line_number?: number;
  column_number?: number;
}

interface Suggestion {
  type: "performance" | "security" | "best_practice";
  description: string;
  example?: string;
}
```

### 2.5 optimize_dsl

**目的**: DSLを様々な観点から最適化

**入力**:
```typescript
interface OptimizeDslInput {
  dsl_yaml: string;
  optimization_goals: OptimizationGoal[];
  constraints?: OptimizationConstraint[];
  preserve_functionality?: boolean;  // デフォルト: true
}

type OptimizationGoal = "performance" | "security" | "cost" | "maintainability";

interface OptimizationConstraint {
  type: "max_cost" | "max_latency" | "required_model" | "custom";
  value: any;
  strict: boolean;
}
```

**出力**:
```typescript
interface OptimizeDslOutput {
  optimized_dsl: string;
  changes: OptimizationChange[];
  metrics: OptimizationMetrics;
  rollback_info: {
    can_rollback: boolean;
    original_dsl: string;
    rollback_instructions?: string;
  };
}

interface OptimizationChange {
  id: string;
  type: OptimizationGoal;
  description: string;
  impact: {
    positive: string[];
    negative?: string[];
    neutral?: string[];
  };
  risk_level: "low" | "medium" | "high";
  applied: boolean;
}

interface OptimizationMetrics {
  before: MetricSet;
  after: MetricSet;
  improvements: {
    [key: string]: {
      value: number;
      unit: string;
      percentage: number;
    };
  };
}

interface MetricSet {
  estimated_cost?: number;
  estimated_latency_ms?: number;
  security_score?: number;
  maintainability_index?: number;
  token_usage?: {
    input: number;
    output: number;
  };
}
```

## 3. 拡張ツールインターフェース

### 3.1 retrieve_memory

**目的**: 過去の知識とパターンを検索・活用

**入力**:
```typescript
interface RetrieveMemoryInput {
  query: string;
  search_type: SearchType;
  filters?: SearchFilters;
  limit?: number;              // デフォルト: 10
  include_metadata?: boolean;  // デフォルト: true
}

type SearchType = "pattern" | "user_prefs" | "domain" | "all";

interface SearchFilters {
  user_id?: string;
  workspace_id?: string;
  date_range?: {
    from?: string;
    to?: string;
  };
  complexity?: ComplexityLevel;
  node_types?: string[];
  success_rate_min?: number;
  tags?: string[];
}
```

**出力**:
```typescript
interface RetrieveMemoryOutput {
  results: MemoryResult[];
  total_count: number;
  search_metadata: {
    query_embedding?: number[];
    search_time_ms: number;
    index_version: string;
  };
  suggested_patterns?: string[];
}

interface MemoryResult {
  id: string;
  type: "pattern" | "preference" | "knowledge";
  content: {
    title?: string;
    description: string;
    dsl_snippet?: string;
    metadata?: Record<string, any>;
  };
  relevance_score: number;  // 0-1
  usage_stats: {
    times_used: number;
    success_rate: number;
    last_used: string;
    created_at: string;
  };
  source?: {
    type: "user" | "system" | "community";
    identifier?: string;
  };
}
```

### 3.2 cost_estimator

**目的**: ワークフローの実行コストとパフォーマンスを推定

**入力**:
```typescript
interface CostEstimatorInput {
  workflow_structure: {
    nodes: WorkflowNode[];
    edges: WorkflowEdge[];
  };
  execution_params: ExecutionParams;
  pricing_model?: PricingModel;  // カスタム料金モデル
}

interface ExecutionParams {
  expected_requests_per_day: number;
  average_input_tokens: number;
  average_context_tokens?: number;
  peak_concurrent_users?: number;
  region?: string;
}

interface PricingModel {
  llm_pricing?: {
    [provider: string]: {
      [model: string]: {
        input_per_1k: number;
        output_per_1k: number;
      };
    };
  };
  api_pricing?: {
    [service: string]: {
      per_request: number;
      per_gb?: number;
    };
  };
}
```

**出力**:
```typescript
interface CostEstimatorOutput {
  cost_breakdown: CostBreakdown;
  performance_metrics: PerformanceMetrics;
  optimization_suggestions: OptimizationSuggestion[];
  confidence_interval: {
    low: number;
    high: number;
    confidence: number;  // 例: 0.95
  };
}

interface CostBreakdown {
  llm_costs: LLMCost[];
  api_costs: APICost[];
  infrastructure_costs?: InfraCost[];
  total_daily_cost: number;
  total_monthly_cost: number;
  cost_per_request: number;
}

interface LLMCost {
  node_id: string;
  provider: string;
  model: string;
  estimated_tokens: {
    input: number;
    output: number;
    total: number;
  };
  cost_per_execution: number;
  daily_cost: number;
  percentage_of_total: number;
}

interface PerformanceMetrics {
  estimated_latency_ms: {
    p50: number;
    p90: number;
    p99: number;
  };
  throughput_rps: number;
  bottlenecks: Bottleneck[];
  scalability_factor: number;
}

interface Bottleneck {
  node_id: string;
  type: "latency" | "throughput" | "cost";
  impact: "high" | "medium" | "low";
  description: string;
}

interface OptimizationSuggestion {
  type: "model_downgrade" | "caching" | "batching" | "parallel_execution";
  description: string;
  potential_savings: {
    cost_reduction: number;
    latency_reduction: number;
  };
  implementation_effort: "low" | "medium" | "high";
  risk_level: "low" | "medium" | "high";
}
```

### 3.3 security_scan

**目的**: セキュリティ脆弱性とコンプライアンス違反を検出

**入力**:
```typescript
interface SecurityScanInput {
  dsl_yaml: string;
  scan_options?: ScanOptions;
  compliance_standards?: ComplianceStandard[];
  organization_policies?: OrganizationPolicy[];
}

interface ScanOptions {
  scan_depth: "shallow" | "normal" | "deep";
  check_external_connections: boolean;
  check_data_exposure: boolean;
  check_injection_vulnerabilities: boolean;
  custom_patterns?: SecurityPattern[];
}

type ComplianceStandard = "GDPR" | "HIPAA" | "SOC2" | "PCI-DSS" | "ISO27001";

interface OrganizationPolicy {
  name: string;
  rules: PolicyRule[];
}

interface PolicyRule {
  type: string;
  condition: string;
  severity: "critical" | "high" | "medium" | "low";
}

interface SecurityPattern {
  name: string;
  pattern: string;  // 正規表現
  severity: "critical" | "high" | "medium" | "low";
  description: string;
}
```

**出力**:
```typescript
interface SecurityScanOutput {
  vulnerabilities: Vulnerability[];
  compliance_issues: ComplianceIssue[];
  risk_assessment: RiskAssessment;
  auto_fixable: string[];  // 脆弱性ID
  security_score: number;  // 0-100
  recommendations: SecurityRecommendation[];
}

interface Vulnerability {
  id: string;
  type: VulnerabilityType;
  severity: "critical" | "high" | "medium" | "low";
  location: {
    path: string;
    line_number?: number;
    node_id?: string;
  };
  description: string;
  cwe_id?: string;  // Common Weakness Enumeration
  owasp_category?: string;
  remediation: {
    description: string;
    example?: string;
    auto_fixable: boolean;
  };
}

type VulnerabilityType = 
  | "hardcoded_secret"
  | "unencrypted_pii"
  | "excessive_permissions"
  | "injection_risk"
  | "insecure_communication"
  | "missing_authentication"
  | "data_exposure"
  | "vulnerable_dependency";

interface ComplianceIssue {
  standard: ComplianceStandard;
  requirement: string;
  violation_description: string;
  affected_nodes: string[];
  remediation_required: boolean;
  remediation_steps?: string[];
}

interface RiskAssessment {
  overall_risk_level: "critical" | "high" | "medium" | "low";
  risk_factors: {
    data_sensitivity: number;
    external_exposure: number;
    authentication_strength: number;
    encryption_usage: number;
  };
  attack_surface: {
    external_apis: number;
    user_inputs: number;
    data_outputs: number;
  };
}

interface SecurityRecommendation {
  priority: "high" | "medium" | "low";
  category: string;
  description: string;
  implementation_guide?: string;
  reference_links?: string[];
}
```

### 3.4 parse_external_schema

**目的**: 外部APIスキーマを解析してワークフロー統合を支援

**入力**:
```typescript
interface ParseSchemaInput {
  schema_type: SchemaType;
  schema_content: string;
  parse_options?: ParseOptions;
  extract_operations?: string[];  // 特定操作のみ抽出
}

type SchemaType = "openapi" | "graphql" | "sql" | "json_schema" | "protobuf";

interface ParseOptions {
  include_deprecated: boolean;
  resolve_references: boolean;
  generate_examples: boolean;
  simplify_complex_types: boolean;
}
```

**出力**:
```typescript
interface ParseSchemaOutput {
  parsed_schema: ParsedSchema;
  suggested_nodes: SuggestedNode[];
  integration_guide: IntegrationGuide;
  warnings?: string[];
}

interface ParsedSchema {
  type: SchemaType;
  version?: string;
  title?: string;
  description?: string;
  
  // OpenAPI specific
  endpoints?: APIEndpoint[];
  
  // GraphQL specific
  queries?: GraphQLOperation[];
  mutations?: GraphQLOperation[];
  subscriptions?: GraphQLOperation[];
  
  // SQL specific
  tables?: SQLTable[];
  
  // 共通
  data_models?: DataModel[];
  relationships?: Relationship[];
}

interface APIEndpoint {
  method: "GET" | "POST" | "PUT" | "DELETE" | "PATCH";
  path: string;
  operation_id?: string;
  summary?: string;
  parameters: Parameter[];
  request_body?: RequestBody;
  responses: Response[];
  security?: SecurityRequirement[];
}

interface SuggestedNode {
  type: "http-request" | "code" | "tool";
  title: string;
  description: string;
  configuration: {
    // ノードタイプ固有の設定
    [key: string]: any;
  };
  example_usage?: string;
}

interface IntegrationGuide {
  authentication_method?: AuthMethod;
  rate_limiting?: RateLimit;
  error_handling: ErrorHandling[];
  best_practices: string[];
  example_workflow?: string;  // YAML snippet
}

interface AuthMethod {
  type: "api_key" | "oauth2" | "basic" | "bearer" | "custom";
  configuration: Record<string, any>;
  setup_instructions: string[];
}
```

### 3.5 telemetry_logger

**目的**: ワークフロー実行のメトリクスを記録・分析

**入力**:
```typescript
interface TelemetryLoggerInput {
  workflow_id: string;
  execution_id: string;
  execution_result: ExecutionResult;
  user_feedback?: UserFeedback;
  custom_metrics?: Record<string, any>;
}

interface ExecutionResult {
  success: boolean;
  start_time: string;
  end_time: string;
  duration_ms: number;
  
  node_executions: NodeExecution[];
  
  resource_usage: {
    tokens_used: {
      input: number;
      output: number;
      total: number;
    };
    api_calls: number;
    memory_mb?: number;
    cpu_percent?: number;
  };
  
  error?: {
    type: string;
    message: string;
    stack_trace?: string;
    node_id?: string;
  };
}

interface NodeExecution {
  node_id: string;
  node_type: string;
  start_time: string;
  duration_ms: number;
  success: boolean;
  tokens_used?: {
    input: number;
    output: number;
  };
  error?: string;
}

interface UserFeedback {
  satisfaction_score: number;  // 1-5
  result_quality: "excellent" | "good" | "fair" | "poor";
  modifications_made?: string[];
  comments?: string;
  would_recommend: boolean;
}
```

**出力**:
```typescript
interface TelemetryLoggerOutput {
  logged: boolean;
  log_id: string;
  
  insights: ExecutionInsights;
  
  anomalies?: Anomaly[];
  
  aggregated_stats?: {
    success_rate_7d: number;
    avg_duration_7d: number;
    cost_trend_7d: "increasing" | "stable" | "decreasing";
  };
}

interface ExecutionInsights {
  performance_analysis: {
    slowest_nodes: SlowNode[];
    optimization_opportunities: string[];
    baseline_comparison?: {
      duration_percentile: number;
      token_usage_percentile: number;
    };
  };
  
  error_analysis?: {
    error_pattern?: string;
    similar_errors_count: number;
    suggested_fixes?: string[];
  };
  
  usage_patterns: {
    peak_usage_times?: string[];
    common_parameter_values?: Record<string, any>;
    workflow_variations?: number;
  };
}

interface SlowNode {
  node_id: string;
  avg_duration_ms: number;
  percentage_of_total: number;
  execution_count: number;
}

interface Anomaly {
  type: "performance" | "error_rate" | "usage_pattern";
  description: string;
  severity: "high" | "medium" | "low";
  detected_at: string;
  affected_metrics: string[];
}
```

## 4. エラー処理

### 4.1 共通エラー型

```typescript
interface ToolError {
  code: string;               // 例: "INVALID_INPUT", "PROCESSING_ERROR"
  message: string;            // ユーザー向けメッセージ
  details?: string;           // 技術的な詳細
  timestamp: string;
  tool_name: string;
  recoverable: boolean;       // 回復可能かどうか
  suggestions?: string[];     // 解決策の提案
  related_docs?: string[];    // 関連ドキュメントURL
}
```

### 4.2 エラーコード体系

| コード範囲 | 説明 |
|-----------|------|
| 1000-1999 | 入力検証エラー |
| 2000-2999 | 処理エラー |
| 3000-3999 | 外部サービスエラー |
| 4000-4999 | リソース制限エラー |
| 5000-5999 | 内部エラー |

## 5. バージョニング

### 5.1 インターフェースバージョン管理
- セマンティックバージョニング採用
- 後方互換性の維持（メジャーバージョンアップまで）
- 非推奨フィールドの明確なマーキング

### 5.2 マイグレーションサポート
- バージョン間の自動変換
- 非推奨機能の使用警告
- 移行ガイドの提供