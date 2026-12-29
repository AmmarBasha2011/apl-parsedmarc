Last updated: 2026-12-06

# مكتبة parsedmarc للغة APL

مكتبة parsedmarc للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `parsedmarc`.

## التثبيت

```
عمار مكتبة تحميل parsedmarc
```

أو من داخل مشروعك:

```apl
استورد parsedmarc
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `parsedmarc`، فلازم تكون متسطبة:

```
pip install parsedmarc
```

## الكلمات اللي بتضيفها

**213 عنصراً عربياً** (الدوال: 155، الثوابت: 58).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بارسيدمارك_ألحق_جسون` | `parsedmarc.append_json` | دالة |
| `بارسيدمارك_ألحق_كسف` | `parsedmarc.append_csv` | دالة |
| `بارسيدمارك_أنواع_IP_ساورك_معلومات` | `parsedmarc.types.IPSourceInfo` | دالة |
| `بارسيدمارك_أنواع_اجريجات_اليجنمينت` | `parsedmarc.types.AggregateAlignment` | دالة |
| `بارسيدمارك_أنواع_اجريجات_اوث_ريسولتس` | `parsedmarc.types.AggregateAuthResults` | دالة |
| `بارسيدمارك_أنواع_اجريجات_اوث_نتيجة_DKIM` | `parsedmarc.types.AggregateAuthResultDKIM` | دالة |
| `بارسيدمارك_أنواع_اجريجات_اوث_نتيجة_SPF` | `parsedmarc.types.AggregateAuthResultSPF` | دالة |
| `بارسيدمارك_أنواع_اجريجات_بارسيد_ريبورت` | `parsedmarc.types.AggregateParsedReport` | دالة |
| `بارسيدمارك_أنواع_اجريجات_بوليسي_بوبليشيد` | `parsedmarc.types.AggregatePolicyPublished` | دالة |
| `بارسيدمارك_أنواع_اجريجات_بوليسي_وفيريد_ريسون` | `parsedmarc.types.AggregatePolicyOverrideReason` | دالة |
| `بارسيدمارك_أنواع_اجريجات_بوليسي_يفالواتيد` | `parsedmarc.types.AggregatePolicyEvaluated` | دالة |
| `بارسيدمارك_أنواع_اجريجات_ريبورت` | `parsedmarc.types.AggregateReport` | دالة |
| `بارسيدمارك_أنواع_اجريجات_ريبورت_ميتاداتا` | `parsedmarc.types.AggregateReportMetadata` | دالة |
| `بارسيدمارك_أنواع_اجريجات_ريكورد` | `parsedmarc.types.AggregateRecord` | دالة |
| `بارسيدمارك_أنواع_اجريجات_يدينتيفيرس` | `parsedmarc.types.AggregateIdentifiers` | دالة |
| `بارسيدمارك_أنواع_بارسيد_يميل` | `parsedmarc.types.ParsedEmail` | دالة |
| `بارسيدمارك_أنواع_بارسينج_ريسولتس` | `parsedmarc.types.ParsingResults` | دالة |
| `بارسيدمارك_أنواع_سمتبتلس_بارسيد_ريبورت` | `parsedmarc.types.SMTPTLSParsedReport` | دالة |
| `بارسيدمارك_أنواع_سمتبتلس_بوليسي` | `parsedmarc.types.SMTPTLSPolicy` | دالة |
| `بارسيدمارك_أنواع_سمتبتلس_بوليسي_سوماري` | `parsedmarc.types.SMTPTLSPolicySummary` | دالة |
| `بارسيدمارك_أنواع_سمتبتلس_ريبورت` | `parsedmarc.types.SMTPTLSReport` | دالة |
| `بارسيدمارك_أنواع_سمتبتلس_فيلور_ديتيلس` | `parsedmarc.types.SMTPTLSFailureDetails` | دالة |
| `بارسيدمارك_أنواع_سمتبتلس_فيلور_ديتيلس_وبتيونال` | `parsedmarc.types.SMTPTLSFailureDetailsOptional` | دالة |
| `بارسيدمارك_أنواع_فيلور_بارسيد_ريبورت` | `parsedmarc.types.FailureParsedReport` | دالة |
| `بارسيدمارك_أنواع_فيلور_ريبورت` | `parsedmarc.types.FailureReport` | دالة |
| `بارسيدمارك_أنواع_يميل_اتاتشمينت` | `parsedmarc.types.EmailAttachment` | دالة |
| `بارسيدمارك_أنواع_يميل_ادريس` | `parsedmarc.types.EmailAddress` | دالة |
| `بارسيدمارك_إعداد_بارسير_إعداد` | `parsedmarc.config.ParserConfig` | دالة |
| `بارسيدمارك_إعداد_سين_ريبورت_ذاكرة_مؤقتة` | `parsedmarc.config.SeenReportCache` | دالة |
| `بارسيدمارك_باراليل_باراليل_طبّق` | `parsedmarc.parallel.parallel_map` | دالة |
| `بارسيدمارك_بارس_اجريجات_ريبورت_كسمل` | `parsedmarc.parse_aggregate_report_xml` | دالة |
| `بارسيدمارك_بارس_اجريجات_ريبورت_ملف` | `parsedmarc.parse_aggregate_report_file` | دالة |
| `بارسيدمارك_بارس_ريبورت_ملف` | `parsedmarc.parse_report_file` | دالة |
| `بارسيدمارك_بارس_ريبورت_يميل` | `parsedmarc.parse_report_email` | دالة |
| `بارسيدمارك_بارس_سمتب_تلس_ريبورت_جسون` | `parsedmarc.parse_smtp_tls_report_json` | دالة |
| `بارسيدمارك_بارس_فيلور_ريبورت` | `parsedmarc.parse_failure_report` | دالة |
| `بارسيدمارك_بارس_مهلة_خطأ` | `parsedmarc.ParseTimeoutError` | دالة |
| `بارسيدمارك_بارسيد_اجريجات_ريبورتس_إلى_كسف` | `parsedmarc.parsed_aggregate_reports_to_csv` | دالة |
| `بارسيدمارك_بارسيد_اجريجات_ريبورتس_إلى_كسف_روس` | `parsedmarc.parsed_aggregate_reports_to_csv_rows` | دالة |
| `بارسيدمارك_بارسيد_سمتب_تلس_ريبورتس_إلى_كسف` | `parsedmarc.parsed_smtp_tls_reports_to_csv` | دالة |
| `بارسيدمارك_بارسيد_سمتب_تلس_ريبورتس_إلى_كسف_روس` | `parsedmarc.parsed_smtp_tls_reports_to_csv_rows` | دالة |
| `بارسيدمارك_بارسيد_فيلور_ريبورتس_إلى_كسف` | `parsedmarc.parsed_failure_reports_to_csv` | دالة |
| `بارسيدمارك_بارسيد_فيلور_ريبورتس_إلى_كسف_روس` | `parsedmarc.parsed_failure_reports_to_csv_rows` | دالة |
| `بارسيدمارك_بارسير_خطأ` | `parsedmarc.ParserError` | دالة |
| `بارسيدمارك_بوستجريس_الريدي_سافيد` | `parsedmarc.postgres.AlreadySaved` | دالة |
| `بارسيدمارك_بوستجريس_بوستجر_SQL_خطأ` | `parsedmarc.postgres.PostgreSQLError` | دالة |
| `بارسيدمارك_بوستجريس_بوستجر_SQL_ريجيكتيد_ريبورت` | `parsedmarc.postgres.PostgreSQLRejectedReport` | دالة |
| `بارسيدمارك_بوستجريس_بوستجر_SQL_كلينت` | `parsedmarc.postgres.PostgreSQLClient` | دالة |
| `بارسيدمارك_بوستجريس_بوستجر_SQL_كلينت_أغلق` | `parsedmarc.postgres.PostgreSQLClient.close` | دالة |
| `بارسيدمارك_بوستجريس_بوستجر_SQL_كلينت_إنشاء_تابليس` | `parsedmarc.postgres.PostgreSQLClient.create_tables` | دالة |
| `بارسيدمارك_بوستجريس_بوستجر_SQL_كلينت_ساف_اجريجات_ريبورت_إلى_بوستجريسقل` | `parsedmarc.postgres.PostgreSQLClient.save_aggregate_report_to_postgresql` | دالة |
| `بارسيدمارك_بوستجريس_بوستجر_SQL_كلينت_ساف_سمتب_تلس_ريبورت_إلى_بوستجريسقل` | `parsedmarc.postgres.PostgreSQLClient.save_smtp_tls_report_to_postgresql` | دالة |
| `بارسيدمارك_بوستجريس_بوستجر_SQL_كلينت_ساف_فيلور_ريبورت_إلى_بوستجريسقل` | `parsedmarc.postgres.PostgreSQLClient.save_failure_report_to_postgresql` | دالة |
| `بارسيدمارك_جلب_دمارك_ريبورتس_فروم_مبوكس` | `parsedmarc.get_dmarc_reports_from_mbox` | دالة |
| `بارسيدمارك_جلب_دمارك_ريبورتس_فروم_ميلبوكس` | `parsedmarc.get_dmarc_reports_from_mailbox` | دالة |
| `بارسيدمارك_جلب_ريبورت_اضمم` | `parsedmarc.get_report_zip` | دالة |
| `بارسيدمارك_س_3_S_3_كلينت` | `parsedmarc.s3.S3Client` | دالة |
| `بارسيدمارك_س_3_S_3_كلينت_أغلق` | `parsedmarc.s3.S3Client.close` | دالة |
| `بارسيدمارك_س_3_S_3_كلينت_ساف_اجريجات_ريبورت_إلى_س_3` | `parsedmarc.s3.S3Client.save_aggregate_report_to_s3` | دالة |
| `بارسيدمارك_س_3_S_3_كلينت_ساف_ريبورت_إلى_س_3` | `parsedmarc.s3.S3Client.save_report_to_s3` | دالة |
| `بارسيدمارك_س_3_S_3_كلينت_ساف_سمتب_تلس_ريبورت_إلى_س_3` | `parsedmarc.s3.S3Client.save_smtp_tls_report_to_s3` | دالة |
| `بارسيدمارك_س_3_S_3_كلينت_ساف_فورينسيك_ريبورت_إلى_س_3` | `parsedmarc.s3.S3Client.save_forensic_report_to_s3` | دالة |
| `بارسيدمارك_س_3_S_3_كلينت_ساف_فيلور_ريبورت_إلى_س_3` | `parsedmarc.s3.S3Client.save_failure_report_to_s3` | دالة |
| `بارسيدمارك_ساف_اوتبوت` | `parsedmarc.save_output` | دالة |
| `بارسيدمارك_سبلونك_HEC_كلينت` | `parsedmarc.splunk.HECClient` | دالة |
| `بارسيدمارك_سبلونك_HEC_كلينت_أغلق` | `parsedmarc.splunk.HECClient.close` | دالة |
| `بارسيدمارك_سبلونك_HEC_كلينت_ساف_اجريجات_ريبورتس_إلى_سبلونك` | `parsedmarc.splunk.HECClient.save_aggregate_reports_to_splunk` | دالة |
| `بارسيدمارك_سبلونك_HEC_كلينت_ساف_سمتب_تلس_ريبورتس_إلى_سبلونك` | `parsedmarc.splunk.HECClient.save_smtp_tls_reports_to_splunk` | دالة |
| `بارسيدمارك_سبلونك_HEC_كلينت_ساف_فورينسيك_ريبورتس_إلى_سبلونك` | `parsedmarc.splunk.HECClient.save_forensic_reports_to_splunk` | دالة |
| `بارسيدمارك_سبلونك_HEC_كلينت_ساف_فيلور_ريبورتس_إلى_سبلونك` | `parsedmarc.splunk.HECClient.save_failure_reports_to_splunk` | دالة |
| `بارسيدمارك_سبلونك_سبلونك_خطأ` | `parsedmarc.splunk.SplunkError` | دالة |
| `بارسيدمارك_سجل_كونفيجور_تسجيل` | `parsedmarc.log.configure_logging` | دالة |
| `بارسيدمارك_سيسلوج_سيسلوج_كلينت` | `parsedmarc.syslog.SyslogClient` | دالة |
| `بارسيدمارك_سيسلوج_سيسلوج_كلينت_أغلق` | `parsedmarc.syslog.SyslogClient.close` | دالة |
| `بارسيدمارك_سيسلوج_سيسلوج_كلينت_ساف_اجريجات_ريبورت_إلى_سيسلوج` | `parsedmarc.syslog.SyslogClient.save_aggregate_report_to_syslog` | دالة |
| `بارسيدمارك_سيسلوج_سيسلوج_كلينت_ساف_سمتب_تلس_ريبورت_إلى_سيسلوج` | `parsedmarc.syslog.SyslogClient.save_smtp_tls_report_to_syslog` | دالة |
| `بارسيدمارك_سيسلوج_سيسلوج_كلينت_ساف_فورينسيك_ريبورت_إلى_سيسلوج` | `parsedmarc.syslog.SyslogClient.save_forensic_report_to_syslog` | دالة |
| `بارسيدمارك_سيسلوج_سيسلوج_كلينت_ساف_فيلور_ريبورت_إلى_سيسلوج` | `parsedmarc.syslog.SyslogClient.save_failure_report_to_syslog` | دالة |
| `بارسيدمارك_كلي_API_خطأ` | `parsedmarc.cli.APIError` | دالة |
| `بارسيدمارك_كلي_كونفيجوراتيون_خطأ` | `parsedmarc.cli.ConfigurationError` | دالة |
| `بارسيدمارك_لوكي_لوكي_خطأ` | `parsedmarc.loki.LokiError` | دالة |
| `بارسيدمارك_لوكي_لوكي_كلينت` | `parsedmarc.loki.LokiClient` | دالة |
| `بارسيدمارك_لوكي_لوكي_كلينت_أغلق` | `parsedmarc.loki.LokiClient.close` | دالة |
| `بارسيدمارك_لوكي_لوكي_كلينت_ساف_اجريجات_ريبورت_إلى_لوكي` | `parsedmarc.loki.LokiClient.save_aggregate_report_to_loki` | دالة |
| `بارسيدمارك_لوكي_لوكي_كلينت_ساف_سمتب_تلس_ريبورت_إلى_لوكي` | `parsedmarc.loki.LokiClient.save_smtp_tls_report_to_loki` | دالة |
| `بارسيدمارك_لوكي_لوكي_كلينت_ساف_فيلور_ريبورت_إلى_لوكي` | `parsedmarc.loki.LokiClient.save_failure_report_to_loki` | دالة |
| `بارسيدمارك_محاولات_محاولة_ستور` | `parsedmarc.attempts.AttemptStore` | دالة |
| `بارسيدمارك_محاولات_محاولة_ستور_امسح` | `parsedmarc.attempts.AttemptStore.clear` | دالة |
| `بارسيدمارك_محاولات_محاولة_ستور_حمّل` | `parsedmarc.attempts.AttemptStore.load` | دالة |
| `بارسيدمارك_محاولات_محاولة_ستور_ريكورد` | `parsedmarc.attempts.AttemptStore.record` | دالة |
| `بارسيدمارك_محاولات_محاولة_ستور_عدد` | `parsedmarc.attempts.AttemptStore.count` | دالة |
| `بارسيدمارك_محاولات_محاولة_مفتاح` | `parsedmarc.attempts.attempt_key` | دالة |
| `بارسيدمارك_ميل_MS_جراف_كونيكتيون` | `parsedmarc.mail.MSGraphConnection` | دالة |
| `بارسيدمارك_واتش_ينبوكس` | `parsedmarc.watch_inbox` | دالة |
| `بارسيدمارك_وبينسيرتش_إنشاء_بيانات_ستريمس` | `parsedmarc.opensearch.create_data_streams` | دالة |
| `بارسيدمارك_وبينسيرتش_إنشاء_ينديكسيس` | `parsedmarc.opensearch.create_indexes` | دالة |
| `بارسيدمارك_وبينسيرتش_افتح_سيرتش_خطأ` | `parsedmarc.opensearch.OpenSearchError` | دالة |
| `بارسيدمارك_وبينسيرتش_الريدي_سافيد` | `parsedmarc.opensearch.AlreadySaved` | دالة |
| `بارسيدمارك_وبينسيرتش_ساف_اجريجات_ريبورت_إلى_وبينسيرتش` | `parsedmarc.opensearch.save_aggregate_report_to_opensearch` | دالة |
| `بارسيدمارك_وبينسيرتش_ساف_سمتب_تلس_ريبورت_إلى_وبينسيرتش` | `parsedmarc.opensearch.save_smtp_tls_report_to_opensearch` | دالة |
| `بارسيدمارك_وبينسيرتش_ساف_فيلور_ريبورت_إلى_وبينسيرتش` | `parsedmarc.opensearch.save_failure_report_to_opensearch` | دالة |
| `بارسيدمارك_وبينسيرتش_ضبط_هوستس` | `parsedmarc.opensearch.set_hosts` | دالة |
| `بارسيدمارك_وبينسيرتش_ميجرات_ينديكسيس` | `parsedmarc.opensearch.migrate_indexes` | دالة |
| `بارسيدمارك_وتيلس_IP_ادريس_معلومات` | `parsedmarc.utils.IPAddressInfo` | دالة |
| `بارسيدمارك_وتيلس_اعكس_DNS_سيرفيك` | `parsedmarc.utils.ReverseDNSService` | دالة |
| `بارسيدمارك_وتيلس_بارس_يميل` | `parsedmarc.utils.parse_email` | دالة |
| `بارسيدمارك_وتيلس_بارس_يميل_ادريس` | `parsedmarc.utils.parse_email_address` | دالة |
| `بارسيدمارك_وتيلس_تيميستامب_إلى_تاريخ_ووقت` | `parsedmarc.utils.timestamp_to_datetime` | دالة |
| `بارسيدمارك_وتيلس_تيميستامب_إلى_هومان` | `parsedmarc.utils.timestamp_to_human` | دالة |
| `بارسيدمارك_وتيلس_جلب_أساس_دومين` | `parsedmarc.utils.get_base_domain` | دالة |
| `بارسيدمارك_وتيلس_جلب_اعكس_دنس` | `parsedmarc.utils.get_reverse_dns` | دالة |
| `بارسيدمارك_وتيلس_جلب_سيرفيك_فروم_اعكس_دنس_أساس_دومين` | `parsedmarc.utils.get_service_from_reverse_dns_base_domain` | دالة |
| `بارسيدمارك_وتيلس_جلب_فيلينام_ساف_نص` | `parsedmarc.utils.get_filename_safe_string` | دالة |
| `بارسيدمارك_وتيلس_جلب_يب_ادريس_دب_ريكورد` | `parsedmarc.utils.get_ip_address_db_record` | دالة |
| `بارسيدمارك_وتيلس_جلب_يب_ادريس_كاونتري` | `parsedmarc.utils.get_ip_address_country` | دالة |
| `بارسيدمارك_وتيلس_جلب_يب_ادريس_معلومات` | `parsedmarc.utils.get_ip_address_info` | دالة |
| `بارسيدمارك_وتيلس_حمّل_اعكس_دنس_طبّق` | `parsedmarc.utils.load_reverse_dns_map` | دالة |
| `بارسيدمارك_وتيلس_حمّل_بسل_وفيريديس` | `parsedmarc.utils.load_psl_overrides` | دالة |
| `بارسيدمارك_وتيلس_حمّل_يب_دب` | `parsedmarc.utils.load_ip_db` | دالة |
| `بارسيدمارك_وتيلس_دونلود_خطأ` | `parsedmarc.utils.DownloadError` | دالة |
| `بارسيدمارك_وتيلس_ديكود_أساس_64` | `parsedmarc.utils.decode_base64` | دالة |
| `بارسيدمارك_وتيلس_ريداكت_ورل_كريدينتيالس` | `parsedmarc.utils.redact_url_credentials` | دالة |
| `بارسيدمارك_وتيلس_سانيتيز_فور_سجل` | `parsedmarc.utils.sanitize_for_log` | دالة |
| `بارسيدمارك_وتيلس_كونفيجور_يبينفو_ابي` | `parsedmarc.utils.configure_ipinfo_api` | دالة |
| `بارسيدمارك_وتيلس_كونفيرت_اوتلوك_مسج` | `parsedmarc.utils.convert_outlook_msg` | دالة |
| `بارسيدمارك_وتيلس_كويري_دنس` | `parsedmarc.utils.query_dns` | دالة |
| `بارسيدمارك_وتيلس_هل_اوتلوك_مسج` | `parsedmarc.utils.is_outlook_msg` | دالة |
| `بارسيدمارك_وتيلس_هل_مبوكس` | `parsedmarc.utils.is_mbox` | دالة |
| `بارسيدمارك_وتيلس_هومان_تيميستامب_إلى_تاريخ_ووقت` | `parsedmarc.utils.human_timestamp_to_datetime` | دالة |
| `بارسيدمارك_وتيلس_هومان_تيميستامب_إلى_ونيكس_تيميستامب` | `parsedmarc.utils.human_timestamp_to_unix_timestamp` | دالة |
| `بارسيدمارك_وتيلس_يميل_بارسير_خطأ` | `parsedmarc.utils.EmailParserError` | دالة |
| `بارسيدمارك_وتيلس_ينفاليد_I_بينفو_API_مفتاح` | `parsedmarc.utils.InvalidIPinfoAPIKey` | دالة |
| `بارسيدمارك_ويبهوك_ويبهوك_كلينت` | `parsedmarc.webhook.WebhookClient` | دالة |
| `بارسيدمارك_ويبهوك_ويبهوك_كلينت_أغلق` | `parsedmarc.webhook.WebhookClient.close` | دالة |
| `بارسيدمارك_ويبهوك_ويبهوك_كلينت_ساف_اجريجات_ريبورت_إلى_ويبهوك` | `parsedmarc.webhook.WebhookClient.save_aggregate_report_to_webhook` | دالة |
| `بارسيدمارك_ويبهوك_ويبهوك_كلينت_ساف_سمتب_تلس_ريبورت_إلى_ويبهوك` | `parsedmarc.webhook.WebhookClient.save_smtp_tls_report_to_webhook` | دالة |
| `بارسيدمارك_ويبهوك_ويبهوك_كلينت_ساف_فورينسيك_ريبورت_إلى_ويبهوك` | `parsedmarc.webhook.WebhookClient.save_forensic_report_to_webhook` | دالة |
| `بارسيدمارك_ويبهوك_ويبهوك_كلينت_ساف_فيلور_ريبورت_إلى_ويبهوك` | `parsedmarc.webhook.WebhookClient.save_failure_report_to_webhook` | دالة |
| `بارسيدمارك_يكستراكت_ريبورت` | `parsedmarc.extract_report` | دالة |
| `بارسيدمارك_يكستراكت_ريبورت_فروم_ملف_مسار` | `parsedmarc.extract_report_from_file_path` | دالة |
| `بارسيدمارك_يلاستيك_إنشاء_بيانات_ستريمس` | `parsedmarc.elastic.create_data_streams` | دالة |
| `بارسيدمارك_يلاستيك_إنشاء_ينديكسيس` | `parsedmarc.elastic.create_indexes` | دالة |
| `بارسيدمارك_يلاستيك_الريدي_سافيد` | `parsedmarc.elastic.AlreadySaved` | دالة |
| `بارسيدمارك_يلاستيك_ساف_اجريجات_ريبورت_إلى_يلاستيكسيرتش` | `parsedmarc.elastic.save_aggregate_report_to_elasticsearch` | دالة |
| `بارسيدمارك_يلاستيك_ساف_سمتب_تلس_ريبورت_إلى_يلاستيكسيرتش` | `parsedmarc.elastic.save_smtp_tls_report_to_elasticsearch` | دالة |
| `بارسيدمارك_يلاستيك_ساف_فيلور_ريبورت_إلى_يلاستيكسيرتش` | `parsedmarc.elastic.save_failure_report_to_elasticsearch` | دالة |
| `بارسيدمارك_يلاستيك_ضبط_هوستس` | `parsedmarc.elastic.set_hosts` | دالة |
| `بارسيدمارك_يلاستيك_ميجرات_ينديكسيس` | `parsedmarc.elastic.migrate_indexes` | دالة |
| `بارسيدمارك_يلاستيك_يلاستيكسيرتش_خطأ` | `parsedmarc.elastic.ElasticsearchError` | دالة |
| `بارسيدمارك_يميل_ريسولتس` | `parsedmarc.email_results` | دالة |
| `بارسيدمارك_يميل_ريسولتس_فيا_مسجراف` | `parsedmarc.email_results_via_msgraph` | دالة |
| `بارسيدمارك_ينفاليد_DMARC_ريبورت` | `parsedmarc.InvalidDMARCReport` | دالة |
| `بارسيدمارك_ينفاليد_اجريجات_ريبورت` | `parsedmarc.InvalidAggregateReport` | دالة |
| `بارسيدمارك_ينفاليد_سمتبتلس_ريبورت` | `parsedmarc.InvalidSMTPTLSReport` | دالة |
| `بارسيدمارك_ينفاليد_فيلور_ريبورت` | `parsedmarc.InvalidFailureReport` | دالة |
| `بارسيدمارك_MAGIC_GZIP` | `parsedmarc.MAGIC_GZIP` | ثابت |
| `بارسيدمارك_MAGIC_JSON` | `parsedmarc.MAGIC_JSON` | ثابت |
| `بارسيدمارك_MAGIC_XML` | `parsedmarc.MAGIC_XML` | ثابت |
| `بارسيدمارك_MAGIC_XML_TAG` | `parsedmarc.MAGIC_XML_TAG` | ثابت |
| `بارسيدمارك_MAGIC_ZIP` | `parsedmarc.MAGIC_ZIP` | ثابت |
| `بارسيدمارك_MAX_PARSE_محاولات` | `parsedmarc.MAX_PARSE_ATTEMPTS` | ثابت |
| `بارسيدمارك_MAX_XML_DEPTH` | `parsedmarc.MAX_XML_DEPTH` | ثابت |
| `بارسيدمارك_MAX_XML_NODES` | `parsedmarc.MAX_XML_NODES` | ثابت |
| `بارسيدمارك_MAX_XML_TAG_طول` | `parsedmarc.MAX_XML_TAG_LENGTH` | ثابت |
| `بارسيدمارك_MAX_اعكس_DNS_ثوانٍ_PER_ريبورت` | `parsedmarc.MAX_REVERSE_DNS_SECONDS_PER_REPORT` | ثابت |
| `بارسيدمارك_MAX_ديكومبريسيد_ريبورت_SIZE` | `parsedmarc.MAX_DECOMPRESSED_REPORT_SIZE` | ثابت |
| `بارسيدمارك_MAX_ريبورت_SPAN_DAYS` | `parsedmarc.MAX_REPORT_SPAN_DAYS` | ثابت |
| `بارسيدمارك_MAX_ريبورت_فوتور_DAYS` | `parsedmarc.MAX_REPORT_FUTURE_DAYS` | ثابت |
| `بارسيدمارك_MAX_فيليد_اعكس_DNS_ثوانٍ_PER_ريبورت` | `parsedmarc.MAX_FAILED_REVERSE_DNS_SECONDS_PER_REPORT` | ثابت |
| `بارسيدمارك_MAX_ميساج_COUNT` | `parsedmarc.MAX_MESSAGE_COUNT` | ثابت |
| `بارسيدمارك_MAX_نورماليزيد_ريكوردس` | `parsedmarc.MAX_NORMALIZED_RECORDS` | ثابت |
| `بارسيدمارك_RFC_9990_ناميسباك` | `parsedmarc.RFC_9990_NAMESPACE` | ثابت |
| `بارسيدمارك_SLOW_اعكس_DNS_ثوانٍ` | `parsedmarc.SLOW_REVERSE_DNS_SECONDS` | ثابت |
| `بارسيدمارك_إعداد_افتراضي_DNS_MAX_ريتريس` | `parsedmarc.config.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `بارسيدمارك_إعداد_افتراضي_DNS_مهلة` | `parsedmarc.config.DEFAULT_DNS_TIMEOUT` | ثابت |
| `بارسيدمارك_افتراضي_DNS_MAX_ريتريس` | `parsedmarc.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `بارسيدمارك_افتراضي_DNS_مهلة` | `parsedmarc.DEFAULT_DNS_TIMEOUT` | ثابت |
| `بارسيدمارك_باراليل_TYPE_تشيكينج` | `parsedmarc.parallel.TYPE_CHECKING` | ثابت |
| `بارسيدمارك_بوستجريس_TYPE_تشيكينج` | `parsedmarc.postgres.TYPE_CHECKING` | ثابت |
| `بارسيدمارك_بوستجريس_افتراضي_SSL_MODE` | `parsedmarc.postgres.DEFAULT_SSL_MODE` | ثابت |
| `بارسيدمارك_سبلونك_USER_AGENT` | `parsedmarc.splunk.USER_AGENT` | ثابت |
| `بارسيدمارك_كلي_CERT_NONE` | `parsedmarc.cli.CERT_NONE` | ثابت |
| `بارسيدمارك_كلي_TYPE_تشيكينج` | `parsedmarc.cli.TYPE_CHECKING` | ثابت |
| `بارسيدمارك_كلي_افتراضي_DNS_MAX_ريتريس` | `parsedmarc.cli.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `بارسيدمارك_كلي_افتراضي_DNS_مهلة` | `parsedmarc.cli.DEFAULT_DNS_TIMEOUT` | ثابت |
| `بارسيدمارك_كونستانتس_MAX_XML_DEPTH` | `parsedmarc.constants.MAX_XML_DEPTH` | ثابت |
| `بارسيدمارك_كونستانتس_MAX_XML_NODES` | `parsedmarc.constants.MAX_XML_NODES` | ثابت |
| `بارسيدمارك_كونستانتس_MAX_XML_TAG_طول` | `parsedmarc.constants.MAX_XML_TAG_LENGTH` | ثابت |
| `بارسيدمارك_كونستانتس_MAX_اعكس_DNS_ثوانٍ_PER_ريبورت` | `parsedmarc.constants.MAX_REVERSE_DNS_SECONDS_PER_REPORT` | ثابت |
| `بارسيدمارك_كونستانتس_MAX_ريبورت_SPAN_DAYS` | `parsedmarc.constants.MAX_REPORT_SPAN_DAYS` | ثابت |
| `بارسيدمارك_كونستانتس_MAX_ريبورت_فوتور_DAYS` | `parsedmarc.constants.MAX_REPORT_FUTURE_DAYS` | ثابت |
| `بارسيدمارك_كونستانتس_MAX_فيليد_اعكس_DNS_ثوانٍ_PER_ريبورت` | `parsedmarc.constants.MAX_FAILED_REVERSE_DNS_SECONDS_PER_REPORT` | ثابت |
| `بارسيدمارك_كونستانتس_MAX_ميساج_COUNT` | `parsedmarc.constants.MAX_MESSAGE_COUNT` | ثابت |
| `بارسيدمارك_كونستانتس_MAX_نورماليزيد_ريكوردس` | `parsedmarc.constants.MAX_NORMALIZED_RECORDS` | ثابت |
| `بارسيدمارك_كونستانتس_MAX_ينديكسيس_PER_ريبورت` | `parsedmarc.constants.MAX_INDEXES_PER_REPORT` | ثابت |
| `بارسيدمارك_كونستانتس_SLOW_اعكس_DNS_ثوانٍ` | `parsedmarc.constants.SLOW_REVERSE_DNS_SECONDS` | ثابت |
| `بارسيدمارك_كونستانتس_USER_AGENT` | `parsedmarc.constants.USER_AGENT` | ثابت |
| `بارسيدمارك_كونستانتس_افتراضي_DNS_MAX_ريتريس` | `parsedmarc.constants.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `بارسيدمارك_كونستانتس_افتراضي_DNS_مهلة` | `parsedmarc.constants.DEFAULT_DNS_TIMEOUT` | ثابت |
| `بارسيدمارك_لوكي_PUSH_PATH` | `parsedmarc.loki.PUSH_PATH` | ثابت |
| `بارسيدمارك_لوكي_USER_AGENT` | `parsedmarc.loki.USER_AGENT` | ثابت |
| `بارسيدمارك_محاولات_FILE_فيرسيون` | `parsedmarc.attempts.FILE_VERSION` | ثابت |
| `بارسيدمارك_محاولات_MAX_PARSE_محاولات` | `parsedmarc.attempts.MAX_PARSE_ATTEMPTS` | ثابت |
| `بارسيدمارك_ميل_TYPE_تشيكينج` | `parsedmarc.mail.TYPE_CHECKING` | ثابت |
| `بارسيدمارك_وبينسيرتش_MAX_ينديكسيس_PER_ريبورت` | `parsedmarc.opensearch.MAX_INDEXES_PER_REPORT` | ثابت |
| `بارسيدمارك_وتيلس_MAX_تيميستامب_طول` | `parsedmarc.utils.MAX_TIMESTAMP_LENGTH` | ثابت |
| `بارسيدمارك_وتيلس_TYPE_تشيكينج` | `parsedmarc.utils.TYPE_CHECKING` | ثابت |
| `بارسيدمارك_وتيلس_USER_AGENT` | `parsedmarc.utils.USER_AGENT` | ثابت |
| `بارسيدمارك_وتيلس_افتراضي_DNS_MAX_ريتريس` | `parsedmarc.utils.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `بارسيدمارك_وتيلس_افتراضي_DNS_مهلة` | `parsedmarc.utils.DEFAULT_DNS_TIMEOUT` | ثابت |
| `بارسيدمارك_ويبهوك_USER_AGENT` | `parsedmarc.webhook.USER_AGENT` | ثابت |
| `بارسيدمارك_يلاستيك_MAX_ينديكسيس_PER_ريبورت` | `parsedmarc.elastic.MAX_INDEXES_PER_REPORT` | ثابت |
| `بارسيدمارك_يلاستيك_TYPE_تشيكينج` | `parsedmarc.elastic.TYPE_CHECKING` | ثابت |
