# MageSuite_Importer

## Overview

- Module: `MageSuite_Importer`
- Namespace: `MageSuite\Importer`
- Package: `creativestyle/magesuite-importer`
- GitLab repo: `magesuite/importer`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_ImportExport`, `Magento_CatalogImportExport`: product import is built on the core import entities, several of them replaced by preference
  - `FireGento_FastSimpleImport` (`firegento/fastsimpleimport` 1.3.1): `Model/Importer.php` and `Model/FileImporter.php` extend its importer
  - `MageSuite_ServerStatusLogger`: server status snapshot per step attempt, admin log rendering, mview status plugin
  - `MageSuite_ErpConnectorSubmenu`: parent of the second "Import Log" admin menu entry (not in `module.xml` sequence)
  - libraries `creativestyle/lftp` (FTP/SFTP download steps) and `creativestyle/csv` (generic CSV parser); both are also registered as Magento libraries in `registration.php` with a hardcoded `../../creativestyle/...` path
- Admin config: tab MageSuite, section `importer` (groups `configuration`, `logs`); group `trans_email/importer_email` added to the core Store Email Addresses section
- ACL: menu uses `Magento_ImportExport::import_log` (declared here under `MageSuite_ErpConnector::general`); config section uses `Magento_ImportExport::import`; controllers declare no `ADMIN_RESOURCE`
- Config reader: `Helper/Config.php`

## Summary

Step-based import framework for ERP and feed integrations: an import is a list of steps defined in JSON (download via FTP/SFTP/URL, parse to JSON lines, map images by SKU, import into Magento, copy/move/delete files, disable/enable indexers, reindex, clean cache) that is scheduled into `import_log`/`import_log_step`, run step by step with dependencies, retries, locks and failure detection, and shown in the admin Import Log grid. It replaces the core catalog product import entity with a memory-optimised variant that supports JSON-lines source files, per-bunch DB transactions with rollback, custom bunch grouping, skipping re-upload of unchanged images, removal of replaced images and configurable variations, and a `sync` behaviour that deletes products missing from the feed. It also pauses Magento indexers during imports (killing running indexer processes) and sends error e-mails to configured addresses.

## Features

### 1. Import definition and scheduling

- Why: projects describe their imports as data instead of code; each run is persisted for monitoring
- Entry: `Services/Import/Scheduler.php`; CLI `importer:import:schedule <import_identifier>`; `Cron/Scheduler.php` (magic `__call`: `scheduleFooBar` → identifier `foo_bar`), meant to be registered in a project `crontab.xml` with `method="scheduleXxx"`
- Config source: `Repository/ImportConfiguration` interface, preference `Repository/GenericImportConfiguration.php` reads `<BP>/import.json` and ignores the identifier; projects with several imports must provide their own preference
- DB: `import_log` (one row per run, `hash` = `uniqid()`, `status`), `import_log_step` (one row per step, `status`, `output`, `error`, `retries_count`, `server_status_log`, FK cascade on `import_id`)
- Logic:
  - config shape: `{"steps": {"<id>": {"type": "<step type>", "depends": "a,b", "configuration": {...}}}, "disable_indexers_when_scheduled": true}`
  - scheduling creates the import row and one pending step per `steps` key; runs `DisableIndexers` if `disable_indexers_when_scheduled`
  - step types map to classes in `etc/di.xml` (`CommandFactory` `stepTypeMap`): `download`, `download_newest`, `download_from_url`, `sync`, `parse`, `map_images`, `import`, `create_directories`, `disable_indexers`, `enable_indexers`, `copy`, `move`, `delete`, `clean_cache`, `reindex`; projects add types through the same argument
- Gotchas:
  - statuses (`Model/ImportStep.php`): 1 pending, 2 in progress, 3 done, 4 error, 5 warning; import status is recomputed from its steps on every step event with priority error > in progress > pending > warning > done (`Model/ImportStatus.php`)
  - the "active import" is the oldest import in status pending or in progress; one stuck import blocks every later one
  - all file paths in step configuration are relative to the Magento root (`BP`)

### 2. Step execution (dispatcher, runner, retries, locks)

- Why: run long steps in separate processes, respect dependencies, survive transient failures
- Entry: `Services/Command/Dispatcher.php` started by CLI `importer:import:dispatcher` (endless loop, every 5 s) or cron `dispatch_steps` (every minute, group `import`, only when `importer/configuration/use_cron_to_run_steps` = 1); `Services/Command/Runner.php` via CLI `importer:import:run_step <import_id> <step_identifier>`; `Services/Import/StepRunner.php` via CLI `importer:import:run_all_steps [import_id]`
- Config: `importer/configuration/use_cron_to_run_steps`, default `0`; step configuration `amount_of_retries`, default 5
- Logic:
  - dispatcher starts `bin/magento importer:import:run_step` in the background (`&`) for every pending step whose `depends` steps are done or warning
  - runner takes a lock `import_step_<step id>` (`\Magento\Framework\Lock\LockManagerInterface`), dispatches `import_command_executes`, then `import_command_done` / `import_command_warning` (on `NotFoundException`) / `import_command_error` (any other exception)
  - observers in `Observer/Command/` write status, timestamps, output and appended error text; a failed non-final attempt goes back to pending with `retries_count + 1`, the final attempt sets error; a `Output` with status warning ends as warning
  - `LogServerStatusBeforeCommandExecution` stores a server status snapshot per attempt in `server_status_log` (JSON)
- Gotchas:
  - `use_cron_to_run_steps` is meant for multi-node setups; otherwise the `importer:import:dispatcher` process must be kept running outside Magento
  - `run_all_steps` runs pending steps sequentially in collection order, ignores `depends`, does not retry, and continues after a step that threw (the runner returns `null`); it only stops on an `Output` with status error
  - `run_all_steps` without an argument and with no active import fails with "Import was already started" instead of "Nothing to import" (no early return)
  - `Command/File/DownloadFromUrl.php` overrides the constructor without calling the parent, so `outputFactory` is never set and the step fails at the end
  - `Command/Import/Parse.php` instantiates `configuration.class` through the ObjectManager; it must implement `Command/Parser`; `Parser/Generic.php` converts CSV (`delimiter`) to JSON lines

### 3. Failure detection and notifications

- Why: imports killed by OOM or hanging must not stay "in progress" silently
- Entry: cron `detect_failed_imports` (`*/10`), CLI `importer:import:detect_failed_imports` → `Services/Import/FailedImportDetector.php`; cron `monitor_import_oom_errors` (`*/10`) → `Services/Notification/ImportWatcher.php`; observers `CommandErrorMailObserver` (`import_command_error`), `SendNotificationAboutSilentErrors` (`catalog_product_import_finish_before`)
- Config: `importer/configuration/failed_import_threshold` (hours), default `4`; `trans_email/importer_email/name`, `trans_email/importer_email/email` (newline-separated, validated by `Config/Backend/Validation/EmailAddresses.php`), no default
- Logic:
  - steps in progress longer than the threshold get a final `import_command_error`
  - a step in progress whose lock is free is reported as "killed by early OOM" by e-mail on every cron run until it is marked failed
  - e-mail template `import_error_notification` (adminhtml); first address is To and sender address, the rest BCC; no addresses = no mail
- Gotchas:
  - `SendNotificationAboutSilentErrors` fires on every catalog product import, including the admin System > Import
  - `CommandErrorIndexerObserver` re-enables indexers after the final failed attempt of any step

### 4. Indexer pausing

- Why: indexer crons running in parallel with an import cause deadlocks and slow imports
- Entry: step types `disable_indexers` / `enable_indexers` (`Command/Magento/`); plugin `Plugin/Indexer/Model/Processor/DisableIndexer.php` (around `updateMview`, `reindexAllInvalid`, global, sortOrder 1); plugin `Plugin/ServerStatusLogger/Model/StatusResolver/DisableMviewState.php` (around `getCurrentStatus`, global)
- Config: `indexer/indexing/enabled`, default `1` in `config.xml`
- Logic:
  - disable writes `0` to the config, sets all `mview_state` rows to idle, marks running `indexer_update_all_views` / `indexer_reindex_all_invalid` cron jobs as error, then `kill -9`s processes matching `group=index` 10 times with 5 s pauses (`Model/Command/KillIndexers.php`)
  - the indexer plugin throws "Indexers are disabled" so the cron jobs fail while the flag is off
- Gotchas:
  - `Helper/Config::isIndexerEnabled()` reads `core_config_data` directly (not the config cache) and returns false when the row does not exist, so the `config.xml` default does not count: without a saved row the indexer crons always throw
  - process killing only works on the host the step runs on

### 5. Product import entity

- Why: memory and speed for large feeds, JSON-lines input, safer partial failures
- Entry: `etc/import.xml` replaces the `catalog_product` entity model with `Model/Import/Magento/Product.php` (affects every product import, also the admin one); step type `import` → `Command/Import/Import.php` → `Model/Import/Product.php` → `Model/FileImporter.php`
- Config: step configuration `source_path`, `behavior` (default `add_update`; also `replace`, `delete`, `append`, custom `sync`, `update`), `validation_strategy` (`skip` or stop on error), `allowed_errors_count` (default 10), `entity_code` (default `catalog_product`), `images_directory_path`, `bunch_grouping_field`; `general/file/bunch_size` default `100`
- DB: `importexport_importdata.updated_at` (added column)
- Logic:
  - source is a JSON-lines file (`Model/Import/Adapter/FileAdapter.php`); nested arrays become `k=v,k=v|k=v,...` (used for `configurable_variations`); trailing empty lines are ignored
  - preference for `\Magento\ImportExport\Model\ResourceModel\Import\Data` (`Model/ResourceModel/Import/Data.php`) uses `Model/Import/Data/Iterator.php`, which loads one bunch per query; `cleanProcessedBunches()` also deletes bunches older than 1 day (TOYS-1609)
  - `bunch_grouping_field`: rows sharing the field value are saved in one bunch (e.g. a configurable and its simples), so a rollback covers the whole group (MGS-5228)
  - `sync` behaviour: after the import, every product whose SKU was not in the feed is deleted (SKUs collected in static `Model/ImportedProductsAggregator.php` by `AfterProductsBunchSaveObserver`)
  - other overrides: multiselect values default to the `|` separator (RK-1714); `_saveProductAttributes` resolves the link field by SKU (cast to string, RK-2338); validation results are memoised per row
- Gotchas:
  - `_saveValidatedBunches()` and `Model/Import/Product::processImport()` call `cleanBunches()`, which empties the whole `importexport_importdata` table; two imports must not run at the same time
  - `getIteratorForCustomQuery($ids)` ignores `$ids` and returns the full iterator
  - on exception the wrapper rolls back every open transaction and rethrows with all exception properties flattened into the message
  - the event `catalog_product_import_bunch_processing_before` is dispatched by this module (from `getExistingImages()`), not by Magento

### 6. Per-bunch transactions (KRG-2226, KRG-2878)

- Why: a bunch with errors must not leave half-saved products
- Entry: `Observer/BeginTransactionForProductBunch.php` (`catalog_product_import_bunch_processing_before`), `Observer/EndTransactionForProductBunch.php` (`catalog_product_import_bunch_save_after`)
- Config: `importer/configuration/use_transactions`, default `1`
- Logic:
  - commit if no row of the bunch is invalid or has an error, otherwise rollback, reinitialise the category processor cache and delete the last bunch from `importexport_importdata`
- Gotchas:
  - the current bunch is passed between the two observers through a static property
  - observer order in `events.xml` for `catalog_product_import_bunch_save_after` puts the transaction end last; keep it last

### 7. Images

- Why: avoid re-uploading unchanged images on every import; remove images replaced in the feed
- Entry: `Model/Import/Magento/Product::uploadMediaFiles()`; preference `Model/Import/Magento/Uploader.php`; observer `UpdateImageFileSizes` (`catalog_product_import_bunch_save_after`); observer `ImportProductsBunchObserver` → `Services/Import/ProductRelationsManager.php` → `Services/Import/MediaGalleryImagesManager.php`; step type `map_images` → `Services/Import/ImageMapper.php`
- DB: `images_metadata` (`path` unique, `size`), `catalog_product_entity_media_gallery.file_size` (added column)
- Logic:
  - local file names are lower-cased and placed in the dispersion path; if `images_metadata` has the same path with the same file size, upload is skipped
  - when a row contains `base_image`, `small_image`, `thumbnail_image`, `thumbnail` or `additional_images` (di.xml arguments), the previous special-image values and no-longer-used gallery entries are deleted before save; `additional_images` present = all old additional images removed
  - `map_images` adds images found as `<sku>.*`, `<sku>_small.*`, `<sku>_thumbnail.*`, `<sku>_additional_*.*`; base image is the default for small and thumbnail
  - the uploader downloads `http(s)://` images and validates only the extension
- Gotchas:
  - "unchanged" means same path and same byte size, not same content
  - `MediaGalleryImagesManager` uses the link field (`row_id` on Adobe Commerce) but hardcodes `catalog_product_entity_varchar`

### 8. Configurable variations cleanup

- Why: with `add_update`, Magento only adds children; children removed from `configurable_variations` stayed linked
- Entry: `Plugin/ConfigurableImportExport/Model/Import/Product/Type/Configurable/DeleteVariationsThatShouldNoLongerExist.php`, before/after `saveData`, global, no sortOrder; `Model/ResourceModel/CatalogProductRelation.php`
- Logic:
  - only for behaviour `add_update`: deletes `catalog_product_relation` and `catalog_product_super_link` rows for children not in the new variations
  - temporarily switches the entity behaviour to `append` during `saveData` (core does not load existing super attributes for `add_update`) and restores it after
- Gotchas:
  - `CatalogProductRelation` joins the child by `entity_id` and the parent by the link field

### 9. Other import adjustments

- Entry (all global, `etc/di.xml`):
  - preference `Model/Import/Product/Validator.php`: error messages include the SKU; attributes whose `apply_to` excludes the row's `product_type` are skipped; the empty-value constant is accepted for non-required attributes (FZ-550)
  - preference `Model/Import/Magento/Product/CategoryProcessor.php`: a numeric category value is treated as a category ID
  - preference `Model/Import/Magento/Product/SkuProcessor.php`: caches old SKUs once
  - preference `Model/Import/Magento/AdvancedPricing.php`: own `saveAndReplaceAdvancedPrices()` for tier prices
  - plugins `IgnoreDefaultValueForBestsellerAttributes` (after `prepareAttributesWithDefaultValueForSave`) and `SetRunningImportFlag` (before/after `AbstractEntity::importData`): during an import, `bestseller_score_by_amount`, `bestseller_score_by_turnover`, `bestseller_score_by_sale` are not reset to defaults
- Gotchas:
  - both bestseller plugins are registered under the same name `ignore_default_values_for_bestseller_attributes` (on different types)

### 10. Admin Import Log and log retention

- Entry: route `importer` (adminhtml); `Controller/Adminhtml/Import/Index.php` (grid, layout `importer_import_index`), `Show.php` (steps of one import, `view/adminhtml/templates/steps.phtml`), `ShowServerStatusLog.php`; menu under System > Data Transfer (replaces core Import History) and under ERP Tools; cron `remove_old_import_logs` → `Model/Command/CleanLogs.php`
- Config: `importer/logs/cron_schedule`, default `0 23 1 * *`; `importer/logs/delete_older_than` (days), default `90`; `importer/logs/enable_clearing`, default `1`
- Logic:
  - cleanup deletes every `import_log` row with an ID lower than the newest import having a step started before the cut-off (steps cascade)
- Gotchas:
  - `enable_clearing` is not checked anywhere (`Helper/Config::shouldLogsBeCleared()` has no caller); logs are always cleaned
  - `steps.phtml` prints step output and errors with `@noEscape`

### 11. REST: runner state

- Entry: `etc/webapi.xml` `GET /V1/importer/is_runner_needed` → `Services/Import/RunnerState.php`, resource `anonymous`
- Logic: returns true when an active import exists; intended for an external process that starts the step runner on demand

## Dead code

No caller found in `vendor/creativestyle` or `app/code` (checked PHP, XML, PHTML, JS):

- `Helper/Url.php` (slug helper)
- `Model/Import/Category.php` (empty class)
- `Services/Validator/CsvValidator.php`, `Services/Validator/DataValidator.php` (namespace `MageSuite\Importer\Services` does not match the path, so not autoloadable)
- `Model/Import/Magento/Product::getThumbnailRemover()` (references `\MageSuite\ThumbnailRemove\Service\ThumbnailRemover`, not a dependency)
- `etc/di.xml` virtual types `MageSuiteImporterGirdFilterPool`, `MageSuiteImporterLogsGridDataProvider` and data source `MageSuite_Importer_log_listing_data_source`: reference the non-existent class `MageSuite\Importer\Model\Collections\Log`, no UI component uses them
- `Helper/Config::shouldLogsBeCleared()`, `Plugin/Indexer/Model/Processor/DisableIndexer::isIndexerEnabled()` (duplicate of the helper method)
- `Model/ResourceModel/CatalogProductRelation` constructor arguments `$entityModel`, `$getProductIdsBySkus` are unused but still pull in `Magento_InventoryCatalogApi`
- `Cron/Scheduler.php` has no registration in this package by design; no project crontab in this repository uses it

External user: `creativestyle/magesuite-qa-assistant` injects `\MageSuite\Importer\Command\Import\Import`.

## Known inaccuracies

- `README.md` is empty
- `module.xml` sequence lacks `MageSuite_ErpConnectorSubmenu`, `Magento_ConfigurableImportExport`, `Magento_AdvancedPricingImportExport`, `Magento_InventoryCatalogApi`, `Magento_CatalogInventory` although classes or menu entries depend on them
- `Test/Unit/Command/File/AbstractDownloader.php` does not end with `Test`, so PHPUnit does not run it

## Tests

- Integration: product import (variations, related/up-sell/cross-sell, categories, image replacement and file sizes, `sync` deletion, URL conflict), transaction rollback incl. custom bunch grouping, command error/warning observers, failed import detector, indexer plugins and commands, image manager, repository
- Unit: file commands, import/parse/map_images commands, dispatcher, runner, factory, writer, JSON-lines adapter, cron scheduler
- Run: `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-importer/Test/Integration/` (see `mgs-cli`)
- Not covered: log cleanup, e-mail notifications, OOM watcher, `KillIndexers`, `DownloadFromUrl`, `run_all_steps`, admin controllers, REST endpoint
