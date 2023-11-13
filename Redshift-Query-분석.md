# daily log
```
SET json_serialization_enable TO True;

insert into segment.segment_log with base1 as(
select
anonymousid,
json_extract_path_text(context, 'userAgent', true) as context_useragent,
json_extract_path_text(context, 'ip', true) as context_ip,
json_extract_path_text(context, 'locale', true) as context_locale,
json_extract_path_text(json_extract_path_text(context, 'page', true), 'url', true) as context_page_url,
json_parse(context)::super as context,
messageid,
json_extract_path_text(properties, 'path', true) as properties_path,
json_extract_path_text(properties, 'page',true) as properties_page,
json_extract_path_text(json_extract_path_text(properties, 'button', true), 'name', true) as properties_button_name,
json_extract_path_text(json_extract_path_text(properties, 'action', true), 'name', true) as properties_action_name,
JSON_EXTRACT_ARRAY_ELEMENT_TEXT(json_extract_path_text(json_extract_path_text(properties, 'action', true), 'hospital', true),0) as properties_action_hospital_id,
JSON_EXTRACT_ARRAY_ELEMENT_TEXT(json_extract_path_text(json_extract_path_text(properties, 'action', true), 'hospital', true),1) as properties_action_hospital_name,
JSON_EXTRACT_ARRAY_ELEMENT_TEXT(json_extract_path_text(json_extract_path_text(properties, 'button',true), 'hospital', true),0) as properties_button_hospital_num,
JSON_EXTRACT_ARRAY_ELEMENT_TEXT(json_extract_path_text(json_extract_path_text(properties, 'button',true), 'hospital', true),1) as properties_button_hospital_name,
json_extract_path_text(json_extract_path_text(properties, 'properties',true), 'hospitalId', true) as properties_properties_hospitalid,
json_extract_path_text(json_extract_path_text(properties, 'properties',true), 'pageName', true) as properties_properties_pagename,
json_extract_path_text(json_extract_path_text(properties, 'properties',true), 'routeName', true) as properties_properties_routename,
json_extract_path_text(json_extract_path_text(properties, 'properties',true), 'to', true) as properties_properties_to,
json_parse(properties)::super as properties,
event,
convert_timezone('KST', "timestamp"::timestamp) as "timestamp",
to_char(dateadd('day', 1, convert_timezone('KST',"timestamp"::timestamp)),'IYYY-IW') as yw,
dateadd('day', -1, date_trunc('week', dateadd('day', 1, convert_timezone('KST',"timestamp"::timestamp)))) as ywd,
to_char(convert_timezone('KST',"timestamp"::timestamp), 'yyyy-mm') as ym,
to_char(convert_timezone('KST',"timestamp"::timestamp), 'yyyy-mm-dd') as ymd,
type,
userId,
partition_0
from dev.spectrum_schema."61pktWj9yLj7tBBUBPUaRf"
where (partition_0 = extract(epoch from dateadd(day,-1,trunc(getdate()::timestamptz at time zone 'asia/seoul')))||'000' or partition_0 = extract(epoch from trunc(getdate()::timestamptz at time zone 'asia/seoul'))||'000')
and "timestamp"::timestamp <= getdate()::timestamptz at time zone 'asia/seoul')
select * from base1 where messageid not in (select messageid
from segment.segment_log
where timestamp >= dateadd(day,-2,trunc(getdate()::timestamptz at time zone 'asia/seoul')));

END;
$$


```

Create Session query sample

```
drop table if exists segment.segment_log_session; 

create table segment.segment_log_session as (
    SELECT 
    event.anonymousid || '-' || row_number() over(partition by event.anonymousid order by event.timestamp) as session_id, 
    event.anonymousid,
    event.timestamp as session_start_at, 
    lead(timestamp) over(partition by event.anonymousid order by event.timestamp) as next_session_start_at 
    FROM (
        SELECT 
        e.anonymousid, 
        e.timestamp, 
        DATEDIFF(minutes, LAG(e.timestamp) OVER(PARTITION BY e.anonymousid ORDER BY e.timestamp), 
        e.timestamp) AS inactivity_time 
        FROM dev.segment.segment_log AS e) as event
        WHERE (event.inactivity_time > 30 OR event.inactivity_time is null));

```