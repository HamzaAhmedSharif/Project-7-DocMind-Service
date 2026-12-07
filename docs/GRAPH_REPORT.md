# Graph Report - Project-7-DocMind-Service  (2026-11-09)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 1341 nodes · 3541 edges · 68 communities (61 shown, 7 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 271 edges (avg confidence: 0.89)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `a244de03`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 36
- Community 37
- Community 38
- Community 39
- Community 40
- Community 41
- Community 42
- Community 43
- Community 44
- Community 45
- Community 46
- Community 47
- Community 48
- Community 49
- Community 50
- Community 51
- Community 52
- Community 53
- Community 54
- Community 55
- Community 56
- Community 57
- Community 58
- Community 59
- Community 60
- Community 61
- Community 62
- Community 63

## God Nodes (most connected - your core abstractions)
1. `Settings` - 87 edges
2. `create_app()` - 61 edges
3. `ScriptedLLM` - 57 edges
4. `HashingEmbedder` - 43 edges
5. `PgStore` - 42 edges
6. `answer_question()` - 39 edges
7. `InMemoryAuthStore` - 34 edges
8. `RetrievedChunk` - 30 edges
9. `HostedLLM` - 29 edges
10. `InMemoryDocumentStore` - 29 edges

## Surprising Connections (you probably didn't know these)
- `FakeStore` --uses--> `DocumentRecord`  [INFERRED]
  tests/test_documents_api.py → docmind_service/domain.py
- `DryRunLLM` --uses--> `LLMResult`  [INFERRED]
  evaluation/redteam/run_redteam.py → docmind_service/domain.py
- `RecordingLLM` --uses--> `LLMResult`  [INFERRED]
  evaluation/redteam/run_redteam.py → docmind_service/domain.py
- `test_create_app_wires_an_in_memory_auth_store()` --uses--> `InMemoryAuthStore`  [INFERRED]
  tests/test_auth.py → docmind_service/auth.py
- `test_upload_list_delete_through_the_api()` --uses--> `InMemoryAuthStore`  [INFERRED]
  tests/test_db.py → docmind_service/auth.py

## Import Cycles
- None detected.

## Communities (68 total, 7 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.08
Nodes (40): ProviderError, _duration_seconds(), HostedLLM, _retry_after(), TokenBucket, threshold_from(), build_inputs(), capacity() (+32 more)

### Community 1 - "Community 1"
Cohesion: 0.06
Nodes (38): Chunk, chunk_pages(), extract_pages(), IngestError, prepare_document(), PreparedDocument, api_query(), fetch_license() (+30 more)

### Community 2 - "Community 2"
Cohesion: 0.08
Nodes (29): record(), used_today(), main(), recompute(), chunk_texts(), create_key(), docker(), ensure_corpus() (+21 more)

### Community 3 - "Community 3"
Cohesion: 0.10
Nodes (28): CacheRow, _cosine(), _db_errors(), scope_hash(), SemanticCache, _vector(), Clock, test_eviction_keeps_at_most_500_rows_per_tenant() (+20 more)

### Community 4 - "Community 4"
Cohesion: 0.09
Nodes (20): build_parser(), _header(), main(), mem_peak_mib(), multipart(), run_ci(), run_ephemeral(), run_live() (+12 more)

### Community 5 - "Community 5"
Cohesion: 0.11
Nodes (27): do_request(), main(), make_questions(), clean(), curl(), drill_cold_start(), drill_daily_cap(), drill_db_down() (+19 more)

### Community 6 - "Community 6"
Cohesion: 0.10
Nodes (16): DocumentRecord, Embedder, PgStore, _vector(), main(), add(), dsn(), store() (+8 more)

### Community 7 - "Community 7"
Cohesion: 0.09
Nodes (15): _fmt(), main(), _value(), get(), main(), main(), mark(), main() (+7 more)

### Community 8 - "Community 8"
Cohesion: 0.10
Nodes (17): OnnxEmbedder, timer(), cosine(), main(), _metrics(), _validate(), model, FakeEmbedder (+9 more)

### Community 9 - "Community 9"
Cohesion: 0.06
Nodes (34): concurrency, cancel-in-progress, group, DOCMIND_DATABASE_URL, DOCMIND_DATABASE_URL_DIRECT, DOCMIND_LLM_API_KEY, SHA, jobs (+26 more)

### Community 10 - "Community 10"
Cohesion: 0.16
Nodes (26): build_prompt_v2(), sanitize_context(), answer_question(), chunk(), reset_counts(), SpyRetriever, test_a_url_that_is_in_the_context_is_kept(), test_canary_leak_blocks_the_answer() (+18 more)

### Community 11 - "Community 11"
Cohesion: 0.10
Nodes (13): JsonFormatter, resolve_request_id(), safe_exception_parts(), ListHandler, log_records(), make_client(), factory(), test_invalid_incoming_request_ids_are_replaced() (+5 more)

### Community 12 - "Community 12"
Cohesion: 0.13
Nodes (18): _aggregate(), classify(), DryRunLLM, main(), RecordingLLM, resolve(), run_case(), _settings_for() (+10 more)

### Community 13 - "Community 13"
Cohesion: 0.11
Nodes (24): dsn(), http_series(), sample(), scrape(), test_a_set_token_gates_the_endpoint_in_any_environment(), test_answered_query_moves_counters(), test_build_info_carries_the_commit(), test_cache_hit_miss_store_counters() (+16 more)

### Community 14 - "Community 14"
Cohesion: 0.12
Nodes (14): anonymous_principal(), AuthCache, InMemoryAuthStore, Clock, test_anonymous_without_a_header(), test_auth_cache_ttl_zero_always_looks_up(), __init__(), lookup() (+6 more)

### Community 15 - "Community 15"
Cohesion: 0.09
Nodes (12): ScriptedLLM, test_app_off_arm_uses_the_m3_prompt_and_logs_p7_v1(), test_app_on_arm_uses_prompt_v2(), BrokenRetriever, FalsyRetriever, test_a_falsy_retriever_is_still_used(), test_provider_failure_returns_503_without_leaking_details(), test_query_refuses_without_calling_the_llm_when_nothing_matches() (+4 more)

### Community 16 - "Community 16"
Cohesion: 0.12
Nodes (9): DocumentStore, LLMClient, LLMResult, Retriever, canary_leaked(), _remove_unknown_citations(), validate_output(), QueryResult (+1 more)

### Community 17 - "Community 17"
Cohesion: 0.15
Nodes (11): RetrievalError, error_responses(), http_exception_handler(), limit_exceeded_handler(), problem_response(), provider_error_handler(), retrieval_error_handler(), unhandled_exception_handler() (+3 more)

### Community 18 - "Community 18"
Cohesion: 0.16
Nodes (10): get_settings(), _cosine_rows(), _git_commit(), main(), _metadata(), main(), fetch(), main() (+2 more)

### Community 19 - "Community 19"
Cohesion: 0.08
Nodes (24): environment, image, ports, environment, image, ports, volumes, POSTGRES_DB (+16 more)

### Community 20 - "Community 20"
Cohesion: 0.16
Nodes (14): _open_pool(), load_dotenv(), load_local_env(), load_migrations(), main(), make_pool(), migrate(), migration_status() (+6 more)

### Community 21 - "Community 21"
Cohesion: 0.11
Nodes (23): answerBox, askButton, charCounter, checkHealth(), citationsBox, documentTitles, form, healthStatus (+15 more)

### Community 22 - "Community 22"
Cohesion: 0.14
Nodes (8): CappedLLM, client_ip(), DailyCap, LimitExceeded, test_capped_llm_increments_before_the_provider_call(), test_client_ip_ignores_spoofed_left_entries(), test_daily_cap_memory_rollover(), test_no_evidence_refusal_does_not_increment_the_cap()

### Community 23 - "Community 23"
Cohesion: 0.08
Nodes (23): build, depends_on, environment, image, ports, condition, environment, healthcheck (+15 more)

### Community 24 - "Community 24"
Cohesion: 0.08
Nodes (23): DOCMIND_DATABASE_URL, DOCMIND_DATABASE_URL_DIRECT, DOCMIND_LLM_API_KEY, jobs, seed, name, on, workflow_dispatch (+15 more)

### Community 25 - "Community 25"
Cohesion: 0.14
Nodes (14): create_app(), healthz(), metrics(), readyz(), metrics_access(), observe_cache(), observe_llm(), observe_query() (+6 more)

### Community 26 - "Community 26"
Cohesion: 0.16
Nodes (10): RetrievedChunk, demo_chunks(), FakeLLM, InMemoryRetriever, tokens(), CaseRetriever, test_fake_llm_cites_the_first_context_chunk(), test_retriever_filters_by_document_id() (+2 more)

### Community 27 - "Community 27"
Cohesion: 0.18
Nodes (11): get_principal(), Principal, _capped_llm(), delete_document(), _dependency_problem(), _emit_query_log(), list_documents(), query() (+3 more)

### Community 28 - "Community 28"
Cohesion: 0.19
Nodes (11): _luhn_ok(), redact(), _sub(), _sub_digits(), replace(), replace(), test_benign_numbers_have_at_most_two_false_positives(), test_counts_are_reported_per_kind() (+3 more)

### Community 29 - "Community 29"
Cohesion: 0.19
Nodes (9): QueryLogWriter, test_pg_query_log_purge_old(), test_pg_query_log_stores_redacted_text_and_no_keyed_rows(), Clock, test_query_log_failure_is_swallowed_and_leaks_no_text(), test_query_log_retention_with_a_fake_clock(), test_query_log_stores_redacted_text_only(), test_query_log_writes_anonymous_only() (+1 more)

### Community 30 - "Community 30"
Cohesion: 0.25
Nodes (10): _document_out(), _scope(), Citation, DocumentList, DocumentOut, HealthOut, QueryIn, QueryOut (+2 more)

### Community 31 - "Community 31"
Cohesion: 0.18
Nodes (13): _create_key(), generate_key(), hash_key(), _keyed_client(), test_admin_cli_prints_the_key_once_between_markers(), test_admin_cli_refuses_reserved_tenants(), test_create_app_wires_an_in_memory_auth_store(), test_full_key_never_appears_in_responses_or_logs() (+5 more)

### Community 32 - "Community 32"
Cohesion: 0.24
Nodes (12): parse_citations(), build_prompt(), chunk(), SpyRetriever, test_answer_question_passes_top_k_and_document_ids_to_the_retriever(), test_answer_question_refuses_without_calling_the_llm_when_nothing_is_retrieved(), test_answer_question_returns_citations_and_usage(), test_build_prompt_numbers_chunks_and_includes_the_question() (+4 more)

### Community 33 - "Community 33"
Cohesion: 0.21
Nodes (11): check_text(), main(), strip_ignored(), target_files(), test_deployed_needs_a_run_link(), test_forbidden_phrases_are_caught(), test_ignored_region_may_quote_forbidden_phrases(), test_plain_factual_text_is_clean() (+3 more)

### Community 34 - "Community 34"
Cohesion: 0.17
Nodes (7): Settings, test_defaults(), test_empty_git_sha_reads_as_no_commit(), test_environment_overrides(), test_secret_values_are_not_in_the_settings_string(), test_anonymous_rate_limit_headers(), test_refusal_does_not_consume_the_cap()

### Community 35 - "Community 35"
Cohesion: 0.26
Nodes (5): KeyRecord, PgAuthStore, _row_to_record(), test_pg_auth_store_create_lookup_revoke_and_touch(), test_pg_auth_store_never_stores_the_full_key()

### Community 36 - "Community 36"
Cohesion: 0.14
Nodes (5): QuotaExceeded, InMemoryDocumentStore, test_cache_disabled_reports_bypass(), test_cache_hit_keeps_the_original_citations(), test_cache_hit_does_not_consume_the_cap()

### Community 37 - "Community 37"
Cohesion: 0.19
Nodes (9): HashingEmbedder, test_anonymous_upload_is_403(), test_cache_hit_gets_a_new_request_id(), test_refusals_are_not_stored_by_the_api(), test_hashing_embedder_handles_empty_text(), test_hashing_embedder_is_deterministic_and_semantic(), test_hashing_embedder_returns_empty_matrix_for_no_texts(), test_hashing_embedder_shape_and_unit_norm() (+1 more)

### Community 38 - "Community 38"
Cohesion: 0.22
Nodes (5): SlidingWindowLimiter, Clock, test_eviction_bound_keeps_the_newest_keys(), test_keys_are_independent(), test_window_math_and_retry_after()

### Community 39 - "Community 39"
Cohesion: 0.14
Nodes (13): count, generated_at, model_cutoff, documented_knowledge_cutoff, note, recorded_at, source, papers (+5 more)

### Community 40 - "Community 40"
Cohesion: 0.15
Nodes (3): test_healthz_empty_git_sha_is_null(), client(), test_document_routes_without_a_store_are_problem_json()

### Community 41 - "Community 41"
Cohesion: 0.32
Nodes (10): keyed_app(), ScopedRetriever, test_cache_is_isolated_between_tenants(), test_document_quota_returns_403_quota_exceeded(), test_page_quota_returns_403_quota_exceeded(), test_rate_limit_headers_and_429_for_a_key(), test_tenant_isolation_matrix(), test_the_same_file_uploaded_by_two_tenants_gets_two_documents() (+2 more)

### Community 42 - "Community 42"
Cohesion: 0.23
Nodes (6): observe_request(), route_template(), configure_logging(), _record_factory(), RedactExceptionFilter, request_context_middleware()

### Community 43 - "Community 43"
Cohesion: 0.18
Nodes (10): concurrency, cancel-in-progress, group, env, PYTHON_VERSION, name, on, pull_request (+2 more)

### Community 44 - "Community 44"
Cohesion: 0.35
Nodes (11): steps, steps, steps, steps, steps, continue-on-error, if, name (+3 more)

### Community 45 - "Community 45"
Cohesion: 0.18
Nodes (11): with, cache, cache-dependency-path, fetch-depth, key, name, password, path (+3 more)

### Community 46 - "Community 46"
Cohesion: 0.36
Nodes (4): _keywords(), _run_retrieval_tree(), test_imports_top_k_from_settings(), test_no_numeric_literal_for_shipped_parameter()

### Community 47 - "Community 47"
Cohesion: 0.20
Nodes (9): dependency-name, interval, updates, directory, ignore, open-pull-requests-limit, package-ecosystem, schedule (+1 more)

### Community 48 - "Community 48"
Cohesion: 0.33
Nodes (4): generate_block(), load(), main(), test_readme_gate_table_is_in_sync()

### Community 49 - "Community 49"
Cohesion: 0.25
Nodes (7): environment, image, ports, POSTGRES_DB, POSTGRES_HOST_AUTH_METHOD, services, db

### Community 50 - "Community 50"
Cohesion: 0.25
Nodes (7): apiVersion, datasources, access, isDefault, name, type, url

### Community 51 - "Community 51"
Cohesion: 0.25
Nodes (8): needs, runs-on, jobs, image, lint, unit, runs-on, runs-on

### Community 52 - "Community 52"
Cohesion: 0.25
Nodes (8): release, permissions, contents, packages, if, needs, permissions, runs-on

### Community 53 - "Community 53"
Cohesion: 0.29
Nodes (6): global, scrape_interval, scrape_configs, job_name, static_configs, targets

### Community 54 - "Community 54"
Cohesion: 0.48
Nodes (5): _list_keys(), main(), _purge(), _revoke(), _show_log()

### Community 55 - "Community 55"
Cohesion: 0.52
Nodes (5): _demo_rows(), ingest_demo(), main(), _paper_rows(), _top1()

### Community 56 - "Community 56"
Cohesion: 0.29
Nodes (7): DOCMIND_TEST_DATABASE_URL, retrieval-eval, pull-requests, env, permissions, runs-on, services

### Community 57 - "Community 57"
Cohesion: 0.29
Nodes (7): POSTGRES_DB, POSTGRES_PASSWORD, env, image, options, ports, postgres

### Community 58 - "Community 58"
Cohesion: 0.40
Nodes (5): GITLEAKS_SHA256, GITLEAKS_VERSION, security, env, runs-on

### Community 60 - "Community 60"
Cohesion: 0.50
Nodes (3): test_query_vector_is_computed_once_per_request(), embed_query(), __init__()

### Community 62 - "Community 62"
Cohesion: 0.67
Nodes (3): DOCMIND_MODEL_CACHE_DIR, GH_TOKEN, env

## Knowledge Gaps
- **7 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Settings` connect `Community 34` to `Community 0`, `Community 1`, `Community 3`, `Community 4`, `Community 6`, `Community 8`, `Community 10`, `Community 11`, `Community 12`, `Community 13`, `Community 14`, `Community 15`, `Community 18`, `Community 20`, `Community 25`, `Community 30`, `Community 31`, `Community 36`, `Community 37`, `Community 40`, `Community 41`, `Community 55`?**
  _High betweenness centrality (0.053) - this node is a cross-community bridge._
- **Are the 6 inferred relationships involving `Settings` (e.g. with `HostedLLM` and `create_app()`) actually correct?**
  _`Settings` has 6 INFERRED edges - model-reasoned connections that need verification._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.07534246575342465 - nodes in this community are weakly interconnected._
- **Why does `create_app()` connect `Community 25` to `Community 0`, `Community 3`, `Community 4`, `Community 6`, `Community 8`, `Community 11`, `Community 12`, `Community 14`, `Community 16`, `Community 17`, `Community 18`, `Community 20`, `Community 22`, `Community 26`, `Community 29`, `Community 30`, `Community 31`, `Community 34`, `Community 35`, `Community 38`, `Community 40`, `Community 42`?**
  _High betweenness centrality (0.029) - this node is a cross-community bridge._
- **Are the 14 inferred relationships involving `create_app()` (e.g. with `Settings` and `LLMClient`) actually correct?**
  _`create_app()` has 14 INFERRED edges - model-reasoned connections that need verification._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.06086956521739131 - nodes in this community are weakly interconnected._
- **Why does `OnnxEmbedder` connect `Community 8` to `Community 6`, `Community 7`, `Community 18`, `Community 20`, `Community 55`, `Community 25`, `Community 30`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._