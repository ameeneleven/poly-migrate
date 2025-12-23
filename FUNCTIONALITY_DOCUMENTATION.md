**Part 2: Functionality Documentation**

**2.1 User Flows**

- **User login**:
  - Trigger: Login form POST to `/users/login/` (template: `users/templates/users/login.html`).
  - Data sent: `email`, `password` (POST).
  - Processing:
    1. Django routing -> `users` login view (Django auth views or custom login view).
    2. `users.backends.EmailBackend.authenticate()` is used (see [users/backends.py](Polygon-migration-assignment/PolygonMigration/users/backends.py#L1-L20)).
    3. Backend looks up `User` by `email` (custom user model `AUTH_USER_MODEL = 'users.User'` in settings).
    4. `check_password()` validates credentials and `user_can_authenticate()` is checked.
    5. On success, Django session is created; on failure, login error shown.
  - External APIs: None.
  - DB/storage ops: Query `users_user` table for email; update last-login/session in Django session store.
  - User sees: Redirect to protected area or login error message.

- **Fetch problem from Polygon**:
  - Trigger: Enter Polygon ID in the problem migration UI and click "Fetch" (POST to `problems.index` view).
  - Data sent: `problem_id` (POST). Optional flags not required for fetch.
  - Processing:
    1. `problems.views.index` receives POST and instantiates `PolygonAPI()` ([problems/views.py](Polygon-migration-assignment/PolygonMigration/problems/views.py#L140-L150)).
    2. Calls `PolygonAPI.get_problem_info(problem_id)` which uses `_make_request('problem.info', {problemId})` ([problems/polygon_api.py](Polygon-migration-assignment/PolygonMigration/problems/polygon_api.py#L80-L100)).
    3. Calls `PolygonAPI.download_and_extract_package(problem_id)` to get `problem.html` (downloads `problem.package`, extracts ZIP, reads `problem.html`).
    4. `parse_problem_html()` (in `problems/views.py`) parses HTML to extract title, legend, input/output formats, and notes.
    5. Calls `get_test_cases` / `get_all_test_cases` to fetch tests (may store/retrieve from Redis cache).
  - External APIs: Polygon endpoints: `problem.info`, `problem.packages`, `problem.package`, `problem.tests`, `problem.testInput`, `problem.testAnswer`, `problem.statements`, `problem.viewFile`, `problem.solutions`, `problem.viewSolution` (see [polygon_api.py](Polygon-migration-assignment/PolygonMigration/problems/polygon_api.py#L1-L40)).
  - DB/storage ops: Read only (checks for existing `Problem` by `polygon_id`). Uses Redis cache via `api.store_test_cases_in_redis` / `get_test_cases_from_redis`.
  - User sees: Parsed problem preview, list of test-case previews, checker info, and UI controls to migrate.

- **Migrate problem to database**:
  - Trigger: On the migration UI select "Migrate to DB" and submit (POST with `migrate_to_db`).
  - Data sent: `problem_id`, `difficulty`, `tags` (selected), `new_tag` (optional), and `migrate_to_db` flag.
  - Processing:
    1. `problems.views.index` validates `difficulty` and calls `PolygonAPI.get_problem_info` and `download_and_extract_package` to ensure data.
    2. Builds canonical fields: `title`, `slug`, `problem_statement`, `input_format`, `output_format`, `time_limit`, `memory_limit`, `checker_type`, `notes`.
    3. Checks for existing `Problem.objects.filter(polygon_id=polygon_id).first()`.
       - If exists, updates fields and `save()`.
       - If not, creates `Problem.objects.create(...)`.
    4. Processes tags: uses `ProblemTag.objects.get_or_create(tag_name=...)` and `problem.extra_tags.add(tag)`.
    5. Fetches sample cases and creates/updates `SampleTestCase` records.
    6. Transactional: the whole migration is wrapped in `transaction.atomic()` to ensure rollback on error.
  - External APIs: Polygon calls to refresh data and checker info; Redis used for test case retrieval.
  - DB/storage ops:
    - `problems_problem` (model `Problem`) insert/update.
    - `problems_sampletestcase` entries updated/created.
    - `problems_problemtag` may be created.
  - User sees: Success message or error; the UI shows DB problem details after migration.

- **Migrate test cases to database**:
  - Trigger: Select "Migrate Test Cases to DB" and submit (POST with `migrate_test_cases_to_db`).
  - Data sent: `problem_id`, `migrate_test_cases_to_db` flag.
  - Processing:
    1. Verify `Problem` exists in DB; if not, error returned.
    2. Retrieve test cases from Redis or via `PolygonAPI.get_all_test_cases`.
    3. Truncate inputs/outputs to 260 bytes when storing to DB (see views where `truncated_input = input_data[:260]`).
    4. Update existing `ProblemTestCase` rows or create new ones via `ProblemTestCase.objects.create(...)`.
    5. Operations performed within `transaction.atomic()` to allow rollback.
  - External APIs: Polygon API for test content if not cached.
  - DB/storage ops: `problems_problemtestcase` updated/created; Redis cache cleared/updated as necessary.
  - User sees: Success message, and the UI lists test case previews.

- **Migrate test cases to cloud storage (Azure or S3)**:
  - Trigger: UI checkboxes and submit with `migrate_to_azure` or `migrate_to_s3` flags.
  - Data sent: `problem_id`, migration flag, plus (in settings) storage credentials are preconfigured.
  - Processing:
    1. Ensure `Problem` exists in DB; otherwise return error prompting DB migration first.
    2. Clear Redis cache `api.delete_problem_test_case_cache(problem_id)`.
    3. Check for custom checker via `api.get_custom_checker_info(polygon_id)` and compile/upload if present.
    4. Call `api.migrate_to_azure_blob(...)` or `api.migrate_to_s3_bucket(...)` which:
       - Download test cases and files from Polygon (possibly via `download_and_extract_package` or direct file APIs).
       - Prepare a ZIP or blob layout keyed by `problem_id` (DB primary key) or `polygon_id`.
       - Upload files to Azure Blob Storage container named `AZURE_CONTAINER_NAME` or to AWS S3 bucket `AWS_S3_BUCKET_NAME`.
    5. On failure, views attempt compensating actions such as `api.delete_azure_blob(problem_id)` (pseudo-code comment) and clear Redis cache.
  - External APIs: Polygon (for tests/files), Azure Blob Storage SDK or `requests` usage via helper methods, or AWS S3 via `boto3` (if `STORAGE_PROVIDER=aws`).
  - DB/storage ops: No new DB rows required; binary test artifacts uploaded to cloud storage; Redis cache cleared.
  - User sees: Success/failure message in UI and info about uploaded checker if applicable.


**2.3 Data Models**

- **ProblemTag** (`problems_problemtag`):
  - `id` (Auto PK)
  - `tag_name` CharField(max_length=100), unique
  - Constraints: `tag_name` unique
  - Relations: Many-to-many with `Problem` via `Problem.extra_tags` (Django M2M table)
  - File: [problems/models.py](Polygon-migration-assignment/PolygonMigration/problems/models.py#L1-L10)

- **Problem** (`problems_problem`):
  - `id` (Auto PK)
  - `polygon_id` CharField(max_length=100), unique, blank=True
  - `title` CharField(max_length=255)
  - `slug` SlugField(unique=True, max_length=255)
  - `difficulty` CharField(max_length=10) (choices: easy/medium/hard)
  - `avg_time_taken` FloatField(default=30.0)
  - `total_submissions` IntegerField(default=0)
  - `problem_statement` TextField(null=True, blank=True)
  - `input_format` TextField(null=True, blank=True)
  - `output_format` TextField(null=True, blank=True)
  - `constraints` TextField(null=True, blank=True)
  - `editorial` TextField(null=True, blank=True)
  - `time_limit` FloatField(default=1000) -- milliseconds
  - `memory_limit` IntegerField(default=256) -- MB
  - `checker_type` CharField(max_length=10) choices (ncmp, fcmp, ..., custom)
  - `test_case_count` IntegerField(default=0)
  - `is_locked` BooleanField(default=False)
  - `genie_assist`, `genie_plus`, `genie_chat` Booleans
  - `content_video_url` URLField(null=True, blank=True)
  - `voice_assistant` CharField(max_length=128, null=True, blank=True)
  - `notes` TextField(null=True, blank=True)
  - Relations: `extra_tags` ManyToMany to `ProblemTag` (related_name='problems')
  - File: [problems/models.py](Polygon-migration-assignment/PolygonMigration/problems/models.py#L10-L80)

- **SampleTestCase** (`problems_sampletestcase`):
  - `id` (Auto PK)
  - `problem` ForeignKey -> `Problem` (on_delete=CASCADE, related_name='sample_test_cases')
  - `input` TextField
  - `output` TextField
  - `order` IntegerField (display ordering)
  - Ordering: `['problem', 'order']`
  - File: [problems/models.py](Polygon-migration-assignment/PolygonMigration/problems/models.py#L80-L120)

- **ProblemTestCase** (`problems_problemtestcase`):
  - `id` (Auto PK)
  - `problem` ForeignKey -> `Problem` (on_delete=CASCADE, related_name='problem_test_cases')
  - `is_sample` BooleanField(default=False)
  - `input` TextField (stored truncated to 260 bytes when migrated)
  - `output` TextField (stored truncated to 260 bytes when migrated)
  - `description` TextField(null=True, blank=True)
  - `order` IntegerField (order)
  - `created_at` DateTimeField(auto_now_add=True)
  - `updated_at` DateTimeField(auto_now=True)
  - Ordering: `['problem', 'order']`
  - File: [problems/models.py](Polygon-migration-assignment/PolygonMigration/problems/models.py#L120-L200)

- **User** (`users_user`): custom user model:
  - `id` (Auto PK)
  - `username` CharField(max_length=150, unique=True)
  - `first_name`, `last_name` CharFields
  - `email` EmailField(unique=True)
  - `gender` CharField(choices)
  - `contact_number` CharField
  - `college` CharField
  - `graduation_year` IntegerField
  - `company`, `profile_picture` URL/CharFields
  - `primary_coding_language`, social links, `on_going_topic` FK to `contents.Topic` (nullable)
  - `is_premium`, `is_active`, `is_staff`, `discord_id` unique
  - Auth: `AUTH_USER_MODEL = 'users.User'`; authentication via `users.backends.EmailBackend`
  - File: [users/models.py](Polygon-migration-assignment/PolygonMigration/users/models.py#L1-L40)

Notes on keys & constraints:
- `Problem.polygon_id` is unique when present (helps dedupe by Polygon ID).
- `Problem.slug` is unique (used in URLs).
- `ProblemTag.tag_name` is unique.
- ForeignKeys use `on_delete=models.CASCADE` meaning related test cases are removed when a Problem is deleted.


**2.4 External Integrations**

- **Polygon API**:
  - Base URL: `https://polygon.codeforces.com/api/`.
  - Auth method: `apiKey`, `apiSig`, and `time` parameters.
    - `PolygonAPI._generate_api_sig` constructs a random 6-char prefix plus SHA-512 hash of a string containing the prefix, method path, sorted params string, and `api_secret`. The final `apiSig` = `<rand_prefix><sha512>` (see [polyon_api.py](Polygon-migration-assignment/PolygonMigration/problems/polygon_api.py#L20-L60)).
  - Endpoints used (examples from code):
    - `problem.info` — fetch metadata
    - `problem.packages` / `problem.package` — download ZIP package (to extract `problem.html`)
    - `problem.tests` — list tests
    - `problem.testInput` / `problem.testAnswer` — raw input/output for individual test indexes
    - `problem.script` — test script
    - `problem.solutions` / `problem.viewSolution` — solutions
    - `problem.viewFile` — view particular files
    - `problem.updateWorkingCopy` — update working copy before solutions fetch
  - Implementation notes: requests are POSTed with `apiKey`, `apiSig`, `time` and any method-specific params. Responses are JSON (status/result) or binary for package downloads.

- **Cloud Storage**:
  - Azure Blob Storage:
    - Settings: `AZURE_STORAGE_ACCOUNT_URL`, `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, `AZURE_USERNAME`, `AZURE_PASSWORD`, `AZURE_CONTAINER_NAME` in settings ([settings.py](Polygon-migration-assignment/PolygonMigration/PolygonMigration/settings.py#L1-L200)).
    - `PolygonAPI.migrate_to_azure_blob(...)` handles packaging and uploading test-case artifacts and custom checkers. Files are named using the DB `problem_id` for deterministic storage and retrieval.
    - Container structure: recommended layout — `/problems/{problem_id}/tests/...` and `/problems/{problem_id}/checkers/...` (implementation in `polygon_api.py` handles naming).
  - AWS S3 (optional):
    - Settings: `STORAGE_PROVIDER=aws`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_BUCKET_NAME`, `AWS_REGION` enable S3 uploads in code paths like `api.migrate_to_s3_bucket(...)`.
    - When enabled, `DEFAULT_FILE_STORAGE` and `STATICFILES_STORAGE` are set to S3 backends.
    - Bucket layout: recommended `/problems/{problem_id}/...` similar to Azure.

- **Redis**:
  - Used as a cache for test cases to avoid repeated Polygon API calls.
  - Configured via `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `REDIS_SSL` in settings.
  - Methods in `PolygonAPI` reference `store_test_cases_in_redis`, `get_test_cases_from_redis`, `delete_problem_test_case_cache`.


**References & Source Files**

- Core Polygon client: [problems/polygon_api.py](Polygon-migration-assignment/PolygonMigration/problems/polygon_api.py#L1-L120)
- Migration UI and orchestration: [problems/views.py](Polygon-migration-assignment/PolygonMigration/problems/views.py#L1-L120)
- Problem models: [problems/models.py](Polygon-migration-assignment/PolygonMigration/problems/models.py#L1-L200)
- User model & auth backend: [users/models.py](Polygon-migration-assignment/PolygonMigration/users/models.py#L1-L40), [users/backends.py](Polygon-migration-assignment/PolygonMigration/users/backends.py#L1-L20)
- Settings (Polygon keys, Azure, Redis, AWS flags): [PolygonMigration/settings.py](Polygon-migration-assignment/PolygonMigration/PolygonMigration/settings.py#L1-L200)


**Assumptions & Notes**
- The docs above reflect code paths present in `problems/views.py` and `problems/polygon_api.py`. Some helper methods (e.g., `migrate_to_azure_blob`, `migrate_to_s3_bucket`, Redis helper names) are referenced in those files; ensure `polygon_api.py` implements them (they are called in views and must exist in `PolygonAPI`).
- Storage naming conventions (exact folder layout) are inferred from `problem_id` usage in views; inspect `PolygonAPI` implementations of migration helpers to confirm exact keys.
- If you want, I can run a quick code scan to list every `PolygonAPI` helper method and the exact storage key patterns, then update this document.

