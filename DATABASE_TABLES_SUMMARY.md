# Dify Database Tables Summary

## Quick Reference: All Database Tables

### Account & Authentication (7 tables)
| Table | Purpose | Key Fields |
|-------|---------|------------|
| `accounts` | User accounts | email, password, status, role |
| `tenants` | Workspaces/Organizations | name, plan, status |
| `tenant_account_joins` | User-workspace membership | tenant_id, account_id, role |
| `account_integrates` | OAuth/SSO integrations | provider, open_id, encrypted_token |
| `invitation_codes` | Invitation system | code, status, batch |
| `account_plugin_permissions` | Plugin permissions | tenant_id, install_permission, debug_permission |
| `tenant_plugin_auto_upgrade_strategies` | Plugin auto-upgrade | strategy_setting, upgrade_mode |

### Applications (14 tables)
| Table | Purpose | Key Fields |
|-------|---------|------------|
| `apps` | Applications | mode, status, enable_site, enable_api |
| `app_model_configs` | Model configs | provider, model_id, configs, pre_prompt |
| `sites` | Public sites | app_id, title, domain |
| `conversations` | Chat sessions | app_id, status, from_source |
| `messages` | Chat messages | conversation_id, query, answer |
| `message_agent_thoughts` | Agent reasoning | message_id, tool, observation |
| `message_files` | Message attachments | message_id, type, url |
| `message_annotations` | User feedback | message_id, content, account_id |
| `message_feedback` | Rating/feedback | message_id, rating |
| `message_chains` | Message threading | message_id |
| `end_users` | External users | session_id, type |
| `app_annotations` | App-level annotations | app_id, question, answer |
| `app_annotation_hit_history` | Annotation usage | annotation_id, score |
| `app_mcp_servers` | MCP server configs | app_id, server_config |

### Datasets & Knowledge (12 tables)
| Table | Purpose | Key Fields |
|-------|---------|------------|
| `datasets` | Knowledge bases | name, indexing_technique, provider |
| `documents` | Documents | dataset_id, name, indexing_status |
| `document_segments` | Text chunks | document_id, content, tokens, hash |
| `embeddings` | Embedding cache | hash, model_name, embedding |
| `app_dataset_joins` | App-dataset links | app_id, dataset_id |
| `dataset_keyword_tables` | Keyword index | dataset_id, keyword_table |
| `dataset_process_rules` | Processing rules | dataset_id, mode, rules |
| `dataset_queries` | Query logs | dataset_id, content, source |
| `dataset_permissions` | Access control | dataset_id, account_id |
| `external_knowledge_apis` | External knowledge | name, endpoint, settings |
| `external_knowledge_bindings` | Dataset bindings | dataset_id, external_knowledge_api_id |
| `whitelists` | Access whitelist | tenant_id, user_id |

### Workflows (8 tables)
| Table | Purpose | Key Fields |
|-------|---------|------------|
| `workflows` | Workflow definitions | app_id, type, version, graph |
| `workflow_runs` | Execution history | workflow_id, status, total_tokens |
| `workflow_node_executions` | Node executions | workflow_run_id, node_id, status |
| `workflow_node_execution_offload` | Offloaded data | workflow_node_execution_id, data |
| `workflow_app_logs` | App logs | app_id, workflow_run_id |
| `workflow_pauses` | Pause states | workflow_run_id, node_id |
| `conversation_variables` | Workflow variables | app_id, conversation_id, data |
| `workflow_draft_variables` | Draft variables | app_id, node_execution_id |

### Providers & Models (7 tables)
| Table | Purpose | Key Fields |
|-------|---------|------------|
| `providers` | Provider configs | provider_name, provider_type, is_valid |
| `provider_models` | Model configs | provider_name, model_name, model_type |
| `provider_model_settings` | Model settings | provider_name, model_name, settings |
| `provider_credentials` | Provider credentials | provider_name, encrypted_credentials |
| `provider_model_credentials` | Model credentials | provider_model_id, encrypted_credentials |
| `load_balancing_model_configs` | Load balancing | tenant_id, provider_name, configs |
| `tenant_default_models` | Default models | tenant_id, provider_name, model_name |

### Tools & Extensions (11 tables)
| Table | Purpose | Key Fields |
|-------|---------|------------|
| `tool_builtin_providers` | Built-in tools | tenant_id, provider, encrypted_credentials |
| `tool_api_providers` | API tools | tenant_id, name, schema |
| `tool_workflow_providers` | Workflow tools | tenant_id, workflow_tool_id |
| `tool_model_invokes` | Tool usage logs | tool_type, provider, model |
| `tool_files` | Tool file uploads | tenant_id, name, file_key |
| `tool_labels` | Tool categories | name |
| `tool_label_bindings` | Tool categorization | tool_id, label_id |
| `tool_conversation_variables` | Tool state | conversation_id, variables |
| `tool_oauth_system_clients` | System OAuth | plugin_id, provider |
| `tool_oauth_tenant_clients` | Tenant OAuth | tenant_id, plugin_id, provider |
| `tool_mcp_providers` | MCP providers | tenant_id, provider_name, config |

### Triggers & Scheduling (5 tables)
| Table | Purpose | Key Fields |
|-------|---------|------------|
| `app_triggers` | App triggers | app_id, type, config |
| `trigger_subscriptions` | Subscriptions | tenant_id, app_id, trigger_id |
| `workflow_schedule_plans` | Schedules | tenant_id, workflow_id, cron |
| `trigger_oauth_system_clients` | System OAuth | plugin_id, provider |
| `trigger_oauth_tenant_clients` | Tenant OAuth | tenant_id, plugin_id, provider |

### API & Tokens (3 tables)
| Table | Purpose | Key Fields |
|-------|---------|------------|
| `api_tokens` | API keys | app_id, dataset_id, token, type |
| `api_requests` | Request logs | api_token_id, path, request, response |
| `api_based_extensions` | Extensions | tenant_id, name, api_endpoint |

### Task Management (2 tables)
| Table | Purpose | Key Fields |
|-------|---------|------------|
| `celery_taskmeta` | Celery tasks | task_id, status, result |
| `celery_tasksetmeta` | Task sets | taskset_id, result |

### Supporting Tables (8 tables)
| Table | Purpose | Key Fields |
|-------|---------|------------|
| `tags` | Tags | tenant_id, type, name |
| `tag_bindings` | Tag associations | tenant_id, tag_id, target_id |
| `upload_files` | File uploads | tenant_id, key, name, size |
| `operation_logs` | Audit logs | tenant_id, account_id, action |
| `recommended_apps` | Recommendations | app_id, language, category |
| `installed_apps` | Installations | tenant_id, app_id |
| `pinned_conversations` | Pinned chats | app_id, conversation_id |
| `saved_messages` | Saved messages | app_id, message_id |
| `dify_setups` | Setup tracking | version, setup_at |
| `dataset_retriever_resources` | Retrieval config | app_id, retriever_resource |
| `trace_app_configs` | Tracing config | app_id, tracing_config |
| `tidb_auth_bindings` | TiDB auth | tenant_id, access_key |
| `datasource_bindings` | Data sources | tenant_id, provider, credentials |

## Table Count by Category

- **Account & Auth**: 7 tables
- **Applications**: 14 tables
- **Datasets & Knowledge**: 12 tables
- **Workflows**: 8 tables
- **Providers & Models**: 7 tables
- **Tools & Extensions**: 11 tables
- **Triggers & Scheduling**: 5 tables
- **API & Tokens**: 3 tables
- **Task Management**: 2 tables
- **Supporting**: 13 tables

**Total**: ~80+ tables

## Key Relationship Patterns

### 1. Multi-Tenancy
Almost all tables include `tenant_id` for workspace isolation:
```
tenant → accounts (via tenant_account_joins)
tenant → apps
tenant → datasets
tenant → providers
tenant → tools
```

### 2. App-Centric Relations
```
app → app_model_config
app → workflow
app → conversations → messages
app → app_dataset_joins → dataset
app → sites
app → api_tokens
```

### 3. Dataset-Document Hierarchy
```
dataset → documents → document_segments
dataset → app_dataset_joins
dataset → embeddings
dataset → dataset_keyword_tables
```

### 4. Workflow Execution Chain
```
workflow → workflow_runs → workflow_node_executions
workflow → conversation_variables
workflow_node_executions → workflow_node_execution_offload
```

### 5. Provider-Model Structure
```
provider → provider_models
provider → provider_credentials
provider_model → provider_model_credentials
tenant → tenant_default_models
```

## Common Field Patterns

### Standard Fields (Most Tables)
- `id` (UUID v7, primary key)
- `tenant_id` (UUID, foreign key)
- `created_at` (timestamp)
- `updated_at` (timestamp)
- `created_by` / `updated_by` (UUID)

### Status Tracking
- `status` (enum: waiting, processing, completed, error, etc.)
- `enabled` / `disabled_at` / `disabled_by`
- `archived` (soft delete)

### Credential Storage
- `encrypted_credentials`
- `encrypted_oauth_params`
- `encrypted_token`

## UUID Strategy

- **Primary Keys**: UUIDv7 (time-ordered)
- **Benefits**:
  - Natural ordering by creation time
  - Distributed generation
  - Index-friendly
  - 128-bit uniqueness

## Index Strategy Examples

```sql
-- Tenant isolation
CREATE INDEX ON apps(tenant_id);
CREATE INDEX ON datasets(tenant_id);

-- Foreign keys
CREATE INDEX ON messages(conversation_id);
CREATE INDEX ON documents(dataset_id);

-- Composite for queries
CREATE INDEX ON conversations(app_id, from_source, from_end_user_id);
CREATE INDEX ON workflow_runs(tenant_id, app_id);

-- Unique constraints
CREATE UNIQUE INDEX ON providers(tenant_id, provider_name, provider_type, quota_type);
CREATE UNIQUE INDEX ON tenant_account_joins(tenant_id, account_id);
```

## Data Types Used

- **UUID**: Primary keys, foreign keys
- **String(N)**: Text with length limits
- **Text**: Unlimited text
- **JSONB**: Flexible structured data
- **ARRAY**: Multi-value fields
- **Boolean**: Flags
- **Integer/BigInteger**: Counts, limits
- **DateTime**: Timestamps
- **Decimal**: Precision numbers
- **Enum** (via String): Status values

## Migration Naming Convention

Format: `YYYY_MM_DD_HHMM-{hash}_{description}.py`

Examples:
- `2025_07_22_0019-375fe79ead14_oauth_refresh_token.py`
- `2025_08_13_1605-0e154742a5fa_add_provider_model_multi_credential.py`
- `2025_09_17_1515-68519ad5cd18_knowledge_pipeline_migrate.py`
