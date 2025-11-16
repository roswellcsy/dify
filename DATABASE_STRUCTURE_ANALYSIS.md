# Dify Database Structure Analysis

## Overview

Dify uses **PostgreSQL** as its primary relational database with **SQLAlchemy** as the ORM and **Alembic** for database migrations. The database architecture follows Domain-Driven Design (DDD) principles with clean separation of concerns.

## Database Configuration

### Connection Settings
- **Database**: PostgreSQL
- **Default Database Name**: `dify`
- **Default Port**: 5432
- **Connection Pooling**: Enabled with pre-ping
- **Pool Timeout**: 30 seconds

Configuration is managed through environment variables:
```
DB_USERNAME=postgres
DB_PASSWORD=difyai123456
DB_HOST=localhost
DB_PORT=5432
DB_DATABASE=dify
SQLALCHEMY_POOL_PRE_PING=true
SQLALCHEMY_POOL_TIMEOUT=30
```

### ORM Setup
- **ORM**: SQLAlchemy with Flask-SQLAlchemy
- **Base Class**: `TypeBase` (MappedAsDataclass, DeclarativeBase)
- **Metadata**: Custom naming conventions for indexes and constraints
- **UUID Extension**: Uses PostgreSQL `uuid-ossp` extension and custom `uuidv7()` function

## Database Architecture

### Base Model Structure

**Location**: `/api/models/base.py`

The database uses two base classes:

1. **Base**: Standard DeclarativeBase
2. **TypeBase**: MappedAsDataclass + DeclarativeBase (modern approach with dataclass support)
3. **DefaultFieldsMixin**: Provides common fields for all models
   - `id` (UUID v7, primary key)
   - `created_at` (DateTime with server default)
   - `updated_at` (DateTime with auto-update)

### Naming Conventions

Defined in `/api/models/engine.py`:
```python
POSTGRES_INDEXES_NAMING_CONVENTION = {
    "ix": "%(column_0_label)s_idx",
    "uq": "%(table_name)s_%(column_0_name)s_key",
    "ck": "%(table_name)s_%(constraint_name)s_check",
    "fk": "%(table_name)s_%(column_0_name)s_fkey",
    "pk": "%(table_name)s_pkey",
}
```

## Core Database Models

### 1. Account & Tenant Management (`/api/models/account.py`)

#### **accounts** Table
- User accounts with authentication
- Fields: name, email, password, avatar, interface settings, timezone
- Supports multiple authentication providers via `account_integrates`
- Tracks last login and activity

#### **tenants** Table
- Workspace/organization management
- Fields: name, plan, status, custom_config
- Encryption support via `encrypt_public_key`

#### **tenant_account_joins** Table
- Many-to-many relationship between accounts and tenants
- Role-based access control (RBAC):
  - `owner`: Full control
  - `admin`: Administrative privileges
  - `editor`: Edit permissions
  - `normal`: Standard user
  - `dataset_operator`: Dataset-specific operations

#### **account_integrates** Table
- OAuth and SSO integrations
- Supports multiple identity providers

#### **invitation_codes** Table
- Invitation system for tenant onboarding

#### **account_plugin_permissions** Table
- Plugin installation and debug permissions per tenant

#### **tenant_plugin_auto_upgrade_strategies** Table
- Auto-upgrade configuration for plugins

### 2. Applications (`/api/models/model.py`)

#### **apps** Table
Core application entity supporting multiple modes:
- **Modes**: completion, workflow, chat, advanced-chat, agent-chat, channel, rag-pipeline
- **Features**:
  - Site and API enablement
  - Rate limiting (RPM/RPH)
  - Tracing configuration
  - Icon customization (image/emoji)
  - Universal apps support

#### **app_model_configs** Table
- Model configuration per app
- Stores prompts, suggested questions, agent mode settings
- Links to provider models

#### **sites** Table
- Public-facing site configurations for apps

#### **conversations** Table
- Chat conversation management
- Links to apps, model configs, and end users
- Tracks conversation status and metadata

#### **messages** Table
- Individual messages within conversations
- Agent thought tracking
- File attachments
- Feedback and annotations
- Supports message chaining

#### **message_agent_thoughts** Table
- Agent reasoning and tool invocation logs

#### **message_files** Table
- File attachments to messages

#### **message_annotations** Table
- User annotations and feedback on messages

#### **end_users** Table
- External application users (non-workspace members)

### 3. Datasets & Knowledge Base (`/api/models/dataset.py`)

#### **datasets** Table
- Knowledge base containers
- **Indexing Techniques**: high_quality, economy
- **Providers**: vendor, external
- **Permissions**: only_me, all_team_members, partial_members
- Supports embedding models and retrieval configurations
- RAG pipeline support

#### **documents** Table
- Individual documents within datasets
- Supports multiple data sources
- Indexing status tracking
- Document versioning and archiving

#### **document_segments** Table
- Chunked document segments for vector search
- Keyword extraction
- Hit count tracking
- Enable/disable functionality
- Parent-child chunk relationships

#### **app_dataset_joins** Table
- Links applications to datasets (knowledge bases)

#### **dataset_permissions** Table
- Granular access control for datasets

#### **dataset_queries** Table
- Query history and analytics

#### **external_knowledge_apis** Table
- External knowledge source integrations

#### **external_knowledge_bindings** Table
- Dataset bindings to external knowledge sources

#### **whitelists** Table
- Dataset access whitelisting

### 4. Workflows (`/api/models/workflow.py`)

#### **workflows** Table
- Workflow definitions (graph-based)
- **Types**: workflow, chat, rag-pipeline
- Version management (draft + published versions)
- Graph structure (nodes and edges)
- Environment variables
- Conversation variables
- RAG pipeline variables

#### **workflow_runs** Table
- Execution history of workflows
- Status tracking, token usage, metrics
- File references
- Execution metadata

#### **workflow_node_executions** Table
- Individual node execution records
- Inputs, outputs, execution time
- Error tracking

#### **workflow_node_execution_offload** Table
- Offloaded execution data for large payloads

#### **workflow_app_logs** Table
- Application-level workflow logs

#### **workflow_pauses** Table
- Pause/resume workflow execution support

#### **conversation_variables** Table
- Variables persisted across conversation turns

### 5. Provider & Model Management (`/api/models/provider.py`)

#### **providers** Table
- LLM and service provider configurations
- **Types**: custom, system
- **Quota Types**: paid, free, trial
- Credential management
- Usage tracking

#### **provider_models** Table
- Individual model configurations
- Model-specific credentials
- Validation status

#### **provider_model_settings** Table
- Model-specific settings and parameters

#### **load_balancing_model_configs** Table
- Load balancing across multiple model instances

#### **tenant_default_models** Table
- Default model selection per tenant

#### **tenant_preferred_model_providers** Table
- Provider preferences

### 6. Tools & Extensions (`/api/models/tools.py`)

#### **tool_builtin_providers** Table
- Built-in tool provider configurations
- Credential storage

#### **tool_api_providers** Table
- Custom API tool integrations
- OpenAPI/Swagger schema support

#### **tool_workflow_providers** Table
- Workflow-based tools

#### **tool_model_invokes** Table
- Tool invocation logs with model context

#### **tool_files** Table
- File uploads for tools
- Conversation context

#### **tool_labels** Table
- Tool categorization

#### **tool_label_bindings** Table
- Many-to-many tool-label relationships

#### **tool_conversation_variables** Table
- Tool-specific conversation state

#### **tool_oauth_system_clients** Table
- System-level OAuth configurations for tools

#### **tool_oauth_tenant_clients** Table
- Tenant-level OAuth configurations for tools

### 7. Triggers & Automation (`/api/models/trigger.py`)

#### **app_triggers** Table
- Event-based triggers for apps
- **Types**: webhook, schedule, etc.

#### **trigger_subscriptions** Table
- Subscription management for triggers

#### **trigger_oauth_system_clients** Table
- OAuth for trigger integrations

#### **trigger_oauth_tenant_clients** Table
- Tenant-specific trigger OAuth

#### **workflow_schedule_plans** Table
- Scheduled workflow executions

### 8. API & Authentication

#### **api_tokens** Table
- API access tokens
- Scoped to apps or datasets

#### **api_requests** Table
- API request logging

### 9. Task Management

#### **celery_taskmeta** Table
- Celery async task metadata

#### **celery_tasksetmeta** Table
- Celery task sets

### 10. Supporting Tables

#### **tags** Table
- Tagging system

#### **tag_bindings** Table
- Polymorphic tag associations

#### **upload_files** Table
- File upload management

#### **operation_logs** Table
- Audit trail

#### **recommended_apps** Table
- App recommendations

#### **installed_apps** Table
- App installation tracking

## Migration System

### Alembic Configuration

- **Location**: `/api/migrations/`
- **Total Migrations**: 149 migration files
- **Migration Tool**: Alembic
- **Environment**: `/api/migrations/env.py`

### Migration Features

- Automatic foreign key constraint exclusion
- Online and offline migration support
- Auto-generation from model changes
- Version tracking via `dify_setups` table

### Recent Migration Patterns

Recent migrations show active development in:
- MCP (Model Context Protocol) server integration
- OAuth enhancements
- Workflow improvements
- Provider model multi-credential support
- RAG pipeline enhancements
- Rate limiting logs
- Dataset auto-disable logs

## Database Features & Extensions

### PostgreSQL Extensions Used

1. **uuid-ossp**: UUID generation
2. **Custom uuidv7()**: Time-ordered UUID function

### Advanced Features

- **JSONB columns**: For flexible schema fields (configs, metadata)
- **Array columns**: For multi-value fields
- **Full-text search**: Via keyword tables
- **Vector operations**: Integration with vector databases
- **Triggers**: Auto-update timestamps
- **Sequences**: For integer IDs (Celery tasks)

## Indexing Strategy

### Index Types

1. **Primary Keys**: UUID-based
2. **Foreign Key Indexes**: On relationship columns
3. **Composite Indexes**: Multi-column queries
4. **Unique Constraints**: Data integrity
5. **GIN Indexes**: JSONB and array columns

### Notable Indexes

- `account_email_idx`: Fast user lookup
- `app_tenant_id_idx`: Tenant isolation
- `conversation_app_from_user_idx`: User conversation queries
- `workflow_version_idx`: Version management
- `provider_tenant_id_provider_idx`: Provider lookup

## Performance Considerations

### Connection Pooling

- Pre-ping enabled to handle stale connections
- Configurable pool size and timeout

### Query Optimization

- Lazy loading for relationships
- Selective column loading
- Index coverage for common queries

### Data Partitioning

- Tenant-based isolation (soft multi-tenancy)
- Dataset and app scoping

## Security Features

### Data Protection

1. **Encryption**:
   - Encrypted credentials
   - Encrypted OAuth parameters
   - Tenant-level encryption keys

2. **Access Control**:
   - Role-based access (RBAC)
   - Permission tables
   - Tenant isolation

3. **Audit**:
   - Operation logs
   - API request tracking
   - Change timestamps

## Data Relationships

### Key Relationship Patterns

1. **Multi-tenancy**: Nearly all tables include `tenant_id`
2. **Soft Deletes**: Status fields and archive flags
3. **Versioning**: Draft vs. published versions
4. **Polymorphic Relations**: Tags, triggers
5. **Join Tables**: Many-to-many relationships

## Model Statistics

- **Total Model Files**: 19
- **Core Models**: ~70+ tables
- **Migration Files**: 149
- **Database Type**: PostgreSQL
- **ORM**: SQLAlchemy 2.x with modern typing

## Best Practices Observed

1. **Type Safety**: Full type hints with `Mapped[]`
2. **Dataclass Integration**: Using `TypeBase` for modern Python
3. **Server Defaults**: Timestamps and UUIDs
4. **Naming Conventions**: Consistent PostgreSQL style
5. **Domain Separation**: Clear model file organization
6. **Migration Discipline**: Timestamped, descriptive migrations

## Recommendations for Database Operations

### For Development

1. Always use migrations for schema changes
2. Test migrations in both directions (upgrade/downgrade)
3. Use `make type-check` before committing model changes
4. Follow the existing naming conventions

### For Production

1. Enable connection pooling
2. Monitor slow queries
3. Regular vacuum and analyze operations
4. Index maintenance for growing tables
5. Backup strategy for PostgreSQL

### For Scaling

Consider:
- Read replicas for query-heavy workloads
- Partitioning for large tables (messages, logs)
- Vector database integration for embeddings
- Caching layer (Redis) for frequently accessed data

## Conclusion

The Dify database structure is well-architected with:
- Clear domain separation
- Strong type safety
- Comprehensive audit trails
- Flexible extension points
- Production-ready features

The migration history shows active development with focus on LLM integration, workflow orchestration, and knowledge management capabilities.
