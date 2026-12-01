# SRS / 程序筛选结果比对

- srs_records: 59458
- program_records: 986
- srs_names: 750
- program_names: 882
- common_names: 742
- srs_only_names: 8
- program_only_names: 140
- srs_missing_name_indices: []
- program_missing_name_indices: [0, 11, 28, 30]

以完整卫星名称精确匹配，大小写、空格与后缀均保留。空名称不参与交集。

字段比较为同名卫星下的值集合比较，不代表逐行匹配成功。原始值、重复行与字段间对应关系保留在两边 raw.json / raw.csv。频率只统一数值写法，不换算单位；须人工确认两边单位与频段条件。日期比较日历日期，原始时分秒保留。

ntc_id、notice_ntc_id、com_el_ntc_id 与 tgt_ntc_id 不自动合并。ID 值即使相同，也不能据此确认语义关系。检查 SRS executed.sql、notice_com_el_schema.csv，以及程序 backend/api.py 的 SELECT 别名、fetch_data() 合并和前端行绑定。已核查上传的 api.py：tgt_ntc_id 从 SNTrack 原样读取，未定义其业务引用含义；决议标记通过主表 ntc_id 合并。

可能原因仅作为待核查项：主表与 group 级粒度差异；SRS 每周副本与实时 SNS 时间差；程序合并 SNTrack/e-submission 及保留规则；Res156 与 station-class 条件未必等价；网页默认 TypeOfSubmission/Status/日期筛选；缺失字段。未据此判定任何一边错误。

输出：satellite_presence.csv 为两边独有/共有名称；field_mapping.csv 为映射；field_comparison.csv 为全量字段比较；review_required.csv 为待核查项。
