Last updated: 2026-12-06

# مكتبة ical للغة APL

مكتبة ical للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `ical`.

## التثبيت

```
عمار مكتبة تحميل ical
```

أو من داخل مشروعك:

```apl
استورد ical
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `ical`، فلازم تكون متسطبة:

```
pip install ical
```

## الكلمات اللي بتضيفها

**285 عنصراً عربياً** (الدوال: 189، الثوابت: 96).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `يكال_أنواع_بارسينج_بارس_باراميتير_قيم` | `ical.types.parsing.parse_parameter_values` | دالة |
| `يكال_أنواع_بريوريتي_بريوريتي` | `ical.types.priority.Priority` | دالة |
| `يكال_أنواع_بريوريتي_بريوريتي_بارس_بريوريتي` | `ical.types.priority.Priority.parse_priority` | دالة |
| `يكال_أنواع_بولين_بولين_ينكودير` | `ical.types.boolean.BooleanEncoder` | دالة |
| `يكال_أنواع_بيانات_أنواع_بيانات_نوع` | `ical.types.data_types.DataType` | دالة |
| `يكال_أنواع_بيانات_أنواع_ريجيستري` | `ical.types.data_types.Registry` | دالة |
| `يكال_أنواع_بيانات_أنواع_ريجيستري_ريجيستير` | `ical.types.data_types.Registry.register` | دالة |
| `يكال_أنواع_بيانات_أنواع_ينكود_موديل_بروبيرتي_بارامس` | `ical.types.data_types.encode_model_property_params` | دالة |
| `يكال_أنواع_بيريود_بيريود` | `ical.types.period.Period` | دالة |
| `يكال_أنواع_بيريود_بيريود_بارس_بيريود_فيلدس` | `ical.types.period.Period.parse_period_fields` | دالة |
| `يكال_أنواع_بيريود_فري_بوسي_نوع` | `ical.types.period.FreeBusyType` | دالة |
| `يكال_أنواع_تاريخ_تاريخ_ينكودير` | `ical.types.date.DateEncoder` | دالة |
| `يكال_أنواع_تاريخ_وقت_بارس_بروبيرتي_قيمة` | `ical.types.date_time.parse_property_value` | دالة |
| `يكال_أنواع_تاريخ_وقت_تاريخ_وقت_ينكودير` | `ical.types.date_time.DateTimeEncoder` | دالة |
| `يكال_أنواع_جيو_جيو` | `ical.types.geo.Geo` | دالة |
| `يكال_أنواع_دوراتيون_دوراتيون_ينكودير` | `ical.types.duration.DurationEncoder` | دالة |
| `يكال_أنواع_ريكور_ريكور` | `ical.types.recur.Recur` | دالة |
| `يكال_أنواع_ريكور_ريكور_اس_رول` | `ical.types.recur.Recur.as_rrule` | دالة |
| `يكال_أنواع_ريكور_ريكور_اس_رول_نص` | `ical.types.recur.Recur.as_rrule_str` | دالة |
| `يكال_أنواع_ريكور_ريكور_فروم_رول` | `ical.types.recur.Recur.from_rrule` | دالة |
| `يكال_أنواع_ريكور_ريكورينك_يد` | `ical.types.recur.RecurrenceId` | دالة |
| `يكال_أنواع_ريكور_ريكورينك_يد_إلى_قيمة` | `ical.types.recur.RecurrenceId.to_value` | دالة |
| `يكال_أنواع_ريكور_فريكوينسي` | `ical.types.recur.Frequency` | دالة |
| `يكال_أنواع_ريكور_مدى` | `ical.types.recur.Range` | دالة |
| `يكال_أنواع_ريكور_ويكدي` | `ical.types.recur.Weekday` | دالة |
| `يكال_أنواع_ريكور_ويكدي_قيمة` | `ical.types.recur.WeekdayValue` | دالة |
| `يكال_أنواع_ريكور_ويكدي_قيمة_اس_رول_ويكدي` | `ical.types.recur.WeekdayValue.as_rrule_weekday` | دالة |
| `يكال_أنواع_ريكويست_ستاتوس_ريكويست_ستاتوس` | `ical.types.request_status.RequestStatus` | دالة |
| `يكال_أنواع_ريلاتيون_ريلاتيد_إلى` | `ical.types.relation.RelatedTo` | دالة |
| `يكال_أنواع_ريلاتيون_ريلاتيونشيب_نوع` | `ical.types.relation.RelationshipType` | دالة |
| `يكال_أنواع_عشري_عشري_ينكودير` | `ical.types.float.FloatEncoder` | دالة |
| `يكال_أنواع_كال_ادريس_بارتيسيباتيون_ستاتوس` | `ical.types.cal_address.ParticipationStatus` | دالة |
| `يكال_أنواع_كال_ادريس_رول` | `ical.types.cal_address.Role` | دالة |
| `يكال_أنواع_كال_ادريس_كال_ادريس` | `ical.types.cal_address.CalAddress` | دالة |
| `يكال_أنواع_كال_ادريس_كاليندار_وسير_نوع` | `ical.types.cal_address.CalendarUserType` | دالة |
| `يكال_أنواع_كونست_كلاسيفيكاتيون` | `ical.types.const.Classification` | دالة |
| `يكال_أنواع_نص_نص_ينكودير` | `ical.types.text.TextEncoder` | دالة |
| `يكال_أنواع_وتك_وفسيت_وتك_وفسيت` | `ical.types.utc_offset.UtcOffset` | دالة |
| `يكال_أنواع_وري_وري` | `ical.types.uri.Uri` | دالة |
| `يكال_أنواع_ينتيجير_صحيح_ينكودير` | `ical.types.integer.IntEncoder` | دالة |
| `يكال_الارم_اكتيون` | `ical.alarm.Action` | دالة |
| `يكال_الارم_الارم` | `ical.alarm.Alarm` | دالة |
| `يكال_الارم_الارم_بارس_ديسبلي_ريكويريد_فيلدس` | `ical.alarm.Alarm.parse_display_required_fields` | دالة |
| `يكال_الارم_الارم_بارس_كرر_دوراتيون` | `ical.alarm.Alarm.parse_repeat_duration` | دالة |
| `يكال_الارم_الارم_بارس_يميل_ريكويريد_فيلدس` | `ical.alarm.Alarm.parse_email_required_fields` | دالة |
| `يكال_بارسينج_بارسير_بارس_كونتينتلينيس` | `ical.parsing.parser.parse_contentlines` | دالة |
| `يكال_بارسينج_بروبيرتي_بارس_باسيك_يكس_بروبيرتيس` | `ical.parsing.property.parse_basic_ics_properties` | دالة |
| `يكال_بارسينج_بروبيرتي_بارس_بروبيرتي_بارامس` | `ical.parsing.property.parse_property_params` | دالة |
| `يكال_بارسينج_بروبيرتي_بارسيد_بروبيرتي` | `ical.parsing.property.ParsedProperty` | دالة |
| `يكال_بارسينج_بروبيرتي_بارسيد_بروبيرتي_باراميتير` | `ical.parsing.property.ParsedPropertyParameter` | دالة |
| `يكال_بارسينج_بروبيرتي_بارسيد_بروبيرتي_جلب_باراميتير` | `ical.parsing.property.ParsedProperty.get_parameter` | دالة |
| `يكال_بارسينج_بروبيرتي_بارسيد_بروبيرتي_جلب_باراميتير_قيمة` | `ical.parsing.property.ParsedProperty.get_parameter_value` | دالة |
| `يكال_بارسينج_بروبيرتي_بارسيد_بروبيرتي_فروم_باسيك_يكس` | `ical.parsing.property.ParsedProperty.from_basic_ics` | دالة |
| `يكال_بارسينج_بروبيرتي_بارسيد_بروبيرتي_يكس` | `ical.parsing.property.ParsedProperty.ics` | دالة |
| `يكال_بارسينج_كومبونينت_بارس_كونتينت` | `ical.parsing.component.parse_content` | دالة |
| `يكال_بارسينج_كومبونينت_بارسيد_كومبونينت` | `ical.parsing.component.ParsedComponent` | دالة |
| `يكال_بارسينج_كومبونينت_بارسيد_كومبونينت_اس_قاموس` | `ical.parsing.component.ParsedComponent.as_dict` | دالة |
| `يكال_بارسينج_كومبونينت_بارسيد_كومبونينت_يكس` | `ical.parsing.component.ParsedComponent.ics` | دالة |
| `يكال_بارسينج_كومبونينت_ونفولديد_أسطر` | `ical.parsing.component.unfolded_lines` | دالة |
| `يكال_بارسينج_كومبونينت_ينكود_كونتينت` | `ical.parsing.component.encode_content` | دالة |
| `يكال_بارسينج_ونيكود_باسيك_مولتيلينجوال_بلان` | `ical.parsing.unicode.BasicMultilingualPlane` | دالة |
| `يكال_بارسينج_ونيكود_حرف_مدى` | `ical.parsing.unicode.CharRange` | دالة |
| `يكال_بارسينج_ونيكود_حرف_مدى_كل` | `ical.parsing.unicode.CharRange.all` | دالة |
| `يكال_بارسينج_ونيكود_ساف_حرف` | `ical.parsing.unicode.SafeChar` | دالة |
| `يكال_بارسينج_ونيكود_قيمة_حرف` | `ical.parsing.unicode.ValueChar` | دالة |
| `يكال_بارسينج_ونيكود_كونترول` | `ical.parsing.unicode.Control` | دالة |
| `يكال_بارسينج_ونيكود_نون_وس_اسي` | `ical.parsing.unicode.NonUsAscii` | دالة |
| `يكال_تزيف_تز_رول_بارس_تز_رول` | `ical.tzif.tz_rule.parse_tz_rule` | دالة |
| `يكال_تزيف_تز_رول_رول` | `ical.tzif.tz_rule.Rule` | دالة |
| `يكال_تزيف_تز_رول_رول_افتراضي_دست_وفسيت` | `ical.tzif.tz_rule.Rule.default_dst_offset` | دالة |
| `يكال_تزيف_تز_رول_رول_تاريخ` | `ical.tzif.tz_rule.RuleDate` | دالة |
| `يكال_تزيف_تز_رول_رول_تاريخ_اس_رول` | `ical.tzif.tz_rule.RuleDate.as_rrule` | دالة |
| `يكال_تزيف_تز_رول_رول_تاريخ_رول_دتستارت` | `ical.tzif.tz_rule.RuleDate.rrule_dtstart` | دالة |
| `يكال_تزيف_تز_رول_رول_وكورينك` | `ical.tzif.tz_rule.RuleOccurrence` | دالة |
| `يكال_تزيف_تز_رول_رول_وكورينك_نيجات_وفسيت` | `ical.tzif.tz_rule.RuleOccurrence.negate_offset` | دالة |
| `يكال_تزيف_تز_رول_رول_يوم` | `ical.tzif.tz_rule.RuleDay` | دالة |
| `يكال_تزيف_تزيف_اقرأ_تزيف` | `ical.tzif.tzif.read_tzif` | دالة |
| `يكال_تزيف_تيميزونينفو_اقرأ_تزينفو` | `ical.tzif.timezoneinfo.read_tzinfo` | دالة |
| `يكال_تزيف_تيميزونينفو_تز_معلومات` | `ical.tzif.timezoneinfo.TzInfo` | دالة |
| `يكال_تزيف_تيميزونينفو_تز_معلومات_تزنام` | `ical.tzif.timezoneinfo.TzInfo.tzname` | دالة |
| `يكال_تزيف_تيميزونينفو_تز_معلومات_دست` | `ical.tzif.timezoneinfo.TzInfo.dst` | دالة |
| `يكال_تزيف_تيميزونينفو_تز_معلومات_فروم_تيميزونينفو` | `ical.tzif.timezoneinfo.TzInfo.from_timezoneinfo` | دالة |
| `يكال_تزيف_تيميزونينفو_تز_معلومات_نتيجة` | `ical.tzif.timezoneinfo.TzInfoResult` | دالة |
| `يكال_تزيف_تيميزونينفو_تز_معلومات_وتكوفسيت` | `ical.tzif.timezoneinfo.TzInfo.utcoffset` | دالة |
| `يكال_تزيف_تيميزونينفو_تيميزون_معلومات_خطأ` | `ical.tzif.timezoneinfo.TimezoneInfoError` | دالة |
| `يكال_تزيف_موديل_ترانسيتيون` | `ical.tzif.model.Transition` | دالة |
| `يكال_تزيف_موديل_تيميزون_معلومات` | `ical.tzif.model.TimezoneInfo` | دالة |
| `يكال_تزيف_موديل_ليب_ثانية` | `ical.tzif.model.LeapSecond` | دالة |
| `يكال_تكرار_اس_رول` | `ical.iter.as_rrule` | دالة |
| `يكال_تكرار_روليسيت_يتيرابل` | `ical.iter.RulesetIterable` | دالة |
| `يكال_تكرار_ريكور_يتيرابل` | `ical.iter.RecurIterable` | دالة |
| `يكال_تكرار_سورتابل_عنصر` | `ical.iter.SortableItem` | دالة |
| `يكال_تكرار_سورتابل_عنصر_تيميلين` | `ical.iter.SortableItemTimeline` | دالة |
| `يكال_تكرار_سورتابل_عنصر_تيميلين_اكتيف_بعد` | `ical.iter.SortableItemTimeline.active_after` | دالة |
| `يكال_تكرار_سورتابل_عنصر_تيميلين_بدء_بعد` | `ical.iter.SortableItemTimeline.start_after` | دالة |
| `يكال_تكرار_سورتابل_عنصر_تيميلين_تودي` | `ical.iter.SortableItemTimeline.today` | دالة |
| `يكال_تكرار_سورتابل_عنصر_تيميلين_عند_تاريخ` | `ical.iter.SortableItemTimeline.on_date` | دالة |
| `يكال_تكرار_سورتابل_عنصر_تيميلين_عند_ينستانت` | `ical.iter.SortableItemTimeline.at_instant` | دالة |
| `يكال_تكرار_سورتابل_عنصر_تيميلين_نو` | `ical.iter.SortableItemTimeline.now` | دالة |
| `يكال_تكرار_سورتابل_عنصر_تيميلين_وفيرلابينج` | `ical.iter.SortableItemTimeline.overlapping` | دالة |
| `يكال_تكرار_سورتابل_عنصر_تيميلين_ينكلوديد` | `ical.iter.SortableItemTimeline.included` | دالة |
| `يكال_تكرار_سورتابل_عنصر_قيمة` | `ical.iter.SortableItemValue` | دالة |
| `يكال_تكرار_كسول_سورتابل_عنصر` | `ical.iter.LazySortableItem` | دالة |
| `يكال_تكرار_كل_يوم_كونفيرتير` | `ical.iter.AllDayConverter` | دالة |
| `يكال_تكرار_مرتب_عنصر_يتيرابل` | `ical.iter.SortedItemIterable` | دالة |
| `يكال_تكرار_ميرجيد_مكرر` | `ical.iter.MergedIterator` | دالة |
| `يكال_تكرار_ميرجيد_يتيرابل` | `ical.iter.MergedIterable` | دالة |
| `يكال_تودو_تودو` | `ical.todo.Todo` | دالة |
| `يكال_تودو_تودو_اس_رول` | `ical.todo.Todo.as_rrule` | دالة |
| `يكال_تودو_تودو_تيميسبان_من` | `ical.todo.Todo.timespan_of` | دالة |
| `يكال_تودو_تودو_ستاتوس` | `ical.todo.TodoStatus` | دالة |
| `يكال_تودو_تودو_هل_دوي` | `ical.todo.Todo.is_due` | دالة |
| `يكال_تيميزون_تيميزون` | `ical.timezone.Timezone` | دالة |
| `يكال_تيميزون_تيميزون_بارس_ريكويريد_تيميزونينفو` | `ical.timezone.Timezone.parse_required_timezoneinfo` | دالة |
| `يكال_تيميزون_تيميزون_جلب_وبسيرفانك` | `ical.timezone.Timezone.get_observance` | دالة |
| `يكال_تيميزون_تيميزون_فروم_تزيف` | `ical.timezone.Timezone.from_tzif` | دالة |
| `يكال_تيميزون_تيميزون_موديل` | `ical.timezone.TimezoneModel` | دالة |
| `يكال_تيميزون_وبسيرفانك` | `ical.timezone.Observance` | دالة |
| `يكال_تيميزون_وبسيرفانك_اس_روليسيت` | `ical.timezone.Observance.as_ruleset` | دالة |
| `يكال_تيميزون_وبسيرفانك_فيريفي_دتستارت_لوكال_وقت` | `ical.timezone.Observance.verify_dtstart_local_time` | دالة |
| `يكال_تيميزون_يكس_تيميزون_معلومات` | `ical.timezone.IcsTimezoneInfo` | دالة |
| `يكال_تيميزون_يكس_تيميزون_معلومات_تزنام` | `ical.timezone.IcsTimezoneInfo.tzname` | دالة |
| `يكال_تيميزون_يكس_تيميزون_معلومات_دست` | `ical.timezone.IcsTimezoneInfo.dst` | دالة |
| `يكال_تيميزون_يكس_تيميزون_معلومات_فروم_تيميزون` | `ical.timezone.IcsTimezoneInfo.from_timezone` | دالة |
| `يكال_تيميزون_يكس_تيميزون_معلومات_وتكوفسيت` | `ical.timezone.IcsTimezoneInfo.utcoffset` | دالة |
| `يكال_تيميسبان_تيميسبان` | `ical.timespan.Timespan` | دالة |
| `يكال_تيميسبان_تيميسبان_ستارتس_ويثين` | `ical.timespan.Timespan.starts_within` | دالة |
| `يكال_تيميسبان_تيميسبان_من` | `ical.timespan.Timespan.of` | دالة |
| `يكال_تيميسبان_تيميسبان_نهاية_ويثين` | `ical.timespan.Timespan.ends_within` | دالة |
| `يكال_تيميسبان_تيميسبان_هل_ينكلوديد_ين` | `ical.timespan.Timespan.is_included_in` | دالة |
| `يكال_تيميسبان_تيميسبان_ينتيرسيكتس` | `ical.timespan.Timespan.intersects` | دالة |
| `يكال_تيميسبان_تيميسبان_ينكلوديس` | `ical.timespan.Timespan.includes` | دالة |
| `يكال_تيميلين_جينيريك_تيميلين` | `ical.timeline.generic_timeline` | دالة |
| `يكال_تيميلين_كاليندار_تيميلين` | `ical.timeline.calendar_timeline` | دالة |
| `يكال_جاورنال_جاورنال` | `ical.journal.Journal` | دالة |
| `يكال_جاورنال_جاورنال_اس_رول` | `ical.journal.Journal.as_rrule` | دالة |
| `يكال_جاورنال_جاورنال_تيميسبان_من` | `ical.journal.Journal.timespan_of` | دالة |
| `يكال_جاورنال_جاورنال_ستاتوس` | `ical.journal.JournalStatus` | دالة |
| `يكال_دياجنوستيكس_ريداكت_كونتينتلين` | `ical.diagnostics.redact_contentline` | دالة |
| `يكال_دياجنوستيكس_ريداكت_يكس` | `ical.diagnostics.redact_ics` | دالة |
| `يكال_دياجنوستيكس_كومبونينت_سيب` | `ical.diagnostics.component_sep` | دالة |
| `يكال_ريكور_ادابتير_ريكور_ادابتير` | `ical.recur_adapter.RecurAdapter` | دالة |
| `يكال_ريكور_ادابتير_ريكور_ادابتير_جلب` | `ical.recur_adapter.RecurAdapter.get` | دالة |
| `يكال_ريكور_ادابتير_عناصر_حسب_ويد` | `ical.recur_adapter.items_by_uid` | دالة |
| `يكال_ريكور_ادابتير_ميرج_اند_يكسباند_عناصر` | `ical.recur_adapter.merge_and_expand_items` | دالة |
| `يكال_ستور_تودو_ستور` | `ical.store.TodoStore` | دالة |
| `يكال_ستور_تودو_ستور_تودو_قائمة` | `ical.store.TodoStore.todo_list` | دالة |
| `يكال_ستور_جينيريك_ستور` | `ical.store.GenericStore` | دالة |
| `يكال_ستور_جينيريك_ستور_أضف` | `ical.store.GenericStore.add` | دالة |
| `يكال_ستور_جينيريك_ستور_احذف` | `ical.store.GenericStore.delete` | دالة |
| `يكال_ستور_جينيريك_ستور_يديت` | `ical.store.GenericStore.edit` | دالة |
| `يكال_ستور_يفينت_ستور` | `ical.store.EventStore` | دالة |
| `يكال_فريبوسي_فري_بوسي` | `ical.freebusy.FreeBusy` | دالة |
| `يكال_فريبوسي_فري_بوسي_فيريفي_فريبوسي_وتك` | `ical.freebusy.FreeBusy.verify_freebusy_utc` | دالة |
| `يكال_قائمة_تودو_قائمة_عرض` | `ical.list.todo_list_view` | دالة |
| `يكال_كاليندار_تدفق_كاليندار_تدفق` | `ical.calendar_stream.CalendarStream` | دالة |
| `يكال_كاليندار_تدفق_كاليندار_تدفق_فروم_يكس` | `ical.calendar_stream.CalendarStream.from_ics` | دالة |
| `يكال_كاليندار_تدفق_كاليندار_تدفق_يكس` | `ical.calendar_stream.CalendarStream.ics` | دالة |
| `يكال_كاليندار_تدفق_يكس_كاليندار_تدفق` | `ical.calendar_stream.IcsCalendarStream` | دالة |
| `يكال_كاليندار_تدفق_يكس_كاليندار_تدفق_كاليندار_إلى_يكس` | `ical.calendar_stream.IcsCalendarStream.calendar_to_ics` | دالة |
| `يكال_كاليندار_تدفق_يكس_كاليندار_تدفق_كاليندار_فروم_يكس` | `ical.calendar_stream.IcsCalendarStream.calendar_from_ics` | دالة |
| `يكال_كاليندار_كاليندار` | `ical.calendar.Calendar` | دالة |
| `يكال_كاليندار_كاليندار_تيميلين_تز` | `ical.calendar.Calendar.timeline_tz` | دالة |
| `يكال_كومبونينت_فاليدات_ريكورينك_داتيس` | `ical.component.validate_recurrence_dates` | دالة |
| `يكال_كومبونينت_فاليدات_ونتيل_دتستارت` | `ical.component.validate_until_dtstart` | دالة |
| `يكال_كومبونينت_كومبونينت_موديل` | `ical.component.ComponentModel` | دالة |
| `يكال_كومبونينت_كومبونينت_موديل_انسخ_اند_فاليدات` | `ical.component.ComponentModel.copy_and_validate` | دالة |
| `يكال_كومبونينت_كومبونينت_موديل_بارس_بروبيرتي_قيم` | `ical.component.ComponentModel.parse_property_values` | دالة |
| `يكال_كومبونينت_كومبونينت_موديل_بارس_يكسترا_فيلدس` | `ical.component.ComponentModel.parse_extra_fields` | دالة |
| `يكال_وتيل_بروديد_فاكتوري` | `ical.util.prodid_factory` | دالة |
| `يكال_وتيل_دتستامب_فاكتوري` | `ical.util.dtstamp_factory` | دالة |
| `يكال_وتيل_لوكال_تيميزون` | `ical.util.local_timezone` | دالة |
| `يكال_وتيل_نورماليز_تاريخ_ووقت` | `ical.util.normalize_datetime` | دالة |
| `يكال_وتيل_ويد_فاكتوري` | `ical.util.uid_factory` | دالة |
| `يكال_يفينت_يفينت` | `ical.event.Event` | دالة |
| `يكال_يفينت_يفينت_اس_رول` | `ical.event.Event.as_rrule` | دالة |
| `يكال_يفينت_يفينت_تيميسبان_من` | `ical.event.Event.timespan_of` | دالة |
| `يكال_يفينت_يفينت_ستاتوس` | `ical.event.EventStatus` | دالة |
| `يكال_يفينت_يفينت_ستارتس_ويثين` | `ical.event.Event.starts_within` | دالة |
| `يكال_يفينت_يفينت_نهاية_ويثين` | `ical.event.Event.ends_within` | دالة |
| `يكال_يفينت_يفينت_هل_ينكلوديد_ين` | `ical.event.Event.is_included_in` | دالة |
| `يكال_يفينت_يفينت_ينتيرسيكتس` | `ical.event.Event.intersects` | دالة |
| `يكال_يفينت_يفينت_ينكلوديس` | `ical.event.Event.includes` | دالة |
| `يكال_يكسيبتيونس_تودو_ستور_خطأ` | `ical.exceptions.TodoStoreError` | دالة |
| `يكال_يكسيبتيونس_ريكورينك_خطأ` | `ical.exceptions.RecurrenceError` | دالة |
| `يكال_يكسيبتيونس_ستور_خطأ` | `ical.exceptions.StoreError` | دالة |
| `يكال_يكسيبتيونس_كاليندار_بارس_خطأ` | `ical.exceptions.CalendarParseError` | دالة |
| `يكال_يكسيبتيونس_كاليندار_خطأ` | `ical.exceptions.CalendarError` | دالة |
| `يكال_يكسيبتيونس_يفينت_ستور_خطأ` | `ical.exceptions.EventStoreError` | دالة |
| `يكال_أنواع_بارسينج_SHAPE_LIST` | `ical.types.parsing.SHAPE_LIST` | ثابت |
| `يكال_أنواع_بيانات_أنواع_SHAPE_LIST` | `ical.types.data_types.SHAPE_LIST` | ثابت |
| `يكال_أنواع_بيريود_فري_بوسي_نوع_BUSY` | `ical.types.period.FreeBusyType.BUSY` | ثابت |
| `يكال_أنواع_بيريود_فري_بوسي_نوع_BUSY_تينتاتيف` | `ical.types.period.FreeBusyType.BUSY_TENTATIVE` | ثابت |
| `يكال_أنواع_بيريود_فري_بوسي_نوع_BUSY_ونافيلابل` | `ical.types.period.FreeBusyType.BUSY_UNAVAILABLE` | ثابت |
| `يكال_أنواع_بيريود_فري_بوسي_نوع_FREE` | `ical.types.period.FreeBusyType.FREE` | ثابت |
| `يكال_أنواع_تاريخ_وقت_ATTR_VALUE` | `ical.types.date_time.ATTR_VALUE` | ثابت |
| `يكال_أنواع_تاريخ_وقت_TZID` | `ical.types.date_time.TZID` | ثابت |
| `يكال_أنواع_دوراتيون_DATE_PART` | `ical.types.duration.DATE_PART` | ثابت |
| `يكال_أنواع_دوراتيون_TIME_PART` | `ical.types.duration.TIME_PART` | ثابت |
| `يكال_أنواع_دوراتيون_WEEKS_PART` | `ical.types.duration.WEEKS_PART` | ثابت |
| `يكال_أنواع_دوراتيون_تاريخ_ووقت_PART` | `ical.types.duration.DATETIME_PART` | ثابت |
| `يكال_أنواع_ريكور_فريكوينسي_DAILY` | `ical.types.recur.Frequency.DAILY` | ثابت |
| `يكال_أنواع_ريكور_فريكوينسي_مونثلي` | `ical.types.recur.Frequency.MONTHLY` | ثابت |
| `يكال_أنواع_ريكور_فريكوينسي_ويكلي` | `ical.types.recur.Frequency.WEEKLY` | ثابت |
| `يكال_أنواع_ريكور_فريكوينسي_يرلي` | `ical.types.recur.Frequency.YEARLY` | ثابت |
| `يكال_أنواع_ريكور_مدى_NONE` | `ical.types.recur.Range.NONE` | ثابت |
| `يكال_أنواع_ريكور_مدى_THIS_AND_فوتور` | `ical.types.recur.Range.THIS_AND_FUTURE` | ثابت |
| `يكال_أنواع_ريكور_ويكدي_تويسدي` | `ical.types.recur.Weekday.TUESDAY` | ثابت |
| `يكال_أنواع_ريكور_ويكدي_ثورسدي` | `ical.types.recur.Weekday.THURSDAY` | ثابت |
| `يكال_أنواع_ريكور_ويكدي_ساتوردي` | `ical.types.recur.Weekday.SATURDAY` | ثابت |
| `يكال_أنواع_ريكور_ويكدي_سوندي` | `ical.types.recur.Weekday.SUNDAY` | ثابت |
| `يكال_أنواع_ريكور_ويكدي_فريدي` | `ical.types.recur.Weekday.FRIDAY` | ثابت |
| `يكال_أنواع_ريكور_ويكدي_موندي` | `ical.types.recur.Weekday.MONDAY` | ثابت |
| `يكال_أنواع_ريكور_ويكدي_ويدنيسدي` | `ical.types.recur.Weekday.WEDNESDAY` | ثابت |
| `يكال_أنواع_ريلاتيون_ريلاتيونشيب_نوع_CHILD` | `ical.types.relation.RelationshipType.CHILD` | ثابت |
| `يكال_أنواع_ريلاتيون_ريلاتيونشيب_نوع_بارينت` | `ical.types.relation.RelationshipType.PARENT` | ثابت |
| `يكال_أنواع_ريلاتيون_ريلاتيونشيب_نوع_سيبلينج` | `ical.types.relation.RelationshipType.SIBBLING` | ثابت |
| `يكال_أنواع_كال_ادريس_بارتيسيباتيون_ستاتوس_NEEDS_اكتيون` | `ical.types.cal_address.ParticipationStatus.NEEDS_ACTION` | ثابت |
| `يكال_أنواع_كال_ادريس_بارتيسيباتيون_ستاتوس_اكسيبتيد` | `ical.types.cal_address.ParticipationStatus.ACCEPTED` | ثابت |
| `يكال_أنواع_كال_ادريس_بارتيسيباتيون_ستاتوس_تينتاتيف` | `ical.types.cal_address.ParticipationStatus.TENTATIVE` | ثابت |
| `يكال_أنواع_كال_ادريس_بارتيسيباتيون_ستاتوس_ديكلينيد` | `ical.types.cal_address.ParticipationStatus.DECLINED` | ثابت |
| `يكال_أنواع_كال_ادريس_بارتيسيباتيون_ستاتوس_ديليجاتيد` | `ical.types.cal_address.ParticipationStatus.DELEGATED` | ثابت |
| `يكال_أنواع_كال_ادريس_بارتيسيباتيون_ستاتوس_كومبليتيد` | `ical.types.cal_address.ParticipationStatus.COMPLETED` | ثابت |
| `يكال_أنواع_كال_ادريس_رول_CHAIR` | `ical.types.cal_address.Role.CHAIR` | ثابت |
| `يكال_أنواع_كال_ادريس_رول_NON_بارتيسيبانت` | `ical.types.cal_address.Role.NON_PARTICIPANT` | ثابت |
| `يكال_أنواع_كال_ادريس_رول_ريكويريد` | `ical.types.cal_address.Role.REQUIRED` | ثابت |
| `يكال_أنواع_كال_ادريس_رول_وبتيونال` | `ical.types.cal_address.Role.OPTIONAL` | ثابت |
| `يكال_أنواع_كال_ادريس_كاليندار_وسير_نوع_GROUP` | `ical.types.cal_address.CalendarUserType.GROUP` | ثابت |
| `يكال_أنواع_كال_ادريس_كاليندار_وسير_نوع_ROOM` | `ical.types.cal_address.CalendarUserType.ROOM` | ثابت |
| `يكال_أنواع_كال_ادريس_كاليندار_وسير_نوع_ريساورك` | `ical.types.cal_address.CalendarUserType.RESOURCE` | ثابت |
| `يكال_أنواع_كال_ادريس_كاليندار_وسير_نوع_ونكنون` | `ical.types.cal_address.CalendarUserType.UNKNOWN` | ثابت |
| `يكال_أنواع_كال_ادريس_كاليندار_وسير_نوع_ينديفيدوال` | `ical.types.cal_address.CalendarUserType.INDIVIDUAL` | ثابت |
| `يكال_أنواع_كونست_كلاسيفيكاتيون_بريفات` | `ical.types.const.Classification.PRIVATE` | ثابت |
| `يكال_أنواع_كونست_كلاسيفيكاتيون_بوبليك` | `ical.types.const.Classification.PUBLIC` | ثابت |
| `يكال_أنواع_كونست_كلاسيفيكاتيون_كونفيدينتيال` | `ical.types.const.Classification.CONFIDENTIAL` | ثابت |
| `يكال_الارم_اكتيون_AUDIO` | `ical.alarm.Action.AUDIO` | ثابت |
| `يكال_الارم_اكتيون_EMAIL` | `ical.alarm.Action.EMAIL` | ثابت |
| `يكال_الارم_اكتيون_ديسبلي` | `ical.alarm.Action.DISPLAY` | ثابت |
| `يكال_بارسينج_بارسير_PARSE_NAME` | `ical.parsing.parser.PARSE_NAME` | ثابت |
| `يكال_بارسينج_بارسير_PARSE_PARAM_NAME` | `ical.parsing.parser.PARSE_PARAM_NAME` | ثابت |
| `يكال_بارسينج_بارسير_PARSE_PARAM_VALUE` | `ical.parsing.parser.PARSE_PARAM_VALUE` | ثابت |
| `يكال_بارسينج_بارسير_PARSE_VALUE` | `ical.parsing.parser.PARSE_VALUE` | ثابت |
| `يكال_بارسينج_بارسير_PARSE_بارامس` | `ical.parsing.parser.PARSE_PARAMS` | ثابت |
| `يكال_بارسينج_بارسير_SAFE_CHAR` | `ical.parsing.parser.SAFE_CHAR` | ثابت |
| `يكال_بارسينج_بارسير_VALUE_CHAR` | `ical.parsing.parser.VALUE_CHAR` | ثابت |
| `يكال_بارسينج_بروبيرتي_PARSE_PARAM_NAME` | `ical.parsing.property.PARSE_PARAM_NAME` | ثابت |
| `يكال_بارسينج_بروبيرتي_PARSE_PARAM_VALUE` | `ical.parsing.property.PARSE_PARAM_VALUE` | ثابت |
| `يكال_بارسينج_بروبيرتي_PARSE_بارامس` | `ical.parsing.property.PARSE_PARAMS` | ثابت |
| `يكال_بارسينج_كومبونينت_ATTR_BEGIN` | `ical.parsing.component.ATTR_BEGIN` | ثابت |
| `يكال_بارسينج_كومبونينت_ATTR_END` | `ical.parsing.component.ATTR_END` | ثابت |
| `يكال_بارسينج_كومبونينت_FOLD` | `ical.parsing.component.FOLD` | ثابت |
| `يكال_بارسينج_كومبونينت_FOLD_LEN` | `ical.parsing.component.FOLD_LEN` | ثابت |
| `يكال_بارسينج_كومبونينت_FOLD_يندينت` | `ical.parsing.component.FOLD_INDENT` | ثابت |
| `يكال_بارسينج_كومبونينت_PARSE_NAME` | `ical.parsing.component.PARSE_NAME` | ثابت |
| `يكال_بارسينج_كومبونينت_PARSE_VALUE` | `ical.parsing.component.PARSE_VALUE` | ثابت |
| `يكال_بارسينج_كومبونينت_PARSE_بارامس` | `ical.parsing.component.PARSE_PARAMS` | ثابت |
| `يكال_بارسينج_كونست_ATTR_BEGIN` | `ical.parsing.const.ATTR_BEGIN` | ثابت |
| `يكال_بارسينج_كونست_ATTR_END` | `ical.parsing.const.ATTR_END` | ثابت |
| `يكال_بارسينج_كونست_FOLD` | `ical.parsing.const.FOLD` | ثابت |
| `يكال_بارسينج_كونست_FOLD_LEN` | `ical.parsing.const.FOLD_LEN` | ثابت |
| `يكال_بارسينج_كونست_FOLD_يندينت` | `ical.parsing.const.FOLD_INDENT` | ثابت |
| `يكال_بارسينج_كونست_PARSE_NAME` | `ical.parsing.const.PARSE_NAME` | ثابت |
| `يكال_بارسينج_كونست_PARSE_PARAM_NAME` | `ical.parsing.const.PARSE_PARAM_NAME` | ثابت |
| `يكال_بارسينج_كونست_PARSE_PARAM_VALUE` | `ical.parsing.const.PARSE_PARAM_VALUE` | ثابت |
| `يكال_بارسينج_كونست_PARSE_VALUE` | `ical.parsing.const.PARSE_VALUE` | ثابت |
| `يكال_بارسينج_كونست_PARSE_بارامس` | `ical.parsing.const.PARSE_PARAMS` | ثابت |
| `يكال_بارسينج_ونيكود_SAFE_CHAR` | `ical.parsing.unicode.SAFE_CHAR` | ثابت |
| `يكال_بارسينج_ونيكود_VALUE_CHAR` | `ical.parsing.unicode.VALUE_CHAR` | ثابت |
| `يكال_تودو_تودو_ستاتوس_IN_بروسيس` | `ical.todo.TodoStatus.IN_PROCESS` | ثابت |
| `يكال_تودو_تودو_ستاتوس_NEEDS_اكتيون` | `ical.todo.TodoStatus.NEEDS_ACTION` | ثابت |
| `يكال_تودو_تودو_ستاتوس_كانسيليد` | `ical.todo.TodoStatus.CANCELLED` | ثابت |
| `يكال_تودو_تودو_ستاتوس_كومبليتيد` | `ical.todo.TodoStatus.COMPLETED` | ثابت |
| `يكال_جاورنال_جاورنال_ستاتوس_DRAFT` | `ical.journal.JournalStatus.DRAFT` | ثابت |
| `يكال_جاورنال_جاورنال_ستاتوس_FINAL` | `ical.journal.JournalStatus.FINAL` | ثابت |
| `يكال_جاورنال_جاورنال_ستاتوس_كانسيليد` | `ical.journal.JournalStatus.CANCELLED` | ثابت |
| `يكال_دياجنوستيكس_MAX_كونتينتلينيس` | `ical.diagnostics.MAX_CONTENTLINES` | ثابت |
| `يكال_دياجنوستيكس_ريداكت` | `ical.diagnostics.REDACT` | ثابت |
| `يكال_كاليندار_TZID` | `ical.calendar.TZID` | ثابت |
| `يكال_كومبونينت_ATTR_VALUE` | `ical.component.ATTR_VALUE` | ثابت |
| `يكال_كومبونينت_SHAPE_LIST` | `ical.component.SHAPE_LIST` | ثابت |
| `يكال_وتيل_بروديد` | `ical.util.PRODID` | ثابت |
| `يكال_وتيل_فيرسيون` | `ical.util.VERSION` | ثابت |
| `يكال_يفينت_يفينت_ستاتوس_تينتاتيف` | `ical.event.EventStatus.TENTATIVE` | ثابت |
| `يكال_يفينت_يفينت_ستاتوس_كانسيليد` | `ical.event.EventStatus.CANCELLED` | ثابت |
| `يكال_يفينت_يفينت_ستاتوس_كونفيرميد` | `ical.event.EventStatus.CONFIRMED` | ثابت |
