Last updated: 2026-12-04

# مكتبة curies للغة APL

مكتبة curies للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `curies`.

## التثبيت

```
عمار مكتبة تحميل curies
```

أو من داخل مشروعك:

```apl
استورد curies
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `curies`، فلازم تكون متسطبة:

```
pip install curies
```

## الكلمات اللي بتضيفها

**274 عنصراً عربياً** (الدوال: 253، الثوابت: 21).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كوريس_ابي_CURIE_بريفيكس_ستاندارديزاتيون_خطأ` | `curies.api.CURIEPrefixStandardizationError` | دالة |
| `كوريس_ابي_CURIE_ستاندارديزاتيون_خطأ` | `curies.api.CURIEStandardizationError` | دالة |
| `كوريس_ابي_URI_بريفيكس_ستاندارديزاتيون_خطأ` | `curies.api.URIPrefixStandardizationError` | دالة |
| `كوريس_ابي_URI_ستاندارديزاتيون_خطأ` | `curies.api.URIStandardizationError` | دالة |
| `كوريس_ابي_اكتب_تسف` | `curies.api.write_tsv` | دالة |
| `كوريس_ابي_اكتب_جسونلد_كونتيكست` | `curies.api.write_jsonld_context` | دالة |
| `كوريس_ابي_اكتب_شاكل` | `curies.api.write_shacl` | دالة |
| `كوريس_ابي_اكتب_يكستينديد_بريفيكس_طبّق` | `curies.api.write_extended_prefix_map` | دالة |
| `كوريس_ابي_بريفيكس` | `curies.api.Prefix` | دالة |
| `كوريس_ابي_بريفيكس_ستاندارديزاتيون_خطأ` | `curies.api.PrefixStandardizationError` | دالة |
| `كوريس_ابي_بريفيكس_طبّق` | `curies.api.PrefixMap` | دالة |
| `كوريس_ابي_بريفيكس_فاليدات` | `curies.api.Prefix.validate` | دالة |
| `كوريس_ابي_تري` | `curies.api.Trie` | دالة |
| `كوريس_ابي_تري_بارس_وري` | `curies.api.Trie.parse_uri` | دالة |
| `كوريس_ابي_تري_نود` | `curies.api.TrieNode` | دالة |
| `كوريس_ابي_جلب_جسونلد_كونتيكست` | `curies.api.get_jsonld_context` | دالة |
| `كوريس_ابي_حمّل_بريفيكس_طبّق` | `curies.api.load_prefix_map` | دالة |
| `كوريس_ابي_حمّل_جسونلد_كونتيكست` | `curies.api.load_jsonld_context` | دالة |
| `كوريس_ابي_حمّل_شاكل` | `curies.api.load_shacl` | دالة |
| `كوريس_ابي_حمّل_يكستينديد_بريفيكس_طبّق` | `curies.api.load_extended_prefix_map` | دالة |
| `كوريس_ابي_دوبليكات_URI_بريفيكسيس` | `curies.api.DuplicateURIPrefixes` | دالة |
| `كوريس_ابي_دوبليكات_بريفيكسيس` | `curies.api.DuplicatePrefixes` | دالة |
| `كوريس_ابي_دوبليكات_سوماري` | `curies.api.DuplicateSummary` | دالة |
| `كوريس_ابي_دوبليكات_قيمة_خطأ` | `curies.api.DuplicateValueError` | دالة |
| `كوريس_ابي_روت_موديل_قائمة_ريكورد` | `curies.api.RootModel[list[Record]]` | دالة |
| `كوريس_ابي_روت_موديل_قاموس_بريفيكس_نوع_كو_نص` | `curies.api.RootModel[dict[+PrefixType_co, str]]` | دالة |
| `كوريس_ابي_ريفيرينك` | `curies.api.Reference` | دالة |
| `كوريس_ابي_ريفيرينك_صف` | `curies.api.ReferenceTuple` | دالة |
| `كوريس_ابي_ريفيرينك_صف_إلى_بيدانتيك` | `curies.api.ReferenceTuple.to_pydantic` | دالة |
| `كوريس_ابي_ريفيرينك_صف_فروم_كوري` | `curies.api.ReferenceTuple.from_curie` | دالة |
| `كوريس_ابي_ريفيرينك_فروم_ريفيرينك` | `curies.api.Reference.from_reference` | دالة |
| `كوريس_ابي_ريفيرينك_فروم_كوري` | `curies.api.Reference.from_curie` | دالة |
| `كوريس_ابي_ريفيرينك_ويث_اسم` | `curies.api.Reference.with_name` | دالة |
| `كوريس_ابي_ريفيرينك_ويثاوت_اسم` | `curies.api.Reference.without_name` | دالة |
| `كوريس_ابي_ريكورد` | `curies.api.Record` | دالة |
| `كوريس_ابي_ريكورد_بريفيكس_نوت_ين_سينونيمس` | `curies.api.Record.prefix_not_in_synonyms` | دالة |
| `كوريس_ابي_ريكورد_وري_بريفيكس_نوت_ين_سينونيمس` | `curies.api.Record.uri_prefix_not_in_synonyms` | دالة |
| `كوريس_ابي_ريكوردس` | `curies.api.Records` | دالة |
| `كوريس_ابي_ستاندارديزاتيون_خطأ` | `curies.api.StandardizationError` | دالة |
| `كوريس_ابي_سلسلة` | `curies.api.chain` | دالة |
| `كوريس_ابي_كومبريسيون_خطأ` | `curies.api.CompressionError` | دالة |
| `كوريس_ابي_كونفيرتير` | `curies.api.Converter` | دالة |
| `كوريس_ابي_كونفيرتير_أضف_بريفيكس` | `curies.api.Converter.add_prefix` | دالة |
| `كوريس_ابي_كونفيرتير_أضف_بريفيكس_سينونيم` | `curies.api.Converter.add_prefix_synonym` | دالة |
| `كوريس_ابي_كونفيرتير_أضف_ريكورد` | `curies.api.Converter.add_record` | دالة |
| `كوريس_ابي_كونفيرتير_أضف_وري_بريفيكس_سينونيم` | `curies.api.Converter.add_uri_prefix_synonym` | دالة |
| `كوريس_ابي_كونفيرتير_بارس` | `curies.api.Converter.parse` | دالة |
| `كوريس_ابي_كونفيرتير_بارس_كوري` | `curies.api.Converter.parse_curie` | دالة |
| `كوريس_ابي_كونفيرتير_بارس_وري` | `curies.api.Converter.parse_uri` | دالة |
| `كوريس_ابي_كونفيرتير_بد_ستاندارديز_بريفيكس` | `curies.api.Converter.pd_standardize_prefix` | دالة |
| `كوريس_ابي_كونفيرتير_بد_ستاندارديز_كوري` | `curies.api.Converter.pd_standardize_curie` | دالة |
| `كوريس_ابي_كونفيرتير_بد_ستاندارديز_وري` | `curies.api.Converter.pd_standardize_uri` | دالة |
| `كوريس_ابي_كونفيرتير_بد_كومبريس` | `curies.api.Converter.pd_compress` | دالة |
| `كوريس_ابي_كونفيرتير_بد_يكسباند` | `curies.api.Converter.pd_expand` | دالة |
| `كوريس_ابي_كونفيرتير_بيند_ردفليب` | `curies.api.Converter.bind_rdflib` | دالة |
| `كوريس_ابي_كونفيرتير_جلب_بريفيكسيس` | `curies.api.Converter.get_prefixes` | دالة |
| `كوريس_ابي_كونفيرتير_جلب_ريكورد` | `curies.api.Converter.get_record` | دالة |
| `كوريس_ابي_كونفيرتير_جلب_ريكورد_حسب_وري_بريفيكس` | `curies.api.Converter.get_record_by_uri_prefix` | دالة |
| `كوريس_ابي_كونفيرتير_جلب_سوبكونفيرتير` | `curies.api.Converter.get_subconverter` | دالة |
| `كوريس_ابي_كونفيرتير_جلب_وري_بريفيكسيس` | `curies.api.Converter.get_uri_prefixes` | دالة |
| `كوريس_ابي_كونفيرتير_ستاندارديز_بريفيكس` | `curies.api.Converter.standardize_prefix` | دالة |
| `كوريس_ابي_كونفيرتير_ستاندارديز_ريفيرينك` | `curies.api.Converter.standardize_reference` | دالة |
| `كوريس_ابي_كونفيرتير_ستاندارديز_كوري` | `curies.api.Converter.standardize_curie` | دالة |
| `كوريس_ابي_كونفيرتير_ستاندارديز_وري` | `curies.api.Converter.standardize_uri` | دالة |
| `كوريس_ابي_كونفيرتير_ستاندارديز_وري_بريفيكس` | `curies.api.Converter.standardize_uri_prefix` | دالة |
| `كوريس_ابي_كونفيرتير_ستاندارديز_يدينتيفير` | `curies.api.Converter.standardize_identifier` | دالة |
| `كوريس_ابي_كونفيرتير_فروم_اعكس_بريفيكس_طبّق` | `curies.api.Converter.from_reverse_prefix_map` | دالة |
| `كوريس_ابي_كونفيرتير_فروم_بريفيكس_طبّق` | `curies.api.Converter.from_prefix_map` | دالة |
| `كوريس_ابي_كونفيرتير_فروم_بريوريتي_بريفيكس_طبّق` | `curies.api.Converter.from_priority_prefix_map` | دالة |
| `كوريس_ابي_كونفيرتير_فروم_جسونلد` | `curies.api.Converter.from_jsonld` | دالة |
| `كوريس_ابي_كونفيرتير_فروم_جسونلد_جيثوب` | `curies.api.Converter.from_jsonld_github` | دالة |
| `كوريس_ابي_كونفيرتير_فروم_ردفليب` | `curies.api.Converter.from_rdflib` | دالة |
| `كوريس_ابي_كونفيرتير_فروم_شاكل` | `curies.api.Converter.from_shacl` | دالة |
| `كوريس_ابي_كونفيرتير_فروم_يكستينديد_بريفيكس_طبّق` | `curies.api.Converter.from_extended_prefix_map` | دالة |
| `كوريس_ابي_كونفيرتير_فورمات_كوري` | `curies.api.Converter.format_curie` | دالة |
| `كوريس_ابي_كونفيرتير_كومبريس` | `curies.api.Converter.compress` | دالة |
| `كوريس_ابي_كونفيرتير_كومبريس_صارم` | `curies.api.Converter.compress_strict` | دالة |
| `كوريس_ابي_كونفيرتير_كومبريس_ور_ستاندارديز` | `curies.api.Converter.compress_or_standardize` | دالة |
| `كوريس_ابي_كونفيرتير_ملف_كومبريس` | `curies.api.Converter.file_compress` | دالة |
| `كوريس_ابي_كونفيرتير_ملف_يكسباند` | `curies.api.Converter.file_expand` | دالة |
| `كوريس_ابي_كونفيرتير_هاش_تريبل` | `curies.api.Converter.hash_triple` | دالة |
| `كوريس_ابي_كونفيرتير_هل_كوري` | `curies.api.Converter.is_curie` | دالة |
| `كوريس_ابي_كونفيرتير_هل_وري` | `curies.api.Converter.is_uri` | دالة |
| `كوريس_ابي_كونفيرتير_يكسباند` | `curies.api.Converter.expand` | دالة |
| `كوريس_ابي_كونفيرتير_يكسباند_ردفليب` | `curies.api.Converter.expand_rdflib` | دالة |
| `كوريس_ابي_كونفيرتير_يكسباند_ريفيرينك` | `curies.api.Converter.expand_reference` | دالة |
| `كوريس_ابي_كونفيرتير_يكسباند_زوج` | `curies.api.Converter.expand_pair` | دالة |
| `كوريس_ابي_كونفيرتير_يكسباند_زوج_كل` | `curies.api.Converter.expand_pair_all` | دالة |
| `كوريس_ابي_كونفيرتير_يكسباند_صارم` | `curies.api.Converter.expand_strict` | دالة |
| `كوريس_ابي_كونفيرتير_يكسباند_كل` | `curies.api.Converter.expand_all` | دالة |
| `كوريس_ابي_كونفيرتير_يكسباند_ور_ستاندارديز` | `curies.api.Converter.expand_or_standardize` | دالة |
| `كوريس_ابي_كونفيرتير_يملك_بريفيكس` | `curies.api.Converter.has_prefix` | دالة |
| `كوريس_ابي_كونفيرسيون_خطأ` | `curies.api.ConversionError` | دالة |
| `كوريس_ابي_مالفورميد_يدينتيفير_خطأ` | `curies.api.MalformedIdentifierError` | دالة |
| `كوريس_ابي_نامابل_ريفيرينك` | `curies.api.NamableReference` | دالة |
| `كوريس_ابي_نامابل_ريفيرينك_فروم_ريفيرينك` | `curies.api.NamableReference.from_reference` | دالة |
| `كوريس_ابي_نامابل_ريفيرينك_فروم_كوري` | `curies.api.NamableReference.from_curie` | دالة |
| `كوريس_ابي_نامابل_ريفيرينك_ويث_اسم` | `curies.api.NamableReference.with_name` | دالة |
| `كوريس_ابي_نامابل_ريفيرينك_ويثاوت_اسم` | `curies.api.NamableReference.without_name` | دالة |
| `كوريس_ابي_ناميد_ريفيرينك` | `curies.api.NamedReference` | دالة |
| `كوريس_ابي_ناميد_ريفيرينك_فروم_ريفيرينك` | `curies.api.NamedReference.from_reference` | دالة |
| `كوريس_ابي_ناميد_ريفيرينك_فروم_كوري` | `curies.api.NamedReference.from_curie` | دالة |
| `كوريس_ابي_ناميد_ريفيرينك_ويث_اسم` | `curies.api.NamedReference.with_name` | دالة |
| `كوريس_ابي_وبجراد_بريفيكس_طبّق` | `curies.api.upgrade_prefix_map` | دالة |
| `كوريس_ابي_يدينتيفير_ستاندارديزاتيون_خطأ` | `curies.api.IdentifierStandardizationError` | دالة |
| `كوريس_ابي_يكسبانسيون_خطأ` | `curies.api.ExpansionError` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_بلوكليستس` | `curies.preprocessing.PreprocessingBlocklists` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_بلوكليستس_نص_هل_بلوكيد` | `curies.preprocessing.PreprocessingBlocklists.str_is_blocked` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_بلوكليستس_نص_هل_بلوكيد_فول` | `curies.preprocessing.PreprocessingBlocklists.str_is_blocked_full` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_بلوكليستس_نص_يملك_بلوكيد_بريفيكس` | `curies.preprocessing.PreprocessingBlocklists.str_has_blocked_prefix` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_بلوكليستس_نص_يملك_بلوكيد_سوفيكس` | `curies.preprocessing.PreprocessingBlocklists.str_has_blocked_suffix` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_روليس` | `curies.preprocessing.PreprocessingRules` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_روليس_ريماب_بريفيكس` | `curies.preprocessing.PreprocessingRules.remap_prefix` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_روليس_ريماب_فول` | `curies.preprocessing.PreprocessingRules.remap_full` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_روليس_لينت_ملف` | `curies.preprocessing.PreprocessingRules.lint_file` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_روليس_نص_هل_بلوكيد` | `curies.preprocessing.PreprocessingRules.str_is_blocked` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_ريوريتيس` | `curies.preprocessing.PreprocessingRewrites` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_ريوريتيس_ريماب_بريفيكس` | `curies.preprocessing.PreprocessingRewrites.remap_prefix` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_ريوريتيس_ريماب_فول` | `curies.preprocessing.PreprocessingRewrites.remap_full` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_كونفيرتير` | `curies.preprocessing.PreprocessingConverter` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_كونفيرتير_بارس` | `curies.preprocessing.PreprocessingConverter.parse` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_كونفيرتير_بارس_كوري` | `curies.preprocessing.PreprocessingConverter.parse_curie` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_كونفيرتير_بارس_وري` | `curies.preprocessing.PreprocessingConverter.parse_uri` | دالة |
| `كوريس_بريبروسيسينج_بريبروسيسينج_كونفيرتير_فروم_كونفيرتير` | `curies.preprocessing.PreprocessingConverter.from_converter` | دالة |
| `كوريس_بريبروسيسينج_بلوكليست_خطأ` | `curies.preprocessing.BlocklistError` | دالة |
| `كوريس_بريبروسيسينج_بوستبروسيسينج_ريوريتيس` | `curies.preprocessing.PostprocessingRewrites` | دالة |
| `كوريس_تريبليس_فيلتيرس_استثناء_بريفيكسيس_بوث` | `curies.triples.filters.exclude_prefixes_both` | دالة |
| `كوريس_تريبليس_فيلتيرس_استثناء_تريبليس` | `curies.triples.filters.exclude_triples` | دالة |
| `كوريس_تريبليس_فيلتيرس_استثناء_ريفيرينسيس_بوث` | `curies.triples.filters.exclude_references_both` | دالة |
| `كوريس_تريبليس_فيلتيرس_استثناء_سام_بريفيكسيس` | `curies.triples.filters.exclude_same_prefixes` | دالة |
| `كوريس_تريبليس_فيلتيرس_استثناء_سوبجيكت_بريفيكسيس` | `curies.triples.filters.exclude_subject_prefixes` | دالة |
| `كوريس_تريبليس_فيلتيرس_استثناء_وبجيكت_بريفيكسيس` | `curies.triples.filters.exclude_object_prefixes` | دالة |
| `كوريس_تريبليس_فيلتيرس_كيب_بريديكاتيس` | `curies.triples.filters.keep_predicates` | دالة |
| `كوريس_تريبليس_فيلتيرس_كيب_بريفيكسيس_بوث` | `curies.triples.filters.keep_prefixes_both` | دالة |
| `كوريس_تريبليس_فيلتيرس_كيب_بريفيكسيس_يثير` | `curies.triples.filters.keep_prefixes_either` | دالة |
| `كوريس_تريبليس_فيلتيرس_كيب_تريبليس_حسب_هاش` | `curies.triples.filters.keep_triples_by_hash` | دالة |
| `كوريس_تريبليس_فيلتيرس_كيب_ريفيرينسيس_بوث` | `curies.triples.filters.keep_references_both` | دالة |
| `كوريس_تريبليس_فيلتيرس_كيب_ريفيرينسيس_يثير` | `curies.triples.filters.keep_references_either` | دالة |
| `كوريس_تريبليس_فيلتيرس_كيب_سوبجيكت_بريفيكسيس` | `curies.triples.filters.keep_subject_prefixes` | دالة |
| `كوريس_تريبليس_فيلتيرس_كيب_وبجيكت_بريفيكسيس` | `curies.triples.filters.keep_object_prefixes` | دالة |
| `كوريس_تريبليس_موديل_تريبل` | `curies.triples.model.Triple` | دالة |
| `كوريس_تريبليس_موديل_تريبل_اس_نص_تريبل` | `curies.triples.model.Triple.as_str_triple` | دالة |
| `كوريس_تريبليس_موديل_تريبل_اس_وري_تريبل` | `curies.triples.model.Triple.as_uri_triple` | دالة |
| `كوريس_تريبليس_موديل_تريبل_فروم_كوريس` | `curies.triples.model.Triple.from_curies` | دالة |
| `كوريس_تريبليس_موديل_تريبل_فروم_وريس` | `curies.triples.model.Triple.from_uris` | دالة |
| `كوريس_تريبليس_موديل_نص_تريبل` | `curies.triples.model.StrTriple` | دالة |
| `كوريس_تريبليس_هاش_وتيلس_هاش_تريبل` | `curies.triples.hash_utils.hash_triple` | دالة |
| `كوريس_تريبليس_هاش_وتيلس_ينكود_كوري_تريبل` | `curies.triples.hash_utils.encode_curie_triple` | دالة |
| `كوريس_تريبليس_هاش_وتيلس_ينكود_وري_تريبل` | `curies.triples.hash_utils.encode_uri_triple` | دالة |
| `كوريس_تريبليس_وبس_استثناء_بريفيكس_ستراتيفيد_كثير_إلى_كثير` | `curies.triples.ops.exclude_prefix_stratified_many_to_many` | دالة |
| `كوريس_تريبليس_وبس_جلب_بريفيكس_زوج_ستراتيفيد_ينديكسيس` | `curies.triples.ops.get_prefix_pair_stratified_indexes` | دالة |
| `كوريس_تريبليس_وبس_جلب_بريفيكس_ستراتيفيد_كثير_إلى_كثير` | `curies.triples.ops.get_prefix_stratified_many_to_many` | دالة |
| `كوريس_تريبليس_وبس_جلب_ريفيرينك_ينديكسيس` | `curies.triples.ops.get_reference_indexes` | دالة |
| `كوريس_تريبليس_وبس_جلب_واحد_إلى_كثير` | `curies.triples.ops.get_one_to_many` | دالة |
| `كوريس_تريبليس_وبس_فليب_بريفيكس_زوج_ستراتيفيد_فهرس` | `curies.triples.ops.flip_prefix_pair_stratified_index` | دالة |
| `كوريس_تريبليس_يو_اقرأ_تريبليس` | `curies.triples.io.read_triples` | دالة |
| `كوريس_تريبليس_يو_اكتب_تريبليس` | `curies.triples.io.write_triples` | دالة |
| `كوريس_داتاباس_SA_ريفيرينك_قائمة_نوع_مزخرف` | `curies.database.SAReferenceListTypeDecorator` | دالة |
| `كوريس_داتاباس_SA_ريفيرينك_قائمة_نوع_مزخرف_بروسيس_بيند_بارام` | `curies.database.SAReferenceListTypeDecorator.process_bind_param` | دالة |
| `كوريس_داتاباس_SA_ريفيرينك_قائمة_نوع_مزخرف_بروسيس_نتيجة_قيمة` | `curies.database.SAReferenceListTypeDecorator.process_result_value` | دالة |
| `كوريس_داتاباس_SA_ريفيرينك_نوع_مزخرف` | `curies.database.SAReferenceTypeDecorator` | دالة |
| `كوريس_داتاباس_SA_ريفيرينك_نوع_مزخرف_بروسيس_بيند_بارام` | `curies.database.SAReferenceTypeDecorator.process_bind_param` | دالة |
| `كوريس_داتاباس_SA_ريفيرينك_نوع_مزخرف_بروسيس_نتيجة_قيمة` | `curies.database.SAReferenceTypeDecorator.process_result_value` | دالة |
| `كوريس_داتاباس_جلب_ريفيرينك_سا_كولومن` | `curies.database.get_reference_sa_column` | دالة |
| `كوريس_داتاباس_جلب_ريفيرينك_سا_كومبوسيت` | `curies.database.get_reference_sa_composite` | دالة |
| `كوريس_داتاباس_جلب_ريفيرينك_قائمة_سا_كولومن` | `curies.database.get_reference_list_sa_column` | دالة |
| `كوريس_داتافرام_جلب_دف_بريفيكسيس_فهرس` | `curies.dataframe.get_df_prefixes_index` | دالة |
| `كوريس_داتافرام_جلب_دف_فريد_بريفيكسيس` | `curies.dataframe.get_df_unique_prefixes` | دالة |
| `كوريس_داتافرام_جلب_دف_كوريس_فهرس` | `curies.dataframe.get_df_curies_index` | دالة |
| `كوريس_داتافرام_جلب_صفّي_دف_حسب_بريفيكسيس_فهرس` | `curies.dataframe.get_filter_df_by_prefixes_index` | دالة |
| `كوريس_داتافرام_جلب_صفّي_دف_حسب_كوريس_فهرس` | `curies.dataframe.get_filter_df_by_curies_index` | دالة |
| `كوريس_داتافرام_صفّي_دف_حسب_بريفيكسيس` | `curies.dataframe.filter_df_by_prefixes` | دالة |
| `كوريس_داتافرام_صفّي_دف_حسب_كوريس` | `curies.dataframe.filter_df_by_curies` | دالة |
| `كوريس_ديسكوفيري_جلب_وريس_فروم_ردف` | `curies.discovery.get_uris_from_rdf` | دالة |
| `كوريس_ديسكوفيري_ديسكوفير` | `curies.discovery.discover` | دالة |
| `كوريس_ديسكوفيري_ديسكوفير_فروم_ردف` | `curies.discovery.discover_from_rdf` | دالة |
| `كوريس_ريسولفير_سيرفيك_جلب_فاستابي_اب` | `curies.resolver_service.get_fastapi_app` | دالة |
| `كوريس_ريسولفير_سيرفيك_جلب_فاستابي_راوتير` | `curies.resolver_service.get_fastapi_router` | دالة |
| `كوريس_ريسولفير_سيرفيك_جلب_فلاسك_اب` | `curies.resolver_service.get_flask_app` | دالة |
| `كوريس_ريسولفير_سيرفيك_جلب_فلاسك_بلويبرينت` | `curies.resolver_service.get_flask_blueprint` | دالة |
| `كوريس_ريكونسيلياتيون_ترانسيتيف_خطأ` | `curies.reconciliation.TransitiveError` | دالة |
| `كوريس_ريكونسيلياتيون_دوبليكات_قيم` | `curies.reconciliation.DuplicateValues` | دالة |
| `كوريس_ريكونسيلياتيون_دوبليكات_مفاتيح` | `curies.reconciliation.DuplicateKeys` | دالة |
| `كوريس_ريكونسيلياتيون_دورة_ديتيكتيد` | `curies.reconciliation.CycleDetected` | دالة |
| `كوريس_ريكونسيلياتيون_ريماب_كوري_بريفيكسيس` | `curies.reconciliation.remap_curie_prefixes` | دالة |
| `كوريس_ريكونسيلياتيون_ريماب_وري_بريفيكسيس` | `curies.reconciliation.remap_uri_prefixes` | دالة |
| `كوريس_ريكونسيلياتيون_ريوير` | `curies.reconciliation.rewire` | دالة |
| `كوريس_ريكونسيلياتيون_ينكونسيستينت_مابينج` | `curies.reconciliation.InconsistentMapping` | دالة |
| `كوريس_ساورسيس_جلب_بريفيكسكومونس_كونفيرتير` | `curies.sources.get_prefixcommons_converter` | دالة |
| `كوريس_ساورسيس_جلب_بيوريجيستري_كونفيرتير` | `curies.sources.get_bioregistry_converter` | دالة |
| `كوريس_ساورسيس_جلب_جو_كونفيرتير` | `curies.sources.get_go_converter` | دالة |
| `كوريس_ساورسيس_جلب_مونارتش_كونفيرتير` | `curies.sources.get_monarch_converter` | دالة |
| `كوريس_ساورسيس_جلب_وبو_كونفيرتير` | `curies.sources.get_obo_converter` | دالة |
| `كوريس_سوبسيتينج_اتحاد` | `curies.subsetting.Union` | دالة |
| `كوريس_سوبسيتينج_اتحاد_فروم_ارجس` | `curies.subsetting.Union.from_args` | دالة |
| `كوريس_سوبسيتينج_تقاطع` | `curies.subsetting.Intersection` | دالة |
| `كوريس_سوبسيتينج_تقاطع_فروم_ارجس` | `curies.subsetting.Intersection.from_args` | دالة |
| `كوريس_سوبسيتينج_جراف_سوبسيتير` | `curies.subsetting.GraphSubsetter` | دالة |
| `كوريس_سوبسيتينج_جراف_سوبسيتير_جلب_ديسيندانتس` | `curies.subsetting.GraphSubsetter.get_descendants` | دالة |
| `كوريس_سوبسيتينج_ديسيندانتس` | `curies.subsetting.Descendants` | دالة |
| `كوريس_سوبسيتينج_ديسيندانتس_جلب_ساورك` | `curies.subsetting.Descendants.get_source` | دالة |
| `كوريس_سوبسيتينج_سوبسيتير` | `curies.subsetting.Subsetter` | دالة |
| `كوريس_سوبسيتينج_سوبسيتير_جلب_ديسيندانتس` | `curies.subsetting.Subsetter.get_descendants` | دالة |
| `كوريس_سوبسيتينج_سوبسيتير_كويري` | `curies.subsetting.Subsetter.query` | دالة |
| `كوريس_سوبسيتينج_فرق` | `curies.subsetting.Difference` | دالة |
| `كوريس_سوبسيتينج_يكسبريسيون` | `curies.subsetting.Expression` | دالة |
| `كوريس_فاليدات_ساورسيس_جلب_سبارقل_شاكل_بريفيكس_طبّق` | `curies.validate.sources.get_sparql_shacl_prefix_map` | دالة |
| `كوريس_فاليدات_ساورسيس_جلب_فيرتوسو_بريفيكس_طبّق` | `curies.validate.sources.get_virtuoso_prefix_map` | دالة |
| `كوريس_فاليدات_ساورسيس_جلب_لينكمل_بريفيكس_طبّق` | `curies.validate.sources.get_linkml_prefix_map` | دالة |
| `كوريس_فاليدات_ساورسيس_فاليدات_بريفيكس_طبّق` | `curies.validate.sources.validate_prefix_map` | دالة |
| `كوريس_فاليدات_ساورسيس_فاليدات_جسونلد` | `curies.validate.sources.validate_jsonld` | دالة |
| `كوريس_فاليدات_ساورسيس_فاليدات_فيرتوسو` | `curies.validate.sources.validate_virtuoso` | دالة |
| `كوريس_فاليدات_ساورسيس_فاليدات_كوارجس` | `curies.validate.sources.ValidateKwargs` | دالة |
| `كوريس_فاليدات_ساورسيس_فاليدات_لينكمل` | `curies.validate.sources.validate_linkml` | دالة |
| `كوريس_فاليدات_ساورسيس_فاليدات_مدة_حياة` | `curies.validate.sources.validate_ttl` | دالة |
| `كوريس_فاليدات_وتيلس_اسيرت_دياجنوستيكس_يكوال` | `curies.validate.utils.assert_diagnostics_equal` | دالة |
| `كوريس_فاليدات_وتيلس_برينت_دياجنوستيكس` | `curies.validate.utils.print_diagnostics` | دالة |
| `كوريس_فاليدات_وتيلس_تكرار_دياجنوستيكس` | `curies.validate.utils.iter_diagnostics` | دالة |
| `كوريس_فاليدات_وتيلس_جدولة_دياجنوستيكس` | `curies.validate.utils.tabulate_diagnostics` | دالة |
| `كوريس_فاليدات_وتيلس_دياجنوستيك` | `curies.validate.utils.Diagnostic` | دالة |
| `كوريس_فاليدات_وتيلس_فورمات_دياجنوستيكس` | `curies.validate.utils.format_diagnostics` | دالة |
| `كوريس_فاليدات_وتيلس_يكسبانسيون` | `curies.validate.utils.Expansion` | دالة |
| `كوريس_فاليدات_وتيلس_ينبوت` | `curies.validate.utils.Input` | دالة |
| `كوريس_فوكابولاري_بارس_حسب_داتاتيب` | `curies.vocabulary.parse_by_datatype` | دالة |
| `كوريس_فوكابولاري_بارس_كسد` | `curies.vocabulary.parse_xsd` | دالة |
| `كوريس_فيرسيون_جلب_جيت_هاش` | `curies.version.get_git_hash` | دالة |
| `كوريس_فيرسيون_جلب_فيرسيون` | `curies.version.get_version` | دالة |
| `كوريس_مابينج_سيرفيك_ابي_جلب_فاستابي_راوتير` | `curies.mapping_service.api.get_fastapi_router` | دالة |
| `كوريس_مابينج_سيرفيك_ابي_جلب_فاستابي_مابينج_اب` | `curies.mapping_service.api.get_fastapi_mapping_app` | دالة |
| `كوريس_مابينج_سيرفيك_ابي_جلب_فلاسك_مابينج_اب` | `curies.mapping_service.api.get_flask_mapping_app` | دالة |
| `كوريس_مابينج_سيرفيك_ابي_جلب_فلاسك_مابينج_بلويبرينت` | `curies.mapping_service.api.get_flask_mapping_blueprint` | دالة |
| `كوريس_مابينج_سيرفيك_ابي_مابينج_سيرفيك_جراف` | `curies.mapping_service.api.MappingServiceGraph` | دالة |
| `كوريس_مابينج_سيرفيك_ابي_مابينج_سيرفيك_جراف_تريبليس` | `curies.mapping_service.api.MappingServiceGraph.triples` | دالة |
| `كوريس_مابينج_سيرفيك_ردفليب_كوستوم_مابينج_سيرفيك_سبارقل_بروسيسور` | `curies.mapping_service.rdflib_custom.MappingServiceSPARQLProcessor` | دالة |
| `كوريس_مابينج_سيرفيك_ردفليب_كوستوم_مابينج_سيرفيك_سبارقل_بروسيسور_كويري` | `curies.mapping_service.rdflib_custom.MappingServiceSPARQLProcessor.query` | دالة |
| `كوريس_مابينج_سيرفيك_وتيلس_بارس_هيدير` | `curies.mapping_service.utils.parse_header` | دالة |
| `كوريس_مابينج_سيرفيك_وتيلس_جلب_سبارقل_ريكورد_سو_توبليس` | `curies.mapping_service.utils.get_sparql_record_so_tuples` | دالة |
| `كوريس_مابينج_سيرفيك_وتيلس_جلب_سبارقل_ريكوردس` | `curies.mapping_service.utils.get_sparql_records` | دالة |
| `كوريس_مابينج_سيرفيك_وتيلس_ريكوير_سيرفيك` | `curies.mapping_service.utils.require_service` | دالة |
| `كوريس_مابينج_سيرفيك_وتيلس_سبارقل_سيرفيك_افيلابل` | `curies.mapping_service.utils.sparql_service_available` | دالة |
| `كوريس_مابينج_سيرفيك_وتيلس_هاندل_جسون` | `curies.mapping_service.utils.handle_json` | دالة |
| `كوريس_مابينج_سيرفيك_وتيلس_هاندل_كسف` | `curies.mapping_service.utils.handle_csv` | دالة |
| `كوريس_مابينج_سيرفيك_وتيلس_هاندل_كسمل` | `curies.mapping_service.utils.handle_xml` | دالة |
| `كوريس_مابينج_سيرفيك_وتيلس_هاندل_هيدير` | `curies.mapping_service.utils.handle_header` | دالة |
| `كوريس_ميكسينس_بروسيس` | `curies.mixins.process` | دالة |
| `كوريس_ميكسينس_ستاندارديز` | `curies.mixins.standardize` | دالة |
| `كوريس_ميكسينس_سيمانتيكالي_بروسيسابل` | `curies.mixins.SemanticallyProcessable` | دالة |
| `كوريس_ميكسينس_سيمانتيكالي_بروسيسابل_بروسيس` | `curies.mixins.SemanticallyProcessable.process` | دالة |
| `كوريس_ميكسينس_سيمانتيكالي_ستاندارديزابل` | `curies.mixins.SemanticallyStandardizable` | دالة |
| `كوريس_ميكسينس_سيمانتيكالي_ستاندارديزابل_ستاندارديز` | `curies.mixins.SemanticallyStandardizable.standardize` | دالة |
| `كوريس_و_3_ك_هل_و_3_ك_بريفيكس` | `curies.w3c.is_w3c_prefix` | دالة |
| `كوريس_و_3_ك_هل_و_3_ك_كوري` | `curies.w3c.is_w3c_curie` | دالة |
| `كوريس_وتيلس_نو_CURIE_ديليميتير_خطأ` | `curies.utils.NoCURIEDelimiterError` | دالة |
| `كوريس_ابي_TYPE_تشيكينج` | `curies.api.TYPE_CHECKING` | ثابت |
| `كوريس_داتافرام_TYPE_تشيكينج` | `curies.dataframe.TYPE_CHECKING` | ثابت |
| `كوريس_ديسكوفيري_TYPE_تشيكينج` | `curies.discovery.TYPE_CHECKING` | ثابت |
| `كوريس_ريسولفير_سيرفيك_TYPE_تشيكينج` | `curies.resolver_service.TYPE_CHECKING` | ثابت |
| `كوريس_ريسولفير_سيرفيك_فيلور_CODE` | `curies.resolver_service.FAILURE_CODE` | ثابت |
| `كوريس_ساورسيس_بيوريجيستري_كونتيكستس` | `curies.sources.BIOREGISTRY_CONTEXTS` | ثابت |
| `كوريس_سوبسيتينج_TYPE_تشيكينج` | `curies.subsetting.TYPE_CHECKING` | ثابت |
| `كوريس_فاليدات_ساورسيس_SHACL_سبارقل_QUERY` | `curies.validate.sources.SHACL_SPARQL_QUERY` | ثابت |
| `كوريس_فاليدات_وتيلس_CLASH_MSG` | `curies.validate.utils.CLASH_MSG` | ثابت |
| `كوريس_فاليدات_وتيلس_TYPE_تشيكينج` | `curies.validate.utils.TYPE_CHECKING` | ثابت |
| `كوريس_فوكابولاري_افتراضي_سينونيم_SCOPE` | `curies.vocabulary.DEFAULT_SYNONYM_SCOPE` | ثابت |
| `كوريس_فوكابولاري_افتراضي_سينونيم_SCOPE_OIO` | `curies.vocabulary.DEFAULT_SYNONYM_SCOPE_OIO` | ثابت |
| `كوريس_فيرسيون_فيرسيون` | `curies.version.VERSION` | ثابت |
| `كوريس_كلي_TYPE_تشيكينج` | `curies.cli.TYPE_CHECKING` | ثابت |
| `كوريس_مابينج_سيرفيك_ابي_TYPE_تشيكينج` | `curies.mapping_service.api.TYPE_CHECKING` | ثابت |
| `كوريس_مابينج_سيرفيك_وتيلس_PING_سبارقل` | `curies.mapping_service.utils.PING_SPARQL` | ثابت |
| `كوريس_مابينج_سيرفيك_وتيلس_افتراضي_كونتينت_TYPE` | `curies.mapping_service.utils.DEFAULT_CONTENT_TYPE` | ثابت |
| `كوريس_و_3_ك_CURIE_باتيرن` | `curies.w3c.CURIE_PATTERN` | ثابت |
| `كوريس_و_3_ك_LOCAL_فريد_يدينتيفير_باتيرن` | `curies.w3c.LOCAL_UNIQUE_IDENTIFIER_PATTERN` | ثابت |
| `كوريس_و_3_ك_كواليفيد_CURIE_باتيرن` | `curies.w3c.QUALIFIED_CURIE_PATTERN` | ثابت |
| `كوريس_و_3_ك_نكنام_باتيرن` | `curies.w3c.NCNAME_PATTERN` | ثابت |
