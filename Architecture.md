# Architecture overview

This page summarizes the major modules that power the OneLogin Migration Wizard and how they work together.

## Project Structure

This toolkit uses a **monorepo architecture** with three independent packages:

- **[packages/core](packages/core/)** - Core migration library and business logic
- **[packages/cli](packages/cli/)** - Command-line interface
- **[packages/gui](packages/gui/)** - Graphical user interface

Each package is independently versioned and can be installed separately.

## Core Package (`onelogin-migration-core`)

Located in `packages/core/src/onelogin_migration_core/`

### Secure Credential Management (v0.2.0+)

**Credentials Module ([credentials.py](packages/core/src/onelogin_migration_core/credentials.py))**
Enterprise-grade credential storage with multiple backend options:
- System keyring integration (macOS Keychain, Windows Credential Manager, Linux Secret Service)
- Encrypted vault with Argon2 key derivation
- Memory-only storage for testing
- Audit logging for compliance
- Automatic credential rotation support

**Secure Settings ([secure_settings.py](packages/core/src/onelogin_migration_core/secure_settings.py))**
Separates sensitive and non-sensitive configuration:
- Stores non-sensitive settings in `~/.onelogin-migration/settings.json`
- Never persists credentials to disk (keyring-only)
- Migration tools from legacy YAML configs
- Pydantic-based validation

### Configuration Management

**Config Parser ([config_parser.py](packages/core/src/onelogin_migration_core/config_parser.py))**
Handles both legacy YAML and modern secure configurations:
- YAML parsing with credential extraction
- Validation and sanitization
- Backward compatibility with v0.1.x configs

**Configuration ([config.py](packages/core/src/onelogin_migration_core/config.py))**
`MigrationSettings` dataclasses containing:
- Migration behavior toggles (dry-run, concurrency, bulk upload)
- Category selection (users, groups, apps, policies)
- Rate limit and performance settings
- Integration with secure credential storage

### API Clients ([clients.py](packages/core/src/onelogin_migration_core/clients.py))
Implements a provider-agnostic source client layer and the OneLogin target client:

- **`SourceClient` protocol** — interface all source providers must satisfy (`export_all`, `list_users`, `list_groups`, etc.)
- **`OktaSourceClient`** — Okta implementation of `SourceClient`; registered in `_PROVIDER_REGISTRY`
- **`build_source_client(settings)`** — factory that selects the correct implementation from `_PROVIDER_REGISTRY` based on `settings.source.provider`
- **`OneLoginClient`** — OneLogin target client
- Automatic rate limiting using token bucket algorithm
- Retry logic with exponential backoff for 429 errors
- Pagination support for large datasets
- Thread-local sessions for concurrent operations
- Credential retrieval from secure storage

### Database Management (`db/`)

**Connector Database ([connector_db.py](packages/core/src/onelogin_migration_core/db/connector_db.py))**
SQLite-based application connector catalog:
- OneLogin connector ID mappings
- Application metadata and mappings
- Query interface for connector lookups
- Auto-refresh from OneLogin API

**Database Manager ([database_manager.py](packages/core/src/onelogin_migration_core/db/database_manager.py))**
Centralized database operations:
- Schema migrations and versioning
- Connection pooling
- Transaction management

**Telemetry ([telemetry.py](packages/core/src/onelogin_migration_core/db/telemetry.py))**
Migration analytics and tracking:
- Migration event logging
- Performance metrics
- Success/failure statistics

### Core Migration Engine

**Migration Manager ([manager.py](packages/core/src/onelogin_migration_core/manager.py))**
Orchestrates the complete migration workflow:
- Exports data from source provider APIs via `export_from_source()`
- Transforms and maps fields between systems
- Imports users, groups, and applications to OneLogin
- Manages state persistence for resumable migrations
- Controls concurrent processing via `ThreadPoolExecutor`

**Exporters ([exporters.py](packages/core/src/onelogin_migration_core/exporters.py))**
Handles data export from the source provider:
- User profile extraction
- Group and membership export
- Application configuration export
- Timestamped snapshot generation

**Importers ([importers.py](packages/core/src/onelogin_migration_core/importers.py))**
Manages data import to OneLogin:
- User creation and updates
- Role (group) provisioning
- Application migration
- Assignment management

**Transformers ([transformers.py](packages/core/src/onelogin_migration_core/transformers.py))**
Field mapping and data transformation:
- Standard field mapping (Okta → OneLogin)
- Custom attribute normalization (camelCase → snake_case)
- Data type conversion
- Validation and sanitization

**Custom Attributes ([custom_attributes.py](packages/core/src/onelogin_migration_core/custom_attributes.py))**
Auto-provisioning of OneLogin custom attributes:
- Discovery from Okta user profiles
- Attribute name normalization
- Batch creation in OneLogin
- Validation of attribute requirements

**CSV Generator ([csv_generator.py](packages/core/src/onelogin_migration_core/csv_generator.py))**
Generates OneLogin bulk upload CSV:
- User data formatting
- Custom attribute column mapping
- Template-based generation
- OneLogin import compatibility

**State Manager ([state_manager.py](packages/core/src/onelogin_migration_core/state_manager.py))**
Resumable migration state:
- Progress checkpointing
- ID mapping (Okta → OneLogin)
- Atomic state persistence
- Recovery after interruption

**Constants ([constants.py](packages/core/src/onelogin_migration_core/constants.py))**
Centralized configuration values:
- Field mapping dictionaries
- API endpoints
- Default values
- Validation rules

### Progress Tracking (`progress.py`)
`MigrationProgress` provides real-time visibility:
- Tracks per-category completion (users, groups, apps)
- Calculates overall progress percentage
- Publishes snapshots to GUI queue and CLI logging
- Thread-safe updates during concurrent operations

## CLI Package (`onelogin-migration-cli`)

Located in `packages/cli/src/onelogin_migration_cli/`

**Main Application ([app.py](packages/cli/src/onelogin_migration_cli/app.py))**
Typer-based command-line interface with subcommands:
- `plan` - Export from source provider (read-only)
- `migrate` - Execute full migration
- `credentials` - Credential management suite
- `db` - Database management
- `telemetry` - Migration analytics

**Credentials CLI ([credentials.py](packages/cli/src/onelogin_migration_cli/credentials.py))**
Credential management commands:
- `set` - Store credentials securely
- `get` - Retrieve credentials
- `list` - View all stored credentials
- `delete` - Remove credentials
- `test` - Validate authentication
- `migrate` - Migrate from YAML configs
- `audit` - View access logs

**Database CLI ([database.py](packages/cli/src/onelogin_migration_cli/database.py))**
Database management commands:
- `init` - Initialize connector database
- `refresh` - Update from OneLogin API
- `search` - Find connector IDs
- `stats` - Database statistics

**Telemetry CLI ([telemetry.py](packages/cli/src/onelogin_migration_cli/telemetry.py))**
Analytics and reporting commands:
- `stats` - Migration statistics
- `events` - Event history
- `export` - Export analytics data

## GUI Package (`onelogin-migration-gui`)

Located in `packages/gui/src/onelogin_migration_gui/`

**Main Application ([main.py](packages/gui/src/onelogin_migration_gui/main.py))**
PySide6-based wizard orchestration

**Wizard Steps ([steps/](packages/gui/src/onelogin_migration_gui/steps/))**:
- [base.py](packages/gui/src/onelogin_migration_gui/steps/base.py) - Base step class
- [welcome.py](packages/gui/src/onelogin_migration_gui/steps/welcome.py) - Introduction
- [source.py](packages/gui/src/onelogin_migration_gui/steps/source.py) - Source provider configuration
- [target.py](packages/gui/src/onelogin_migration_gui/steps/target.py) - OneLogin configuration
- [options.py](packages/gui/src/onelogin_migration_gui/steps/options.py) - Migration settings
- [objects.py](packages/gui/src/onelogin_migration_gui/steps/objects.py) - Category selection
- [analysis.py](packages/gui/src/onelogin_migration_gui/steps/analysis.py) - Environment analysis (NEW)
- [summary.py](packages/gui/src/onelogin_migration_gui/steps/summary.py) - Pre-migration review
- [progress.py](packages/gui/src/onelogin_migration_gui/steps/progress.py) - Real-time monitoring

**Analysis Tools ([dialogs/analysis_detail/](packages/gui/src/onelogin_migration_gui/dialogs/analysis_detail/))**:
- [dialog.py](packages/gui/src/onelogin_migration_gui/dialogs/analysis_detail/dialog.py) - Analysis detail dialog
- [export/](packages/gui/src/onelogin_migration_gui/dialogs/analysis_detail/export/) - CSV/XLSX export managers
- [tables/](packages/gui/src/onelogin_migration_gui/dialogs/analysis_detail/tables/) - Data table managers
- [utils/](packages/gui/src/onelogin_migration_gui/dialogs/analysis_detail/utils/) - Formatters and validators

**Theme Management ([theme_manager.py](packages/gui/src/onelogin_migration_gui/theme_manager.py))**
Light/dark theme support and UI styling

## Migration flow

1. **Credential retrieval** - Load credentials from secure storage (keyring) or legacy YAML
2. **Configuration loading** - Parse settings and validate parameters; `build_source_client()` selects the correct `SourceClient` implementation
3. **Export phase** - Fetch all data from source provider (users, groups, memberships, apps)
4. **Attribute provisioning** - Create OneLogin custom attributes for non-standard fields
5. **Transform phase** - Map source fields to OneLogin schema (camelCase → snake_case)
6. **Import phase** - Create resources in OneLogin with rate limiting and retry
7. **State persistence** - Save progress to `migration_state.json` for resume capability

## State persistence

`migration_state.json` stores:
- Completed user/group/app identifiers
- ID mappings between source and OneLogin
- Migration checkpoint for resume after interruption
- Auto-cleaned on successful completion

## Export artifacts

**Migration artifacts** (generated in configured export directory):
- `source_export.json` - Complete export with all categories
- `{source_label}_{category}_{timestamp}.json` - Per-category snapshots
- `bulk_user_upload_{timestamp}.csv` - OneLogin CSV import format
- `migration_state.json` - State for resumable migrations

**Secure storage locations** (v0.2.0+):
- `~/.onelogin-migration/settings.json` - Non-sensitive settings (safe to backup)
- System keyring - Encrypted credentials (macOS Keychain, Windows Credential Manager, etc.)
- `~/.onelogin-migration/vault.enc` - Optional encrypted vault (Argon2)
- `~/.onelogin-migration/audit.log` - Credential access logs

## Extensibility

The dataclass-driven design makes it easy to:
- Add new migration categories (policies, etc.)
- Extend field mappings and transformations
- Customize attribute normalization rules
- Implement new export formats

### Adding a new source provider

The codebase is fully provider-agnostic at the transport and translation layers. Adding a second identity provider (e.g. Azure AD, Google Workspace) requires changes in exactly four places:

1. **`field_mapper.py`** — implement `FieldMapper` protocol with your provider's schema:
   ```python
   class AzureADFieldMapper(FieldMapper):
       def transform_user(self, raw_user): ...       # flat user dict → OneLogin payload
       def transform_group(self, raw_group): ...     # group dict → {"name": ...}
       def transform_application(self, raw_app, connector_lookup): ...
       def discover_custom_attributes(self, raw_users): ...
       def normalize_custom_attribute_name(self, source_key): ...
       # Application transform primitives (used by MigrationManager):
       def extract_app_labels(self, raw_app): ...    # all label candidates for connector lookup
       def extract_app_signon_mode(self, raw_app): ... # normalized sign-on mode or None
       def build_app_payload(self, raw_app, connector_id): ...  # OneLogin app payload
       def build_app_parameters(self, raw_app, sign_on_mode, allows_new_parameters): ...
   ```

2. **`clients.py`** — implement `SourceClient` protocol, attach the mapper, and register:
   ```python
   class AzureADSourceClient(SourceClient):
       @property
       def field_mapper(self) -> AzureADFieldMapper:
           return AzureADFieldMapper()
       # … export_all, list_users, list_groups, etc.

   _PROVIDER_REGISTRY["azure_ad"] = AzureADSourceClient
   ```

3. **`gui/steps/source.py`** — add an entry to `SOURCE_PROVIDERS`:
   ```python
   SOURCE_PROVIDERS = {
       "Okta": {"domain": {...}, "token": {...}, ...},
       "Azure AD": {"tenant_id": {...}, "client_id": {...}, "client_secret": {...}},
   }
   ```
   The `ProviderSettingsPage` widget rebuilds its form fields automatically for any schema in this dict.

4. **Config YAML** — set `source.provider: azure_ad` and supply the matching fields.

No GUI code, wizard logic, or `MigrationManager` core needs to change. The `build_source_client()` factory, provider combo dropdown, field validation, credential save/prefill, and the full transform/discovery pipeline all work generically via the `FieldMapper` and `SourceClient` protocols.

> **Provider-agnostic application transforms:** Application transformation is fully delegated through `FieldMapper`. The manager calls `field_mapper.extract_app_labels()` and `field_mapper.extract_app_signon_mode()` during the 4-tier connector ID lookup, then `field_mapper.build_app_payload()` and `field_mapper.build_app_parameters()` to build the OneLogin payload. The 4-tier lookup itself (user DB overrides → session selection → DB matching → static config) is infrastructure logic that lives in the manager and works generically for any provider.

### FieldMapper method reference

Every `FieldMapper` implementation must satisfy these nine methods. All methods receive raw provider data and return data in a shape the rest of the pipeline expects. **Return `None` (never raise) when an object cannot be transformed** — the manager skips `None` results with a warning.

#### `transform_user(raw_user) → dict | None`

Called once per user during the import phase.

| | Shape |
|---|---|
| **Input** | Provider's raw user object. For Okta: `{"id": str, "status": str, "profile": {"firstName": str, "lastName": str, "email": str, "login": str, ...}}` |
| **Return** | OneLogin user payload: `{"firstname": str, "lastname": str, "email": str, "username": str, "state": 0\|1, "external_id": str, ...}` — or `None` to skip |

`state` must be `1` (active) or `0` (inactive). `external_id` should be the source provider's unique user ID so the manager can track the mapping.

#### `transform_group(raw_group) → dict | None`

Called once per group during the import phase.

| | Shape |
|---|---|
| **Input** | Provider's raw group object. For Okta: `{"id": str, "profile": {"name": str, "description": str}}` |
| **Return** | `{"name": str}` — or `None` to skip |

#### `transform_application(raw_app, connector_lookup) → dict | None`

Simple external interface for one-shot application transforms — used in tests and tooling. The manager itself uses `build_app_payload` + `build_app_parameters` instead (see below).

| | Shape |
|---|---|
| **Input** | Raw app object + `connector_lookup: dict[str, dict[str \| None, int]]` mapping normalized label → sign-on mode → connector ID |
| **Return** | OneLogin app payload with at minimum `{"name": str, "connector_id": int}` — or `None` if no connector mapping found |

Implement by resolving the connector ID from `connector_lookup` via `extract_app_labels` / `extract_app_signon_mode`, then delegating to `build_app_payload`.

#### `discover_custom_attributes(raw_users) → set[str]`

Called once during the attribute provisioning phase, before any users are imported.

| | Shape |
|---|---|
| **Input** | List of raw user objects (same shape as `transform_user` input) |
| **Return** | Set of **normalized** attribute name strings (e.g. `{"employee_number", "cost_center"}`) |

Only include scalar string/number fields. Skip standard OneLogin fields (check `KNOWN_STANDARD_FIELDS`), `None` values, empty strings, and complex types (lists, dicts).

#### `normalize_custom_attribute_name(source_key) → str`

Called by `discover_custom_attributes` and by `CustomAttributeManager` when creating attributes.

| | Shape |
|---|---|
| **Input** | Raw field name string from the source provider (e.g. `"employeeNumber"`) |
| **Return** | Snake_case, ≤64 chars, no leading digit. Empty string → empty string. |

#### `extract_app_labels(raw_app) → list[str]`

Called by `MigrationManager._lookup_onelogin_connector_id` to collect all candidate strings for connector DB matching.

| | Shape |
|---|---|
| **Input** | Raw app object |
| **Return** | List of **normalized** (lowercased, collapsed whitespace) label strings, e.g. `["slack", "slack app"]`. Return `[]` if the app has no usable name. |

Return multiple candidates — the manager tries each in priority order until a match is found.

#### `extract_app_signon_mode(raw_app) → str | None`

Called alongside `extract_app_labels` during connector lookup.

| | Shape |
|---|---|
| **Input** | Raw app object |
| **Return** | Normalized sign-on mode string (lowercased, e.g. `"saml_2_0"`, `"openid_connect"`) — or `None` if absent |

#### `build_app_payload(raw_app, connector_id) → dict | None`

Called by `MigrationManager._transform_application` after the connector ID has been resolved via the 4-tier lookup. Builds the full OneLogin app creation payload.

| | Shape |
|---|---|
| **Input** | Raw app object + resolved `connector_id: int` |
| **Return** | `{"name": str, "connector_id": int, "visible": bool, "configuration": dict, ...}` — or `None` if the app has no usable label |

The `configuration` dict should contain provider-specific sign-on settings **with provider-only fields removed** (e.g. Okta strips `honorForceAuthn`, `attributeStatements`).

#### `build_app_parameters(raw_app, sign_on_mode, allows_new_parameters) → dict`

Called by `MigrationManager._transform_application` when `settings.pass_app_parameters` is `True`. The manager has already checked whether the OneLogin connector accepts custom parameters.

| | Shape |
|---|---|
| **Input** | Raw app, raw sign-on mode string (e.g. `"SAML_2_0"`), bool |
| **Return** | Parameter dict, e.g. `{"acs_url": str, "entity_id": str}` for SAML; `{"redirect_uris": [str]}` for OIDC. Return `{}` when `allows_new_parameters` is `False` or the app type has no extractable parameters. |

Never raise — always return a dict (possibly empty).

Tests cover:
- CLI entry points and command contracts
- Configuration parsing and validation
- Migration state management
- Progress calculation
- Client rate limiting and retry behavior
- FieldMapper protocol conformance and OktaFieldMapper implementation (`test_field_mapper.py`)
- Multi-provider SourceClient protocol and provider registry (`test_provider_abstraction.py`)
- Deprecation warnings for all legacy Okta-named APIs
