Last updated: 2026-12-02

# مكتبة syrupy للغة APL

اختبار اللقطات. كلمات عربية للغة APL تلف حزمة Python الحقيقية `syrupy`.

## التثبيت

```
عمار مكتبة تحميل syrupy
```

أو من داخل مشروعك:

```apl
استورد syrupy
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `syrupy`، فلازم تكون متسطبة:

```
pip install syrupy
```

## الكلمات اللي بتضيفها

**256 عنصراً عربياً** (الدوال: 207، الثوابت: 49).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `سيروبي_اسيرتيون_اسيرتيون_نتيجة` | `syrupy.assertion.AssertionResult` | دالة |
| `سيروبي_اسيرتيون_ديف_نمط` | `syrupy.assertion.DiffMode` | دالة |
| `سيروبي_اسيرتيون_سنابشوت_اسيرتيون` | `syrupy.assertion.SnapshotAssertion` | دالة |
| `سيروبي_اسيرتيون_سنابشوت_اسيرتيون_اسيرت_طابق` | `syrupy.assertion.SnapshotAssertion.assert_match` | دالة |
| `سيروبي_اسيرتيون_سنابشوت_اسيرتيون_جلب_اسيرت_ديف` | `syrupy.assertion.SnapshotAssertion.get_assert_diff` | دالة |
| `سيروبي_اسيرتيون_سنابشوت_اسيرتيون_وس_يكستينسيون` | `syrupy.assertion.SnapshotAssertion.use_extension` | دالة |
| `سيروبي_اسيرتيون_سنابشوت_اسيرتيون_ويث_ديفاولتس` | `syrupy.assertion.SnapshotAssertion.with_defaults` | دالة |
| `سيروبي_باتشيس_بيتشارم_ديف_باتش_بيتشارم_ديف` | `syrupy.patches.pycharm_diff.patch_pycharm_diff` | دالة |
| `سيروبي_بيانات_ديفيد_سطر` | `syrupy.data.DiffedLine` | دالة |
| `سيروبي_بيانات_سنابشوت` | `syrupy.data.Snapshot` | دالة |
| `سيروبي_بيانات_سنابشوت_كوليكتيون` | `syrupy.data.SnapshotCollection` | دالة |
| `سيروبي_بيانات_سنابشوت_كوليكتيون_أضف` | `syrupy.data.SnapshotCollection.add` | دالة |
| `سيروبي_بيانات_سنابشوت_كوليكتيون_احذف` | `syrupy.data.SnapshotCollection.remove` | دالة |
| `سيروبي_بيانات_سنابشوت_كوليكتيون_جلب` | `syrupy.data.SnapshotCollection.get` | دالة |
| `سيروبي_بيانات_سنابشوت_كوليكتيون_ميرج` | `syrupy.data.SnapshotCollection.merge` | دالة |
| `سيروبي_بيانات_سنابشوت_كوليكتيونس` | `syrupy.data.SnapshotCollections` | دالة |
| `سيروبي_بيانات_سنابشوت_كوليكتيونس_أضف` | `syrupy.data.SnapshotCollections.add` | دالة |
| `سيروبي_بيانات_سنابشوت_كوليكتيونس_جلب` | `syrupy.data.SnapshotCollections.get` | دالة |
| `سيروبي_بيانات_سنابشوت_كوليكتيونس_حدّث` | `syrupy.data.SnapshotCollections.update` | دالة |
| `سيروبي_بيانات_سنابشوت_كوليكتيونس_سيرياليز` | `syrupy.data.SnapshotCollections.serialize` | دالة |
| `سيروبي_بيانات_سنابشوت_كوليكتيونس_ميرج` | `syrupy.data.SnapshotCollections.merge` | دالة |
| `سيروبي_بيانات_سنابشوت_كوليكتيونس_ميرج_سيرياليزيد` | `syrupy.data.SnapshotCollections.merge_serialized` | دالة |
| `سيروبي_بيانات_سنابشوت_ونكنون` | `syrupy.data.SnapshotUnknown` | دالة |
| `سيروبي_بيانات_سنابشوت_ونكنون_كوليكتيون` | `syrupy.data.SnapshotUnknownCollection` | دالة |
| `سيروبي_بيانات_سنابشوت_يمبتي` | `syrupy.data.SnapshotEmpty` | دالة |
| `سيروبي_بيانات_سنابشوت_يمبتي_كوليكتيون` | `syrupy.data.SnapshotEmptyCollection` | دالة |
| `سيروبي_بيتيست_ادوبتيون` | `syrupy.pytest_addoption` | دالة |
| `سيروبي_بيتيست_اسيرتريبر_كومبار` | `syrupy.pytest_assertrepr_compare` | دالة |
| `سيروبي_بيتيست_تيرمينال_سوماري` | `syrupy.pytest_terminal_summary` | دالة |
| `سيروبي_بيتيست_رونتيست_لوجريبورت` | `syrupy.pytest_runtest_logreport` | دالة |
| `سيروبي_بيتيست_سيسيونستارت` | `syrupy.pytest_sessionstart` | دالة |
| `سيروبي_بيتيست_سيسيونفينيش` | `syrupy.pytest_sessionfinish` | دالة |
| `سيروبي_بيتيست_كوليكتستارت` | `syrupy.pytest_collectstart` | دالة |
| `سيروبي_بيتيست_كوليكتيون_فينيش` | `syrupy.pytest_collection_finish` | دالة |
| `سيروبي_بيتيست_كوليكتيون_موديفيتيمس` | `syrupy.pytest_collection_modifyitems` | دالة |
| `سيروبي_بيتيست_كونفيجور` | `syrupy.pytest_configure` | دالة |
| `سيروبي_تيرمينال_بولد` | `syrupy.terminal.bold` | دالة |
| `سيروبي_تيرمينال_تيرمينال_كوديس` | `syrupy.terminal.TerminalCodes` | دالة |
| `سيروبي_تيرمينال_جرين` | `syrupy.terminal.green` | دالة |
| `سيروبي_تيرمينال_خطأ_ستيل` | `syrupy.terminal.error_style` | دالة |
| `سيروبي_تيرمينال_ديسابل_كولور` | `syrupy.terminal.disable_color` | دالة |
| `سيروبي_تيرمينال_ريد` | `syrupy.terminal.red` | دالة |
| `سيروبي_تيرمينال_ريسيت` | `syrupy.terminal.reset` | دالة |
| `سيروبي_تيرمينال_ريسيفيد_ديف_ستيل` | `syrupy.terminal.received_diff_style` | دالة |
| `سيروبي_تيرمينال_ريسيفيد_ستيل` | `syrupy.terminal.received_style` | دالة |
| `سيروبي_تيرمينال_سنابشوت_ديف_ستيل` | `syrupy.terminal.snapshot_diff_style` | دالة |
| `سيروبي_تيرمينال_سنابشوت_ستيل` | `syrupy.terminal.snapshot_style` | دالة |
| `سيروبي_تيرمينال_سوكسيس_ستيل` | `syrupy.terminal.success_style` | دالة |
| `سيروبي_تيرمينال_كونتيكست_ستيل` | `syrupy.terminal.context_style` | دالة |
| `سيروبي_تيرمينال_وارنينج_ستيل` | `syrupy.terminal.warning_style` | دالة |
| `سيروبي_تيرمينال_يلو` | `syrupy.terminal.yellow` | دالة |
| `سيروبي_ديفير_X_ديست` | `syrupy.DeferXDist` | دالة |
| `سيروبي_ديفير_X_ديست_بيتيست_تيستنوديدون` | `syrupy.DeferXDist.pytest_testnodedown` | دالة |
| `سيروبي_ريبورت_سنابشوت_ريبورت` | `syrupy.report.SnapshotReport` | دالة |
| `سيروبي_ريبورت_سنابشوت_ريبورت_نوم_فيليد` | `syrupy.report.SnapshotReport.num_failed` | دالة |
| `سيروبي_ريبورت_سنابشوت_ريبورت_نوم_ونوسيد` | `syrupy.report.SnapshotReport.num_unused` | دالة |
| `سيروبي_ريبورت_سنابشوت_ريبورت_ونوسيد` | `syrupy.report.SnapshotReport.unused` | دالة |
| `سيروبي_ريبورت_يكسبريسيون` | `syrupy.report.Expression` | دالة |
| `سيروبي_ريبورت_يكسبريسيون_كومبوس` | `syrupy.report.Expression.compose` | دالة |
| `سيروبي_ريبورت_يكسبريسيون_يفالوات` | `syrupy.report.Expression.evaluate` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون` | `syrupy.session.SnapshotSession` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_أضف_وركير_ريبورت` | `syrupy.session.SnapshotSession.add_worker_report` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_أضف_وريتين_سنابشوت_لوكاتيونس` | `syrupy.session.SnapshotSession.add_written_snapshot_locations` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_احذف_ونوسيد_سنابشوتس` | `syrupy.session.SnapshotSession.remove_unused_snapshots` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_بدء` | `syrupy.session.SnapshotSession.start` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_ران_عنصر` | `syrupy.session.SnapshotSession.ran_item` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_ريجيستير_ريكويست` | `syrupy.session.SnapshotSession.register_request` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_ريكال_سنابشوت` | `syrupy.session.SnapshotSession.recall_snapshot` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_سنابشوت_اسم_وردير` | `syrupy.session.SnapshotSession.snapshot_name_order` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_سيليكت_عناصر` | `syrupy.session.SnapshotSession.select_items` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_صفّي_فاليد_عناصر` | `syrupy.session.SnapshotSession.filter_valid_items` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_فلوش_سنابشوت_اكتب_كويوي` | `syrupy.session.SnapshotSession.flush_snapshot_write_queue` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_فينيش` | `syrupy.session.SnapshotSession.finish` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_كوليكت_عناصر` | `syrupy.session.SnapshotSession.collect_items` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_كوليكت_مودول` | `syrupy.session.SnapshotSession.collect_module` | دالة |
| `سيروبي_سيسيون_سنابشوت_سيسيون_كويوي_سنابشوت_اكتب` | `syrupy.session.SnapshotSession.queue_snapshot_write` | دالة |
| `سيروبي_سيسيون_عنصر_ستاتوس` | `syrupy.session.ItemStatus` | دالة |
| `سيروبي_فيلتيرس_باثس` | `syrupy.filters.paths` | دالة |
| `سيروبي_فيلتيرس_باثس_تضمين` | `syrupy.filters.paths_include` | دالة |
| `سيروبي_فيلتيرس_بروبس` | `syrupy.filters.props` | دالة |
| `سيروبي_لوكاتيون_بي_تيست_لوكاتيون` | `syrupy.location.PyTestLocation` | دالة |
| `سيروبي_لوكاتيون_بي_تيست_لوكاتيون_مطابقات_سنابشوت_اسم` | `syrupy.location.PyTestLocation.matches_snapshot_name` | دالة |
| `سيروبي_لوكاتيون_بي_تيست_لوكاتيون_مطابقات_سنابشوت_سيت` | `syrupy.location.PyTestLocation.matches_snapshot_site` | دالة |
| `سيروبي_لوكاتيون_بي_تيست_لوكاتيون_مطابقات_سنابشوت_لوكاتيون` | `syrupy.location.PyTestLocation.matches_snapshot_location` | دالة |
| `سيروبي_لوكاتيون_بي_تيست_لوكاتيون_مودول_مسار_مفتاح` | `syrupy.location.PyTestLocation.module_path_key` | دالة |
| `سيروبي_لوكاتيون_بي_تيست_لوكاتيون_ونينج_تيست_مودول_يكسيستس` | `syrupy.location.PyTestLocation.owning_test_module_exists` | دالة |
| `سيروبي_لوكاتيون_بي_تيست_لوكاتيون_ونينج_تيست_مودوليس` | `syrupy.location.PyTestLocation.owning_test_modules` | دالة |
| `سيروبي_ماتشيرس_صارم_مسار_نوع_خطأ` | `syrupy.matchers.StrictPathTypeError` | دالة |
| `سيروبي_ماتشيرس_كومبوس_ماتشيرس` | `syrupy.matchers.compose_matchers` | دالة |
| `سيروبي_ماتشيرس_مسار_قيمة` | `syrupy.matchers.path_value` | دالة |
| `سيروبي_ماتشيرس_مسار_نوع` | `syrupy.matchers.path_type` | دالة |
| `سيروبي_ماتشيرس_مسار_نوع_خطأ` | `syrupy.matchers.PathTypeError` | دالة |
| `سيروبي_وتيلس_جلب_ينف_قيمة` | `syrupy.utils.get_env_value` | دالة |
| `سيروبي_وتيلس_ديكومبريس_جسون` | `syrupy.utils.decompress_json` | دالة |
| `سيروبي_وتيلس_ريبلاك_اتوميك` | `syrupy.utils.replace_atomic` | دالة |
| `سيروبي_وتيلس_سنابشوت_اكتب_سيديكار_باثس` | `syrupy.utils.snapshot_write_sidecar_paths` | دالة |
| `سيروبي_وتيلس_سنابشوت_ملف_قفل_مهلة` | `syrupy.utils.snapshot_file_lock_timeout` | دالة |
| `سيروبي_وتيلس_سنابشوت_ملف_قفل_ينابليد` | `syrupy.utils.snapshot_file_lock_enabled` | دالة |
| `سيروبي_وتيلس_شاولد_وس_سنابشوت_ملف_قفل` | `syrupy.utils.should_use_snapshot_file_lock` | دالة |
| `سيروبي_وتيلس_ضبط_اترس` | `syrupy.utils.set_attrs` | دالة |
| `سيروبي_وتيلس_ضبط_سنابشوت_ملف_قفل` | `syrupy.utils.set_snapshot_file_lock` | دالة |
| `سيروبي_وتيلس_قديف` | `syrupy.utils.qdiff` | دالة |
| `سيروبي_وتيلس_كسديست_نومبروسيسيس` | `syrupy.utils.xdist_numprocesses` | دالة |
| `سيروبي_وتيلس_كلينوب_سنابشوت_اكتب_سيديكارس` | `syrupy.utils.cleanup_snapshot_write_sidecars` | دالة |
| `سيروبي_وتيلس_كومبريس_جسون` | `syrupy.utils.compress_json` | دالة |
| `سيروبي_وتيلس_وارن_سيليكتيد_كوليكتيد_ميسماتش` | `syrupy.utils.warn_selected_collected_mismatch` | دالة |
| `سيروبي_وتيلس_وارن_ينكومبليت_وركير_ريبورتس` | `syrupy.utils.warn_incomplete_worker_reports` | دالة |
| `سيروبي_وتيلس_والك_سنابشوت_دير` | `syrupy.utils.walk_snapshot_dir` | دالة |
| `سيروبي_وتيلس_وبج_اترس` | `syrupy.utils.obj_attrs` | دالة |
| `سيروبي_وتيلس_يس_سنابشوت_اكتب_سيديكار` | `syrupy.utils.is_snapshot_write_sidecar` | دالة |
| `سيروبي_وتيلس_يس_كسديست_وركير` | `syrupy.utils.is_xdist_worker` | دالة |
| `سيروبي_وتيلس_يكسكلوسيف_ملف_قفل` | `syrupy.utils.exclusive_file_lock` | دالة |
| `سيروبي_وتيلس_يمبورت_مودول_ميمبير` | `syrupy.utils.import_module_member` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_ريبورتير` | `syrupy.extensions.base.SnapshotReporter` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_ريبورتير_ديف_أسطر` | `syrupy.extensions.base.SnapshotReporter.diff_lines` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_ريبورتير_ديف_سنابشوتس` | `syrupy.extensions.base.SnapshotReporter.diff_snapshots` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_سيرياليزير` | `syrupy.extensions.base.SnapshotSerializer` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_سيرياليزير_سيرياليز` | `syrupy.extensions.base.SnapshotSerializer.serialize` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج` | `syrupy.extensions.base.SnapshotCollectionStorage` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_احذف_سنابشوتس` | `syrupy.extensions.base.SnapshotCollectionStorage.delete_snapshots` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_اقرأ_سنابشوت` | `syrupy.extensions.base.SnapshotCollectionStorage.read_snapshot` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_اقرأ_سنابشوت_بيانات_فروم_لوكاتيون` | `syrupy.extensions.base.SnapshotCollectionStorage.read_snapshot_data_from_location` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_اقرأ_سنابشوت_كوليكتيون` | `syrupy.extensions.base.SnapshotCollectionStorage.read_snapshot_collection` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_اكتب_سنابشوت` | `syrupy.extensions.base.SnapshotCollectionStorage.write_snapshot` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_اكتب_سنابشوت_كوليكتيون` | `syrupy.extensions.base.SnapshotCollectionStorage.write_snapshot_collection` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_جلب_سنابشوت_اسم` | `syrupy.extensions.base.SnapshotCollectionStorage.get_snapshot_name` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_جلب_لوكاتيون` | `syrupy.extensions.base.SnapshotCollectionStorage.get_location` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_جلب_ملف_باسينام` | `syrupy.extensions.base.SnapshotCollectionStorage.get_file_basename` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_ديرنام` | `syrupy.extensions.base.SnapshotCollectionStorage.dirname` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_ديسكوفير_سنابشوتس` | `syrupy.extensions.base.SnapshotCollectionStorage.discover_snapshots` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_ديسكوفيري_ديرنام` | `syrupy.extensions.base.SnapshotCollectionStorage.discovery_dirname` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_مطابقات_تيست_لوكاتيون` | `syrupy.extensions.base.SnapshotCollectionStorage.matches_test_location` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_ونس_سنابشوت_كوليكتيون` | `syrupy.extensions.base.SnapshotCollectionStorage.owns_snapshot_collection` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كوليكتيون_ستوراج_يس_سنابشوت_لوكاتيون` | `syrupy.extensions.base.SnapshotCollectionStorage.is_snapshot_location` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كومباراتور` | `syrupy.extensions.base.SnapshotComparator` | دالة |
| `سيروبي_يكستينسيونس_أساس_سنابشوت_كومباراتور_مطابقات` | `syrupy.extensions.base.SnapshotComparator.matches` | دالة |
| `سيروبي_يكستينسيونس_أساس_مجرد_سيروبي_يكستينسيون` | `syrupy.extensions.base.AbstractSyrupyExtension` | دالة |
| `سيروبي_يكستينسيونس_امبير_اترس_بلوجين_اترس_بلوجين` | `syrupy.extensions.amber.attrs_plugin.AttrsPlugin` | دالة |
| `سيروبي_يكستينسيونس_امبير_اترس_بلوجين_اترس_بلوجين_سيرياليز` | `syrupy.extensions.amber.attrs_plugin.AttrsPlugin.serialize` | دالة |
| `سيروبي_يكستينسيونس_امبير_اترس_بلوجين_اترس_بلوجين_يس_بيانات_سيرياليزابل` | `syrupy.extensions.amber.attrs_plugin.AttrsPlugin.is_data_serializable` | دالة |
| `سيروبي_يكستينسيونس_امبير_امبير_سنابشوت_يكستينسيون` | `syrupy.extensions.amber.AmberSnapshotExtension` | دالة |
| `سيروبي_يكستينسيونس_امبير_امبير_سنابشوت_يكستينسيون_احذف_سنابشوتس` | `syrupy.extensions.amber.AmberSnapshotExtension.delete_snapshots` | دالة |
| `سيروبي_يكستينسيونس_امبير_امبير_سنابشوت_يكستينسيون_اقرأ_سنابشوت_بيانات_فروم_لوكاتيون` | `syrupy.extensions.amber.AmberSnapshotExtension.read_snapshot_data_from_location` | دالة |
| `سيروبي_يكستينسيونس_امبير_امبير_سنابشوت_يكستينسيون_اقرأ_سنابشوت_كوليكتيون` | `syrupy.extensions.amber.AmberSnapshotExtension.read_snapshot_collection` | دالة |
| `سيروبي_يكستينسيونس_امبير_امبير_سنابشوت_يكستينسيون_اكتب_سنابشوت_كوليكتيون` | `syrupy.extensions.amber.AmberSnapshotExtension.write_snapshot_collection` | دالة |
| `سيروبي_يكستينسيونس_امبير_امبير_سنابشوت_يكستينسيون_سيرياليز` | `syrupy.extensions.amber.AmberSnapshotExtension.serialize` | دالة |
| `سيروبي_يكستينسيونس_امبير_بيدانتيك_بلوجين_بيدانتيك_بلوجين` | `syrupy.extensions.amber.pydantic_plugin.PydanticPlugin` | دالة |
| `سيروبي_يكستينسيونس_امبير_بيدانتيك_بلوجين_بيدانتيك_بلوجين_سيرياليز` | `syrupy.extensions.amber.pydantic_plugin.PydanticPlugin.serialize` | دالة |
| `سيروبي_يكستينسيونس_امبير_بيدانتيك_بلوجين_بيدانتيك_بلوجين_يس_بيانات_سيرياليزابل` | `syrupy.extensions.amber.pydantic_plugin.PydanticPlugin.is_data_serializable` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_اتر_جيتير` | `syrupy.extensions.amber.serializer.attr_getter` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير` | `syrupy.extensions.amber.serializer.AmberDataSerializer` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_اقرأ_ملف` | `syrupy.extensions.amber.serializer.AmberDataSerializer.read_file` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_اكتب_ملف` | `syrupy.extensions.amber.serializer.AmberDataSerializer.write_file` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_بلوجين` | `syrupy.extensions.amber.serializer.AmberDataSerializerPlugin` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_بلوجين_سيرياليز` | `syrupy.extensions.amber.serializer.AmberDataSerializerPlugin.serialize` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_بلوجين_يس_بيانات_سيرياليزابل` | `syrupy.extensions.amber.serializer.AmberDataSerializerPlugin.is_data_serializable` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_رتّب` | `syrupy.extensions.amber.serializer.AmberDataSerializer.sort` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_سنابشوت_رتّب_مفتاح` | `syrupy.extensions.amber.serializer.AmberDataSerializer.snapshot_sort_key` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_سيرياليز` | `syrupy.extensions.amber.serializer.AmberDataSerializer.serialize` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_سيرياليز_داتاكلاس` | `syrupy.extensions.amber.serializer.AmberDataSerializer.serialize_dataclass` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_سيرياليز_رقم` | `syrupy.extensions.amber.serializer.AmberDataSerializer.serialize_number` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_سيرياليز_ضبط` | `syrupy.extensions.amber.serializer.AmberDataSerializer.serialize_set` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_سيرياليز_فونكتيون` | `syrupy.extensions.amber.serializer.AmberDataSerializer.serialize_function` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_سيرياليز_قاموس` | `syrupy.extensions.amber.serializer.AmberDataSerializer.serialize_dict` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_سيرياليز_كوستوم_يتيرابل` | `syrupy.extensions.amber.serializer.AmberDataSerializer.serialize_custom_iterable` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_سيرياليز_ناميدتوبل` | `syrupy.extensions.amber.serializer.AmberDataSerializer.serialize_namedtuple` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_سيرياليز_نص` | `syrupy.extensions.amber.serializer.AmberDataSerializer.serialize_string` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_سيرياليز_ونكنون` | `syrupy.extensions.amber.serializer.AmberDataSerializer.serialize_unknown` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_سيرياليز_يتيرابل` | `syrupy.extensions.amber.serializer.AmberDataSerializer.serialize_iterable` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_مرتب` | `syrupy.extensions.amber.serializer.AmberDataSerializerSorted` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_وبجيكت_اترس` | `syrupy.extensions.amber.serializer.AmberDataSerializer.object_attrs` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_وبجيكت_اس_ناميد_صف` | `syrupy.extensions.amber.serializer.AmberDataSerializer.object_as_named_tuple` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_وبجيكت_نوع` | `syrupy.extensions.amber.serializer.AmberDataSerializer.object_type` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_ويث_يندينت` | `syrupy.extensions.amber.serializer.AmberDataSerializer.with_indent` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_ريبر` | `syrupy.extensions.amber.serializer.Repr` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_عنصر_جيتير` | `syrupy.extensions.amber.serializer.item_getter` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_مالفورميد_امبير_ملف` | `syrupy.extensions.amber.serializer.MalformedAmberFile` | دالة |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_ميسينج_فيرسيون_خطأ` | `syrupy.extensions.amber.serializer.MissingVersionError` | دالة |
| `سيروبي_يكستينسيونس_جسون_JSON_سنابشوت_يكستينسيون` | `syrupy.extensions.json.JSONSnapshotExtension` | دالة |
| `سيروبي_يكستينسيونس_جسون_JSON_سنابشوت_يكستينسيون_رتّب` | `syrupy.extensions.json.JSONSnapshotExtension.sort` | دالة |
| `سيروبي_يكستينسيونس_جسون_JSON_سنابشوت_يكستينسيون_سيرياليز` | `syrupy.extensions.json.JSONSnapshotExtension.serialize` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_اكتب_نمط` | `syrupy.extensions.single_file.WriteMode` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_امبير_سنابشوت_يكستينسيون` | `syrupy.extensions.single_file.SingleFileAmberSnapshotExtension` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_امبير_سنابشوت_يكستينسيون_اقرأ_سنابشوت_بيانات_فروم_لوكاتيون` | `syrupy.extensions.single_file.SingleFileAmberSnapshotExtension.read_snapshot_data_from_location` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_امبير_سنابشوت_يكستينسيون_اكتب_سنابشوت_كوليكتيون` | `syrupy.extensions.single_file.SingleFileAmberSnapshotExtension.write_snapshot_collection` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_امبير_سنابشوت_يكستينسيون_سيرياليز` | `syrupy.extensions.single_file.SingleFileAmberSnapshotExtension.serialize` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون` | `syrupy.extensions.single_file.SingleFileSnapshotExtension` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_احذف_سنابشوتس` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.delete_snapshots` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_اقرأ_سنابشوت_بيانات_فروم_لوكاتيون` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.read_snapshot_data_from_location` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_اقرأ_سنابشوت_كوليكتيون` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.read_snapshot_collection` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_اكتب_سنابشوت_كوليكتيون` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.write_snapshot_collection` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_جلب_اكتب_ينكودينج` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.get_write_encoding` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_جلب_سنابشوت_اسم` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.get_snapshot_name` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_جلب_سوبورتيد_داتاكلاس` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.get_supported_dataclass` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_جلب_ملف_باسينام` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.get_file_basename` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_ديرنام` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.dirname` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_ديسكوفيري_ديرنام` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.discovery_dirname` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_سيرياليز` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.serialize` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_مطابقات_تيست_لوكاتيون` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.matches_test_location` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_ونس_سنابشوت_كوليكتيون` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.owns_snapshot_collection` | دالة |
| `سيروبي_يكستينسيونس_سينجل_ملف_سينجل_ملف_سنابشوت_يكستينسيون_يس_سنابشوت_لوكاتيون` | `syrupy.extensions.single_file.SingleFileSnapshotExtension.is_snapshot_location` | دالة |
| `سيروبي_يكستينسيونس_يماج_PNG_يماج_سنابشوت_يكستينسيون` | `syrupy.extensions.image.PNGImageSnapshotExtension` | دالة |
| `سيروبي_يكستينسيونس_يماج_SVG_يماج_سنابشوت_يكستينسيون` | `syrupy.extensions.image.SVGImageSnapshotExtension` | دالة |
| `سيروبي_يكستينسيونس_يماج_SVG_يماج_سنابشوت_يكستينسيون_سيرياليز` | `syrupy.extensions.image.SVGImageSnapshotExtension.serialize` | دالة |
| `سيروبي_يكسيبتيونس_تينتيد_سنابشوت_خطأ` | `syrupy.exceptions.TaintedSnapshotError` | دالة |
| `سيروبي_يكسيبتيونس_سنابشوت_دويس_نوت_يكسيست` | `syrupy.exceptions.SnapshotDoesNotExist` | دالة |
| `سيروبي_يكسيبتيونس_فيليد_إلى_حمّل_مودول_ميمبير` | `syrupy.exceptions.FailedToLoadModuleMember` | دالة |
| `سيروبي_اسيرتيون_TYPE_تشيكينج` | `syrupy.assertion.TYPE_CHECKING` | ثابت |
| `سيروبي_اسيرتيون_ديف_نمط_ديتيليد` | `syrupy.assertion.DiffMode.DETAILED` | ثابت |
| `سيروبي_اسيرتيون_ديف_نمط_ديسابليد` | `syrupy.assertion.DiffMode.DISABLED` | ثابت |
| `سيروبي_بيانات_TYPE_تشيكينج` | `syrupy.data.TYPE_CHECKING` | ثابت |
| `سيروبي_بيانات_سنابشوت_EMPTY_كوليكتيون_KEY` | `syrupy.data.SNAPSHOT_EMPTY_COLLECTION_KEY` | ثابت |
| `سيروبي_بيانات_سنابشوت_ونكنون_كوليكتيون_KEY` | `syrupy.data.SNAPSHOT_UNKNOWN_COLLECTION_KEY` | ثابت |
| `سيروبي_تيرمينال_تيرمينال_كوديس_END` | `syrupy.terminal.TerminalCodes.END` | ثابت |
| `سيروبي_تيرمينال_تيرمينال_كوديس_ESC` | `syrupy.terminal.TerminalCodes.ESC` | ثابت |
| `سيروبي_تيرمينال_تيرمينال_كوديس_باكجراوند_256` | `syrupy.terminal.TerminalCodes.BACKGROUND_256` | ثابت |
| `سيروبي_تيرمينال_تيرمينال_كوديس_فوريجراوند_256` | `syrupy.terminal.TerminalCodes.FOREGROUND_256` | ثابت |
| `سيروبي_ريبورت_TYPE_تشيكينج` | `syrupy.report.TYPE_CHECKING` | ثابت |
| `سيروبي_ريبورت_بيتيست_NODE_SEP` | `syrupy.report.PYTEST_NODE_SEP` | ثابت |
| `سيروبي_سيسيون_EXIT_ستاتوس_FAIL_ونوسيد` | `syrupy.session.EXIT_STATUS_FAIL_UNUSED` | ثابت |
| `سيروبي_سيسيون_TYPE_تشيكينج` | `syrupy.session.TYPE_CHECKING` | ثابت |
| `سيروبي_فيلتيرس_TYPE_تشيكينج` | `syrupy.filters.TYPE_CHECKING` | ثابت |
| `سيروبي_كونستانتس_DIFF_LINE_COUNT_LIMIT` | `syrupy.constants.DIFF_LINE_COUNT_LIMIT` | ثابت |
| `سيروبي_كونستانتس_DIFF_LINE_WIDTH_LIMIT` | `syrupy.constants.DIFF_LINE_WIDTH_LIMIT` | ثابت |
| `سيروبي_كونستانتس_EXIT_ستاتوس_FAIL_ونوسيد` | `syrupy.constants.EXIT_STATUS_FAIL_UNUSED` | ثابت |
| `سيروبي_كونستانتس_TEXT_ينكودينج` | `syrupy.constants.TEXT_ENCODING` | ثابت |
| `سيروبي_كونستانتس_بيتيست_NODE_SEP` | `syrupy.constants.PYTEST_NODE_SEP` | ثابت |
| `سيروبي_كونستانتس_ديسابل_COLOR_ENV_VAR` | `syrupy.constants.DISABLE_COLOR_ENV_VAR` | ثابت |
| `سيروبي_كونستانتس_سنابشوت_EMPTY_كوليكتيون_KEY` | `syrupy.constants.SNAPSHOT_EMPTY_COLLECTION_KEY` | ثابت |
| `سيروبي_كونستانتس_سنابشوت_ونكنون_كوليكتيون_KEY` | `syrupy.constants.SNAPSHOT_UNKNOWN_COLLECTION_KEY` | ثابت |
| `سيروبي_كونستانتس_سيمبول_NEW_LINE` | `syrupy.constants.SYMBOL_NEW_LINE` | ثابت |
| `سيروبي_كونستانتس_سيمبول_كارياج` | `syrupy.constants.SYMBOL_CARRIAGE` | ثابت |
| `سيروبي_كونستانتس_سيمبول_يليبسيس` | `syrupy.constants.SYMBOL_ELLIPSIS` | ثابت |
| `سيروبي_لوكاتيون_بيتيست_NODE_SEP` | `syrupy.location.PYTEST_NODE_SEP` | ثابت |
| `سيروبي_ماتشيرس_TYPE_تشيكينج` | `syrupy.matchers.TYPE_CHECKING` | ثابت |
| `سيروبي_وتيلس_DIFF_LINE_COUNT_LIMIT` | `syrupy.utils.DIFF_LINE_COUNT_LIMIT` | ثابت |
| `سيروبي_وتيلس_DIFF_LINE_WIDTH_LIMIT` | `syrupy.utils.DIFF_LINE_WIDTH_LIMIT` | ثابت |
| `سيروبي_وتيلس_سيمبول_يليبسيس` | `syrupy.utils.SYMBOL_ELLIPSIS` | ثابت |
| `سيروبي_يكستينسيونس_أساس_TYPE_تشيكينج` | `syrupy.extensions.base.TYPE_CHECKING` | ثابت |
| `سيروبي_يكستينسيونس_أساس_سيمبول_NEW_LINE` | `syrupy.extensions.base.SYMBOL_NEW_LINE` | ثابت |
| `سيروبي_يكستينسيونس_أساس_سيمبول_كارياج` | `syrupy.extensions.base.SYMBOL_CARRIAGE` | ثابت |
| `سيروبي_يكستينسيونس_أساس_سيمبول_يليبسيس` | `syrupy.extensions.base.SYMBOL_ELLIPSIS` | ثابت |
| `سيروبي_يكستينسيونس_امبير_TYPE_تشيكينج` | `syrupy.extensions.amber.TYPE_CHECKING` | ثابت |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_TEXT_ينكودينج` | `syrupy.extensions.amber.serializer.TEXT_ENCODING` | ثابت |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_TYPE_تشيكينج` | `syrupy.extensions.amber.serializer.TYPE_CHECKING` | ثابت |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_فيرسيون` | `syrupy.extensions.amber.serializer.AmberDataSerializer.VERSION` | ثابت |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_امبير_بيانات_سيرياليزير_مرتب_فيرسيون` | `syrupy.extensions.amber.serializer.AmberDataSerializerSorted.VERSION` | ثابت |
| `سيروبي_يكستينسيونس_امبير_سيرياليزير_سيمبول_يليبسيس` | `syrupy.extensions.amber.serializer.SYMBOL_ELLIPSIS` | ثابت |
| `سيروبي_يكستينسيونس_جسون_TYPE_تشيكينج` | `syrupy.extensions.json.TYPE_CHECKING` | ثابت |
| `سيروبي_يكستينسيونس_جسون_سيمبول_يليبسيس` | `syrupy.extensions.json.SYMBOL_ELLIPSIS` | ثابت |
| `سيروبي_يكستينسيونس_سينجل_ملف_TEXT_ينكودينج` | `syrupy.extensions.single_file.TEXT_ENCODING` | ثابت |
| `سيروبي_يكستينسيونس_سينجل_ملف_TYPE_تشيكينج` | `syrupy.extensions.single_file.TYPE_CHECKING` | ثابت |
| `سيروبي_يكستينسيونس_سينجل_ملف_اكتب_نمط_TEXT` | `syrupy.extensions.single_file.WriteMode.TEXT` | ثابت |
| `سيروبي_يكستينسيونس_سينجل_ملف_اكتب_نمط_بيناري` | `syrupy.extensions.single_file.WriteMode.BINARY` | ثابت |
| `سيروبي_يكستينسيونس_يماج_TEXT_ينكودينج` | `syrupy.extensions.image.TEXT_ENCODING` | ثابت |
| `سيروبي_يكستينسيونس_يماج_TYPE_تشيكينج` | `syrupy.extensions.image.TYPE_CHECKING` | ثابت |
