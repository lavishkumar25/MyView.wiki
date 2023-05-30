CREATE  VIEW `del` AS select greatest(str_to_date(coalesce(`agent_cdr`.`wrapupstart`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s'),str_to_date(coalesce(`agent_cdr`.`callend`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s')) AS `max_time` from `agent_cdr`;

CREATE  VIEW `TOT_CALL_CNT_TEST` AS select count(1) AS `TOTAL`,`agent_cdr`.`agentid` AS `Agentid`,`agent_cdr`.`queueid` AS `queueid` from `agent_cdr` where `agent_cdr`.`agentid` <> 0 and cast(`agent_cdr`.`calldate` as date) = curdate() and `agent_cdr`.`disposition` = 'ANSWERED' group by `agent_cdr`.`queueid`,`agent_cdr`.`agentid`;

CREATE  VIEW `VW_ABANDONED_CALL` AS select `queuecalls`.`queueid` AS `queueid`,count(1) AS `ABANDONED_CALL` from `queuecalls` where cast(`queuecalls`.`calldate` as date) = curdate() and `queuecalls`.`abandoned` = 'TRUE' group by `queuecalls`.`queueid`;

CREATE  VIEW `VW_AGENT_READY` AS select `A`.`agentid` AS `AGENT`,max(timediff(current_timestamp(),greatest(str_to_date(coalesce(`B`.`udpated_at`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s'),str_to_date(coalesce(`A`.`callend`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s')))) AS `Time Duration` from (`agent_cdr` `A` join `queue_agent_status` `B` on(`A`.`agentid` = `B`.`agentid`)) where cast(`A`.`callend` as date) = curdate() and !(`A`.`agentid` in (select `VW_PAUSE_AGENT`.`agentid` from `VW_PAUSE_AGENT`)) and `A`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) and `A`.`agentid` in (select `queue_agent_status`.`agentid` from `queue_agent_status` where `queue_agent_status`.`type` = 'RESUME' and `queue_agent_status`.`status` = 'UNPAUSED');

CREATE  VIEW `VW_AGENT_REALTIME_STATUS` AS select `T1`.`agentid` AS `agentid`,`T1`.`queueid` AS `queueid`,`T1`.`status` AS `status`,`T1`.`type` AS `type`,`T1`.`type_detial` AS `type_detial`,`T2`.`campid` AS `campid`,`T2`.`inboundcaller_hangup` AS `inboundcaller_hangup`,`T2`.`external_hangup` AS `external_hangup`,`T2`.`createdat` AS `createdat`,`T2`.`updatedat` AS `updatedat` from (`queue_agent_status` `T1` left join `VW_dialer_hangup` `T2` on(`T1`.`queueid` = `T2`.`asterisk_queue_id` and `T1`.`agentid` = `T2`.`agentid` and `T2`.`external_hangup` = '0'));

CREATE  VIEW `VW_AGENT_WISE_DURATION` AS select `A`.`AGENT` AS `AGENT`,`A`.`queueid` AS `queueid`,`A`.`STATUS` AS `STATUS`,min(`A`.`DURATION`) AS `DURATION` from (select `A`.`agentid` AS `AGENT`,`A`.`queueid` AS `queueid`,'READY' AS `STATUS`,case when `A`.`type` = 'login' and `A`.`status` = 'ADDED' and cast(str_to_date(`A`.`datentime`,'%Y-%m-%d %H:%i:%s') as date) = curdate() then timediff(current_timestamp(),greatest(str_to_date(coalesce(`A`.`datentime`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s'),str_to_date(coalesce(`R`.`callend`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s'),str_to_date(coalesce(`E`.`WRAP`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s'))) when `A`.`type` = 'RESUME' and `A`.`status` = 'UNPAUSED' and cast(`A`.`udpated_at` as date) = curdate() then timediff(current_timestamp(),greatest(str_to_date(coalesce(`A`.`udpated_at`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s'),str_to_date(coalesce(`R`.`callend`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s'),str_to_date(coalesce(`E`.`WRAP`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s'))) else NULL end AS `DURATION` from ((((`asterisk`.`queue_agent_status` `A` left join `asterisk`.`VW_INCALL` `C` on(`A`.`agentid` = `C`.`agentid`)) left join `asterisk`.`agent_cdr` `R` on(`R`.`agentid` = `A`.`agentid`)) join `asterisk`.`ps_contacts` `D` on(`A`.`agentid` = `D`.`endpoint`)) left join `asterisk`.`VW_WRAP` `E` on(`E`.`agentid` = `A`.`agentid`)) where !(`A`.`agentid` in (select `VW_MINUS_LV`.`agentid` from `asterisk`.`VW_MINUS_LV`)) and cast(str_to_date(`A`.`datentime`,'%Y-%m-%d %H:%i:%s') as date) = curdate() group by `A`.`agentid` union all select `asterisk`.`queue_agent_status`.`agentid` AS `agentid`,`asterisk`.`queue_agent_status`.`queueid` AS `queueid`,'PAUSE' AS `STATUS`,timediff(current_timestamp(),`asterisk`.`queue_agent_status`.`udpated_at`) AS `DURATION` from `asterisk`.`queue_agent_status` where cast(`asterisk`.`queue_agent_status`.`datentime` as date) = curdate() and `asterisk`.`queue_agent_status`.`type` = 'PAUSE' group by `asterisk`.`queue_agent_status`.`agentid`,`asterisk`.`queue_agent_status`.`queueid` union all select `asterisk`.`agent_cdr`.`agentid` AS `agentid`,`asterisk`.`agent_cdr`.`queueid` AS `queueid`,'RINGING' AS `STATUS`,timediff(current_timestamp(),str_to_date(`asterisk`.`agent_cdr`.`calldate`,'%Y-%m-%d %H:%i:%s')) AS `DURATION` from `asterisk`.`agent_cdr` where `asterisk`.`agent_cdr`.`wrapupstart` is null and `asterisk`.`agent_cdr`.`callend` is null and `asterisk`.`agent_cdr`.`callanswer` is null and `asterisk`.`agent_cdr`.`calldate` is not null and `asterisk`.`agent_cdr`.`crmuuid` in (select `asterisk`.`queuecalls`.`crmuuid` from `asterisk`.`queuecalls` where `asterisk`.`queuecalls`.`endcall` is null) and `asterisk`.`agent_cdr`.`agentid` in (select `asterisk`.`ps_contacts`.`endpoint` from `asterisk`.`ps_contacts`) group by `asterisk`.`agent_cdr`.`agentid`,`asterisk`.`agent_cdr`.`queueid` union all select `asterisk`.`agent_cdr`.`agentid` AS `agentid`,`asterisk`.`agent_cdr`.`queueid` AS `queueid`,'WRAPUP' AS `STATUS`,timediff(current_timestamp(),str_to_date(`asterisk`.`agent_cdr`.`wrapupstart`,'%Y-%m-%d %H:%i:%s')) AS `DURATION` from `asterisk`.`agent_cdr` where `asterisk`.`agent_cdr`.`wrapupstart` is not null and `asterisk`.`agent_cdr`.`callend` is null and cast(`asterisk`.`agent_cdr`.`wrapupstart` as date) = curdate() and `asterisk`.`agent_cdr`.`agentid` in (select `asterisk`.`ps_contacts`.`endpoint` from `asterisk`.`ps_contacts`) group by `asterisk`.`agent_cdr`.`agentid`,`asterisk`.`agent_cdr`.`queueid` union all select `asterisk`.`agent_cdr`.`agentid` AS `agentid`,`asterisk`.`agent_cdr`.`queueid` AS `queueid`,'IN_CALL' AS `STATUS`,timediff(current_timestamp(),str_to_date(`asterisk`.`agent_cdr`.`calldate`,'%Y-%m-%d %H:%i:%s')) AS `DURATION` from `asterisk`.`agent_cdr` where `asterisk`.`agent_cdr`.`wrapupstart` is null and `asterisk`.`agent_cdr`.`callend` is null and `asterisk`.`agent_cdr`.`callanswer` is not null and `asterisk`.`agent_cdr`.`crmuuid` in (select `asterisk`.`queuecalls`.`crmuuid` from `asterisk`.`queuecalls` where `asterisk`.`queuecalls`.`endcall` is null) and `asterisk`.`agent_cdr`.`agentid` in (select `asterisk`.`ps_contacts`.`endpoint` from `asterisk`.`ps_contacts`) group by `asterisk`.`agent_cdr`.`agentid`,`asterisk`.`agent_cdr`.`queueid`) `A` group by `A`.`AGENT`;

CREATE  VIEW `VW_AGENT_WISE_DURATIONN` AS select `A`.`agentid` AS `AGENT`,`A`.`queueid` AS `queueid`,'READY' AS `STATUS`,case when `B`.`type` = 'login' and `B`.`status` = 'ADDED' then max(timediff(current_timestamp(),greatest(str_to_date(coalesce(`B`.`datentime`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s'),str_to_date(coalesce(`C`.`calldate`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s')))) else max(timediff(current_timestamp(),greatest(str_to_date(coalesce(`B`.`udpated_at`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s'),str_to_date(coalesce(`A`.`callend`,'1970-01-01 00:00:00'),'%Y-%m-%d %H:%i:%s')))) end AS `DURATION` from ((`agent_cdr` `A` join `queue_agent_status` `B` on(`A`.`agentid` = `B`.`agentid`)) join `agent_cdr` `C` on(`A`.`agentid` = `C`.`agentid`)) where `A`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) and `A`.`agentid` in (select `queue_agent_status`.`agentid` from `queue_agent_status` where `queue_agent_status`.`type` in ('RESUME','login') and `queue_agent_status`.`status` in ('UNPAUSED','ADDED')) and `C`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `A`.`agentid`,`A`.`queueid`,'READY' union all select `queue_agent_status`.`agentid` AS `agentid`,`queue_agent_status`.`queueid` AS `queueid`,'PAUSE' AS `STATUS`,timediff(current_timestamp(),`queue_agent_status`.`udpated_at`) AS `DURATION` from `queue_agent_status` where cast(`queue_agent_status`.`datentime` as date) = curdate() and `queue_agent_status`.`type` = 'PAUSE' group by `queue_agent_status`.`agentid`,`queue_agent_status`.`queueid` union all select `agent_cdr`.`agentid` AS `agentid`,`agent_cdr`.`queueid` AS `queueid`,'RINGING' AS `STATUS`,curtime() - str_to_date(`agent_cdr`.`calldate`,'%H-%i-%s') AS `DURATION` from `agent_cdr` where `agent_cdr`.`wrapupstart` is null and `agent_cdr`.`callend` is null and `agent_cdr`.`callanswer` is null and `agent_cdr`.`calldate` is not null and `agent_cdr`.`crmuuid` in (select `queuecalls`.`crmuuid` from `queuecalls` where `queuecalls`.`endcall` is null) and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`agentid`,`agent_cdr`.`queueid` union all select `agent_cdr`.`agentid` AS `agentid`,`agent_cdr`.`queueid` AS `queueid`,'WRAPUP' AS `STATUS`,timediff(current_timestamp(),str_to_date(`agent_cdr`.`wrapupstart`,'%Y-%m-%d %H:%i:%s')) AS `DURATION` from `agent_cdr` where `agent_cdr`.`wrapupstart` is not null and `agent_cdr`.`callend` is null and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`agentid`,`agent_cdr`.`queueid` union all select `agent_cdr`.`agentid` AS `agentid`,`agent_cdr`.`queueid` AS `queueid`,'IN_CALL' AS `STATUS`,timediff(current_timestamp(),str_to_date(`agent_cdr`.`calldate`,'%Y-%m-%d %H:%i:%s')) AS `DURATION` from `agent_cdr` where `agent_cdr`.`wrapupstart` is null and `agent_cdr`.`callend` is null and `agent_cdr`.`callanswer` is not null and `agent_cdr`.`crmuuid` in (select `queuecalls`.`crmuuid` from `queuecalls` where `queuecalls`.`endcall` is null) and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`agentid`,`agent_cdr`.`queueid`;

CREATE  VIEW `VW_ANSWER_CALL` AS select count(1) AS `ANSWRED_CALLS`,`agent_cdr`.`queueid` AS `queueid` from `agent_cdr` where cast(`agent_cdr`.`calldate` as date) = curdate() and `agent_cdr`.`disposition` = 'ANSWERED' group by `agent_cdr`.`queueid`;

CREATE  VIEW `VW_CALL_TYP_GRP_CALL` AS select `queuecalls`.`queueid` AS `queueid`,`queuecalls`.`calltype` AS `Calltype`,count(1) AS `CALL_TYP_GRP_CALL` from `queuecalls` where cast(`queuecalls`.`calldate` as date) = curdate() and `queuecalls`.`endcall` is not null group by `queuecalls`.`queueid`,`queuecalls`.`calltype`;

CREATE  VIEW `VW_dialer_hangup` AS select `dialer_hangup`.`custid` AS `custid`,`dialer_hangup`.`campid` AS `campid`,`dialer_hangup`.`asterisk_queue_id` AS `asterisk_queue_id`,`dialer_hangup`.`asterisk_queue_name` AS `asterisk_queue_name`,`dialer_hangup`.`agentid` AS `agentid`,`dialer_hangup`.`createdat` AS `createdat`,`dialer_hangup`.`phone` AS `phone`,`dialer_hangup`.`inboundcaller` AS `inboundcaller`,`dialer_hangup`.`inboundcaller_hangup` AS `inboundcaller_hangup`,`dialer_hangup`.`clientid` AS `clientid`,`dialer_hangup`.`external_hangup` AS `external_hangup`,`dialer_hangup`.`crmuuid` AS `crmuuid`,`dialer_hangup`.`updatedat` AS `updatedat` from `dialer_hangup` where '0' = '0' and cast(`dialer_hangup`.`createdat` as date) = curdate();

CREATE  VIEW `VW_HANGUP_STATUS` AS select `T1`.`agentid` AS `agentid`,`T1`.`queueid` AS `queueid`,`T1`.`status` AS `status`,`T2`.`inboundcaller` AS `inboundcaller`,`T1`.`type` AS `type`,`T1`.`type_detial` AS `type_detial`,`T2`.`campid` AS `campid`,`T2`.`inboundcaller_hangup` AS `inboundcaller_hangup`,`T2`.`external_hangup` AS `external_hangup`,`T2`.`createdat` AS `createdat`,`T2`.`updatedat` AS `updatedat` from (`queue_agent_status` `T1` left join `VW_dialer_hangup` `T2` on(`T1`.`queueid` = `T2`.`asterisk_queue_id` and `T1`.`agentid` = `T2`.`agentid`)) order by `T2`.`createdat` desc;

CREATE  VIEW `VW_IN_CALL_AGENT` AS select `agent_cdr`.`agentid` AS `agentid`,`agent_cdr`.`queueid` AS `queueid`,timediff(current_timestamp(),str_to_date(`agent_cdr`.`calldate`,'%Y-%m-%d %H:%i:%s')) AS `IN_CALL` from `agent_cdr` where `agent_cdr`.`wrapupstart` is null and `agent_cdr`.`callend` is null and `agent_cdr`.`callanswer` is not null and `agent_cdr`.`crmuuid` in (select `queuecalls`.`crmuuid` from `queuecalls` where `queuecalls`.`endcall` is null) and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`agentid`,`agent_cdr`.`queueid`;

CREATE  VIEW `VW_IN_CALL_CNT` AS select `agent_cdr`.`queueid` AS `queueid`,count(1) AS `IN_CALL` from `agent_cdr` where `agent_cdr`.`wrapupstart` is null and `agent_cdr`.`callend` is null and `agent_cdr`.`callanswer` is not null and `agent_cdr`.`crmuuid` in (select `queuecalls`.`crmuuid` from `queuecalls` where `queuecalls`.`endcall` is null) and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`queueid`;

CREATE  VIEW `VW_INCALL` AS select `agent_cdr`.`agentid` AS `agentid`,`agent_cdr`.`queueid` AS `queueid`,str_to_date(`agent_cdr`.`calldate`,'%Y-%m-%d %H:%i:%s') AS `IN_CALL` from `agent_cdr` where `agent_cdr`.`wrapupstart` is null and `agent_cdr`.`callend` is null and `agent_cdr`.`callanswer` is not null and `agent_cdr`.`crmuuid` in (select `queuecalls`.`crmuuid` from `queuecalls` where `queuecalls`.`endcall` is null) and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`agentid`,`agent_cdr`.`queueid`;

CREATE  VIEW `VW_LATEST_DIALER_HANGUP` AS select `dialer_hangup`.`agentid` AS `agentid`,`dialer_hangup`.`asterisk_queue_id` AS `asterisk_queue_id`,max(`dialer_hangup`.`createdat`) AS `createdat` from `dialer_hangup` group by `dialer_hangup`.`agentid`,`dialer_hangup`.`asterisk_queue_id` order by max(`dialer_hangup`.`createdat`) desc;

CREATE  VIEW `vw_latest_unique_hangup` AS select `T1`.`custid` AS `custid`,`T1`.`campid` AS `campid`,`T1`.`asterisk_queue_id` AS `asterisk_queue_id`,`T1`.`asterisk_queue_name` AS `asterisk_queue_name`,`T1`.`agentid` AS `agentid`,`T1`.`createdat` AS `createdat`,`T1`.`phone` AS `phone`,`T1`.`inboundcaller` AS `inboundcaller`,`T1`.`inboundcaller_hangup` AS `inboundcaller_hangup`,`T1`.`clientid` AS `clientid`,`T1`.`external_hangup` AS `external_hangup`,`T1`.`crmuuid` AS `crmuuid`,`T1`.`updatedat` AS `updatedat` from (`VW_dialer_hangup` `T1` join `VW_LATEST_DIALER_HANGUP` `T2` on(`T2`.`agentid` = `T1`.`agentid` and `T2`.`asterisk_queue_id` = `T1`.`asterisk_queue_id` and `T2`.`createdat` = `T1`.`createdat`));

CREATE  VIEW `VW_LIVE_AGENT_STATUS` AS select `A`.`campid` AS `Campid`,`C`.`queue_name` AS `CAMP_NAME`,'SessionID' AS `SESSION`,`A`.`agentid` AS `agentid`,'USerName' AS `USerName`,`E`.`STATUS` AS `STATUS`,case when `A`.`agentid` = `E`.`AGENT` then `E`.`DURATION` else '0' end AS `MM:SS`,ifnull(`B`.`TOTAL_CALL`,0) AS `TOTAL CALLS`,'Source' AS `SOURCE`,'Dialed_PHONE' AS `DIAL_PHONE`,'IN-GROUP' AS `IN_GROUP`,'CALL-STATE' AS `CALL_STATE` from (((`asterisk`.`cdrdb` `A` left join `asterisk`.`VW_TOT_AGENT_CALL` `B` on(`A`.`agentid` = `B`.`agentid`)) join `asterisk`.`queues` `C` on(`A`.`queueid` = `C`.`name`)) join `asterisk`.`VW_AGENT_WISE_DURATION` `E` on(`A`.`agentid` = `E`.`AGENT`)) where `A`.`agentid` in (select `asterisk`.`ps_contacts`.`endpoint` from `asterisk`.`ps_contacts`) group by `A`.`agentid`;

CREATE  VIEW `VW_LIVE_CALL` AS select `queuecalls`.`queueid` AS `queueid`,count(1) AS `LIVE_CALL` from `queuecalls` where cast(`queuecalls`.`calldate` as date) = curdate() and `queuecalls`.`endcall` is null group by `queuecalls`.`queueid`;

CREATE  VIEW `VW_LOGIN_AGENT_CNT` AS select count(1) AS `TOTAL_LOGIN_AGENT`,`queue_agent_status`.`queueid` AS `queueid` from `queue_agent_status` where cast(`queue_agent_status`.`datentime` as date) = curdate() and `queue_agent_status`.`type` = 'login' and `queue_agent_status`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `queue_agent_status`.`queueid`;

CREATE  VIEW `VW_MINUS_LV` AS select `agent_cdr`.`agentid` AS `agentid` from `agent_cdr` where cast(`agent_cdr`.`wrapupstart` as date) = curdate() and `agent_cdr`.`wrapupstart` is not null and `agent_cdr`.`callend` is null and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`agentid` union all select `agent_cdr`.`agentid` AS `agentid` from `agent_cdr` where `agent_cdr`.`wrapupstart` is null and `agent_cdr`.`callend` is null and `agent_cdr`.`callanswer` is not null and `agent_cdr`.`crmuuid` in (select `queuecalls`.`crmuuid` from `queuecalls` where `queuecalls`.`endcall` is null) and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`agentid` union all select `agent_cdr`.`agentid` AS `agentid` from `agent_cdr` where `agent_cdr`.`wrapupstart` is null and `agent_cdr`.`callend` is null and `agent_cdr`.`callanswer` is null and `agent_cdr`.`calldate` is not null and `agent_cdr`.`crmuuid` in (select `queuecalls`.`crmuuid` from `queuecalls` where `queuecalls`.`endcall` is null) and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`agentid`,`agent_cdr`.`queueid` union all select `queue_agent_status`.`agentid` AS `agentid` from `queue_agent_status` where cast(`queue_agent_status`.`datentime` as date) = curdate() and `queue_agent_status`.`type` = 'PAUSE' group by `queue_agent_status`.`agentid`,`queue_agent_status`.`queueid`;

CREATE  VIEW `VW_MISS_CALL` AS select count(1) AS `MISS_CALL_COUNT`,`agent_cdr`.`agentid` AS `Agentid`,`agent_cdr`.`queueid` AS `queueid` from `agent_cdr` where `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) and cast(`agent_cdr`.`calldate` as date) = curdate() and `agent_cdr`.`disposition` <> 'ANSWERED' group by `agent_cdr`.`queueid`,`agent_cdr`.`agentid`;

CREATE  VIEW `VW_PAUSE_AGENT` AS select `queue_agent_status`.`agentid` AS `agentid`,`queue_agent_status`.`queueid` AS `queueid`,timediff(current_timestamp(),`queue_agent_status`.`udpated_at`) AS `Pause` from `queue_agent_status` where cast(`queue_agent_status`.`datentime` as date) = curdate() and `queue_agent_status`.`type` = 'PAUSE' group by `queue_agent_status`.`agentid`,`queue_agent_status`.`queueid`;

CREATE  VIEW `VW_PAUSE_AGENT_CNT` AS select count(1) AS `PAUSE_AGENT_CNT`,`queue_agent_status`.`queueid` AS `queueid` from `queue_agent_status` where cast(`queue_agent_status`.`datentime` as date) = curdate() and `queue_agent_status`.`type` = 'PAUSE' group by `queue_agent_status`.`queueid`;

CREATE  VIEW `VW_READY_AGENT_CNT` AS select `A`.`queueid` AS `queueid`,count(1) AS `AGENT_READY_COUNT` from (`agent_cdr` `A` join `queue_agent_status` `B` on(`A`.`agentid` = `B`.`agentid`)) where cast(`A`.`callend` as date) = curdate() and !(`A`.`agentid` in (select `VW_PAUSE_AGENT`.`agentid` from `VW_PAUSE_AGENT`)) and `A`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) and `A`.`agentid` in (select `queue_agent_status`.`agentid` from `queue_agent_status` where `queue_agent_status`.`type` = 'RESUME' and `queue_agent_status`.`status` = 'UNPAUSED') group by `A`.`queueid`;

CREATE  VIEW `VW_RINGING_CALL` AS select `agent_cdr`.`agentid` AS `agentid`,`agent_cdr`.`queueid` AS `queueid`,timediff(current_timestamp(),str_to_date(`agent_cdr`.`calldate`,'%Y-%m-%d %H:%i:%s')) AS `RINGING` from `agent_cdr` where `agent_cdr`.`wrapupstart` is null and `agent_cdr`.`callend` is null and `agent_cdr`.`callanswer` is null and `agent_cdr`.`calldate` is not null and `agent_cdr`.`crmuuid` in (select `queuecalls`.`crmuuid` from `queuecalls` where `queuecalls`.`endcall` is null) and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`agentid`,`agent_cdr`.`queueid`;

CREATE  VIEW `VW_TOT_AGENT_CALL` AS select `agent_cdr`.`queueid` AS `queueid`,`agent_cdr`.`agentid` AS `agentid`,count(1) AS `TOTAL_CALL` from `agent_cdr` where cast(`agent_cdr`.`calldate` as date) = curdate() group by `agent_cdr`.`queueid`,`agent_cdr`.`agentid`;

CREATE  VIEW `VW_TOT_RINGING_CNT` AS select `agent_cdr`.`queueid` AS `queueid`,count(1) AS `RINGING_CALL` from `agent_cdr` where `agent_cdr`.`wrapupstart` is null and `agent_cdr`.`callend` is null and `agent_cdr`.`callanswer` is null and `agent_cdr`.`calldate` is not null and `agent_cdr`.`crmuuid` in (select `queuecalls`.`crmuuid` from `queuecalls` where `queuecalls`.`endcall` is null) and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`queueid`;

CREATE  VIEW `VW_TOT_TODAY_CALL` AS select `queuecalls`.`queueid` AS `queueid`,count(1) AS `TODAY_TOTAL_CALL` from `queuecalls` where cast(`queuecalls`.`calldate` as date) = curdate() group by `queuecalls`.`queueid`;

CREATE  VIEW `VW_WRAP` AS select `agent_cdr`.`agentid` AS `agentid`,`agent_cdr`.`queueid` AS `queueid`,'WRAPUP' AS `STATUS`,max(str_to_date(`agent_cdr`.`callend`,'%Y-%m-%d %H:%i:%s')) AS `WRAP` from `agent_cdr` where cast(`agent_cdr`.`wrapupstart` as date) = curdate() and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`agentid`;

CREATE  VIEW `VW_WRAPUP_CALL` AS select `agent_cdr`.`agentid` AS `agentid`,`agent_cdr`.`queueid` AS `queueid`,timediff(current_timestamp(),str_to_date(`agent_cdr`.`wrapupstart`,'%Y-%m-%d %H:%i:%s')) AS `WrapUP` from `agent_cdr` where `agent_cdr`.`wrapupstart` is not null and `agent_cdr`.`callend` is null and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`agentid`,`agent_cdr`.`queueid`;

CREATE  VIEW `VW_WRAPUP_CALL_CNT` AS select `agent_cdr`.`queueid` AS `queueid`,count(1) AS `WrapUP` from `agent_cdr` where `agent_cdr`.`wrapupstart` is not null and `agent_cdr`.`callend` is null and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`queueid`;

CREATE  VIEW `VWS_ABANDONED_CALL_CNT` AS select `queuecalls`.`queueid` AS `queueid`,count(1) AS `CNT` from `queuecalls` where cast(`queuecalls`.`calldate` as date) = curdate() and `queuecalls`.`abandoned` = 'TRUE' group by `queuecalls`.`queueid`;

CREATE  VIEW `VWS_ANSWER_CALL_CNT` AS select `agent_cdr`.`queueid` AS `queueid`,count(1) AS `CNT` from `agent_cdr` where cast(`agent_cdr`.`calldate` as date) = curdate() and `agent_cdr`.`callanswer` is not null group by `agent_cdr`.`queueid`;

CREATE  VIEW `VWS_CALL_TYP_GRP_CALL_CNT` AS select `queuecalls`.`queueid` AS `queueid`,`queuecalls`.`calltype` AS `Calltype`,count(1) AS `CNT` from `queuecalls` where cast(`queuecalls`.`calldate` as date) = curdate() and `queuecalls`.`calltype` = 'botcall' and `queuecalls`.`endcall` is not null group by `queuecalls`.`queueid`,`queuecalls`.`calltype`;

CREATE  VIEW `VWS_IN_CALL_CNT` AS select `agent_cdr`.`queueid` AS `queueid`,count(1) AS `CNT` from `agent_cdr` where `agent_cdr`.`wrapupstart` is null and `agent_cdr`.`callend` is null and `agent_cdr`.`callanswer` is not null and `agent_cdr`.`crmuuid` in (select `queuecalls`.`crmuuid` from `queuecalls` where `queuecalls`.`endcall` is null) and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`queueid`;

CREATE  VIEW `VWS_INBOUND_CALLS_CNT` AS select `queuecalls`.`queueid` AS `queueid`,count(1) AS `CNT` from `queuecalls` where cast(`queuecalls`.`calldate` as date) = curdate() and `queuecalls`.`calltype` in ('direct-inbound','') group by `queuecalls`.`queueid`;

CREATE  VIEW `VWS_LIVE_CALL_CNT` AS select `queuecalls`.`queueid` AS `queueid`,count(1) AS `CNT` from `queuecalls` where cast(`queuecalls`.`calldate` as date) = curdate() and `queuecalls`.`endcall` is null and `queuecalls`.`crmuuid` in (select `cdrdb`.`crmuuid` from `cdrdb` where `cdrdb`.`agentid` = '' and cast(`cdrdb`.`customer_enter_in_system` as date) = curdate()) group by `queuecalls`.`queueid`;

CREATE  VIEW `VWS_LOGIN_AGENT_CNT` AS select `queue_agent_status`.`queueid` AS `queueid`,count(0) AS `CNT` from `queue_agent_status` where cast(`queue_agent_status`.`datentime` as date) = curdate() and `queue_agent_status`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `queue_agent_status`.`queueid`;

CREATE  VIEW `VWS_PAUSE_AGENT_CNT` AS select count(1) AS `CNT`,`queue_agent_status`.`queueid` AS `queueid` from `queue_agent_status` where cast(`queue_agent_status`.`datentime` as date) = curdate() and `queue_agent_status`.`type` = 'PAUSE' and `queue_agent_status`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `queue_agent_status`.`queueid`;

CREATE  VIEW `VWS_READY_AGENT_CNT` AS select `t1`.`queueid` AS `queueid`,`t1`.`count_query1` - ifnull(`t2`.`count_query2`,0) AS `CNT` from (((select `asterisk`.`queue_agent_status`.`queueid` AS `queueid`,count(0) AS `count_query1` from `asterisk`.`queue_agent_status` where `asterisk`.`queue_agent_status`.`type` <> 'PAUSE' and `asterisk`.`queue_agent_status`.`agentid` in (select `asterisk`.`ps_contacts`.`endpoint` from `asterisk`.`ps_contacts`) group by `asterisk`.`queue_agent_status`.`queueid`)) `t1` left join (select `asterisk`.`agent_cdr`.`queueid` AS `queueid`,count(0) AS `count_query2` from `asterisk`.`agent_cdr` where `asterisk`.`agent_cdr`.`callend` is null and cast(str_to_date(`asterisk`.`agent_cdr`.`calldate`,'%Y-%m-%d') as date) = curdate() and `asterisk`.`agent_cdr`.`agentid` in (select `asterisk`.`ps_contacts`.`endpoint` from `asterisk`.`ps_contacts`) group by `asterisk`.`agent_cdr`.`queueid`) `t2` on(`t1`.`queueid` = `t2`.`queueid`));

CREATE  VIEW `VWS_READY_AGENT_CNT_OLD` AS select `A`.`queueid` AS `queueid`,count(1) AS `CNT` from (`agent_cdr` `A` join `queue_agent_status` `B` on(`A`.`agentid` = `B`.`agentid`)) where cast(`A`.`callend` as date) = curdate() and !(`A`.`agentid` in (select `VW_PAUSE_AGENT`.`agentid` from `VW_PAUSE_AGENT`)) and `A`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) and `A`.`agentid` in (select `queue_agent_status`.`agentid` from `queue_agent_status` where `queue_agent_status`.`type` = 'RESUME' and `queue_agent_status`.`status` = 'UNPAUSED') group by `A`.`queueid`;

CREATE  VIEW `VWS_TOT_AGENT_CALL_CNT` AS select `agent_cdr`.`queueid` AS `queueid`,count(0) AS `CNT` from `agent_cdr` where cast(`agent_cdr`.`calldate` as date) = curdate() group by `agent_cdr`.`queueid`;

CREATE  VIEW `VWS_TOT_CALL_CNT` AS select `cdrdb`.`queueid` AS `queueid`,count(0) AS `CNT` from `cdrdb` where cast(`cdrdb`.`customer_enter_in_system` as date) = curdate() group by `cdrdb`.`queueid`;

CREATE  VIEW `VWS_TOT_CALLS_WAIT_FOR_AGENT_CNT` AS select `cdr`.`agentid` AS `queueid`,count(1) AS `CNT` from (`cdrdb` `cdr` join `queuecalls` `qcalls` on(`cdr`.`crmuuid` = `qcalls`.`crmuuid` and `cdr`.`queueid` = `qcalls`.`queueid`)) where cast(`cdr`.`customer_enter_in_system` as date) = curdate() and `cdr`.`agentid` is null group by `cdr`.`queueid`;

CREATE  VIEW `VWS_TOT_RINGING_CNT` AS select `agent_cdr`.`queueid` AS `queueid`,count(1) AS `CNT` from `agent_cdr` where `agent_cdr`.`wrapupstart` is null and `agent_cdr`.`callend` is null and `agent_cdr`.`callanswer` is null and `agent_cdr`.`calldate` is not null and `agent_cdr`.`crmuuid` in (select `queuecalls`.`crmuuid` from `queuecalls` where `queuecalls`.`endcall` is null) and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`queueid`;

CREATE  VIEW `VWS_TOT_TODAY_CALL_CNT` AS select `queuecalls`.`queueid` AS `queueid`,count(1) AS `CNT` from `queuecalls` where cast(`queuecalls`.`calldate` as date) = curdate() group by `queuecalls`.`queueid`;

CREATE  VIEW `VWS_WRAPUP_CALL_CNT` AS select `agent_cdr`.`queueid` AS `queueid`,count(1) AS `CNT` from `agent_cdr` where `agent_cdr`.`wrapupstart` is not null and `agent_cdr`.`callend` is null and cast(`agent_cdr`.`calldate` as date) = curdate() and `agent_cdr`.`agentid` in (select `ps_contacts`.`endpoint` from `ps_contacts`) group by `agent_cdr`.`queueid`;



 Drop View Veeda.VW_AGENT_PERFORMANCE
 Create view Veeda.VW_AGENT_PERFORMANCE
as
Select 
B.agentid,
F.user_name,
(to_timestamp(B.customer_enter_in_system::text, 'YY-MM-DD HH24:MI:SS'::text)::date)::TEXT as DATE,
(E.call_cnt)::TEXT TOTAL_CALLS,
(COALESCE((C.sum),'0'))::TEXT as TOTAL_LOGIN_TIME,
TO_CHAR((COALESCE((C.sum/C.Count),'0')),'HH24:MI:SS') as TOTAL_LOGIN_TIME_AVG,
(COALESCE((SUM((((('20' || B.customer_disconnected_at)::timestamp) at TIME ZONE 'UTC')::TIME)-
 (((('20' || B.customer_connect_wtih_agent)::timestamp) at TIME ZONE 'UTC')::TIME))),'0'))::TEXT as TOTAL_Talk_TIME,
(TO_CHAR((COALESCE((SUM((((('20' || B.customer_disconnected_at)::timestamp) at TIME ZONE 'UTC')::TIME)-
 (((('20' || B.customer_connect_wtih_agent)::timestamp) at TIME ZONE 'UTC')::TIME))/E.call_cnt),'0')),'HH24:MI:SS')::time(0)) as TOTAL_Talk_TIME_AVG,
(COALESCE((D.Pause),'0'))::TEXT as TOTAL_PAUSE_TIME,
(COALESCE((D.Pause/D.Count),'0'))::TEXT as TOTAL_PAUSE_TIME_AVG,
(COALESCE((SUM((((('20' || B.customer_connect_wtih_agent)::timestamp) at TIME ZONE 'UTC')::TIME)-
 (((('20' || B.agent_start_ringing)::timestamp) at TIME ZONE 'UTC')::TIME))),'0'))::TEXT as TOTAL_RINGING_TIME,
TO_CHAR((COALESCE((SUM((((('20' || B.customer_connect_wtih_agent)::timestamp) at TIME ZONE 'UTC')::TIME)-
 (((('20' || B.agent_start_ringing)::timestamp) at TIME ZONE 'UTC')::TIME))/E.call_cnt),'0')),'HH24:MI:SS') as TOTAL_RINGING_AVG, 		
(COALESCE((SUM(Case when (COALESCE(((((('20' || B.external_hangup_at)::timestamp) at TIME ZONE 'UTC')::TIME)-
 (((('20' || B.customer_disconnected_at)::timestamp) at TIME ZONE 'UTC')::TIME) ),'0')) = '00:00:00' then
 (COALESCE((((('20' || B.agent_free_at)::timestamp) at TIME ZONE 'UTC')::TIME)-
 (((('20' || B.customer_disconnected_at)::timestamp) at TIME ZONE 'UTC')::TIME) ,'0'))
 ELSE (COALESCE(((((('20' || B.external_hangup_at)::timestamp) at TIME ZONE 'UTC')::TIME)-
 (((('20' || B.customer_disconnected_at)::timestamp) at TIME ZONE 'UTC')::TIME)),'0')) END))::TEXT,'0')) as TOTAL_WRAPUP_TIME,
(TO_CHAR((COALESCE((Sum (Case when (COALESCE(((((('20' || B.external_hangup_at)::timestamp) at TIME ZONE 'UTC')::TIME)-
 (((('20' || B.customer_disconnected_at)::timestamp) at TIME ZONE 'UTC')::TIME) ),'0')) = '00:00:00' then
 (COALESCE((((('20' || B.agent_free_at)::timestamp) at TIME ZONE 'UTC')::TIME)-
 (((('20' || B.customer_disconnected_at)::timestamp) at TIME ZONE 'UTC')::TIME) ,'0'))
 ELSE (COALESCE(((((('20' || B.external_hangup_at)::timestamp) at TIME ZONE 'UTC')::TIME)-
 (((('20' || B.customer_disconnected_at)::timestamp) at TIME ZONE 'UTC')::TIME)),'0')) END) / (E.call_cnt)),'0')),'HH24:MI:SS')::time(0))::TEXT as TOTAL_WRAPUP_AVG
from Veeda.rt_bot_reporting_data_dlr B
LEFT Join veeda.VW_Login_logout_A C on C.DATEE=to_timestamp(B.customer_enter_in_system::text, 'YY-MM-DD HH24:MI:SS'::text)::date and C.agentid=B.agentid
Left Join veeda.VW_Pause_resume_A D on D.agentid=B.agentid and D.DATEE=to_timestamp(B.customer_enter_in_system::text, 'YY-MM-DD HH24:MI:SS'::text)::date
LEFT join veeda.VW_CALL_COUNTS E on E.agentid=B.agentid and contact_date :: DATE=to_timestamp(B.customer_enter_in_system::text, 'YY-MM-DD HH24:MI:SS'::text)::date
Join Veeda.T_user_master F on F.dlr_agent_id::TEXT=B.agentid
where to_timestamp(B.customer_enter_in_system::text, 'YY-MM-DD HH24:MI:SS'::text)::date=CURRENT_DATE
group by B.agentid,F.user_name,E.call_cnt,C.sum,C.sum/C.Count,D.Pause,D.Pause/D.Count,
to_timestamp(B.customer_enter_in_system::text, 'YY-MM-DD HH24:MI:SS'::text)::date;


-- View: veeda.vw_db_resp_smry

-- DROP VIEW veeda.vw_db_resp_smry;

CREATE OR REPLACE VIEW veeda.vw_db_resp_smry
 AS
 SELECT t_user_master.agent_did_no,
    t_user_master.user_id,
    sum(
        CASE
            WHEN t_call_h.resp_code::text = ANY (ARRAY['MESSAGE-GIVEN'::character varying::text, 'EXPECTED'::character varying::text]) THEN 1
            ELSE 0
        END) AS positive,
    sum(
        CASE
            WHEN t_call_h.resp_code::text = ANY (ARRAY['NOT-ELIGIBLE'::character varying::text, 'PERMANENT-REJECTED'::character varying::text, 'NOT-EXPECTED'::character varying::text, 'PERMANENT-REJECTED'::character varying::text, 'SERVICE-STOPPED'::character varying::text]) THEN 1
            ELSE 0
        END) AS negative,
    sum(
        CASE
            WHEN t_call_h.resp_code::text = ANY (ARRAY['PERMANENT-REJECTED'::character varying::text, 'RINGING'::character varying::text, 'OUT-OF-NETWORK'::character varying::text, 'CALL-AFTER'::character varying::text, 'SWITCH-OFF'::character varying::text]) THEN 1
            ELSE 0
        END) AS neutral,
    sum(
        CASE
            WHEN t_call_h.resp_code::text = ANY (ARRAY['MESSAGE-GIVEN'::character varying::text, 'EXPECTED'::character varying::text]) THEN 1
            ELSE 0
        END) + sum(
        CASE
            WHEN t_call_h.resp_code::text = ANY (ARRAY['NOT-ELIGIBLE'::character varying::text, 'PERMANENT-REJECTED'::character varying::text, 'NOT-EXPECTED'::character varying::text, 'PERMANENT-REJECTED'::character varying::text, 'SERVICE-STOPPED'::character varying::text]) THEN 1
            ELSE 0
        END) + sum(
        CASE
            WHEN t_call_h.resp_code::text = ANY (ARRAY['PERMANENT-REJECTED'::character varying::text, 'RINGING'::character varying::text, 'OUT-OF-NETWORK'::character varying::text, 'CALL-AFTER'::character varying::text, 'SWITCH-OFF'::character varying::text]) THEN 1
            ELSE 0
        END) AS grand_total
   FROM veeda.t_call_h
     JOIN veeda.t_user_master ON t_call_h.contact_by::text = t_user_master.user_id::text
  WHERE t_call_h.contact_date = CURRENT_DATE
  GROUP BY t_user_master.user_id, t_user_master.agent_did_no;

ALTER TABLE veeda.vw_db_resp_smry
    OWNER TO ucrmdlr;


	
	
	-- View: veeda.vw_inbound_cnt

-- DROP VIEW veeda.vw_inbound_cnt;

CREATE OR REPLACE VIEW veeda.vw_inbound_cnt
 AS
 SELECT to_timestamp(a.customer_enter_in_system::text, 'YY-MM-DD HH24:MI:SS'::text)::date AS date,
    sum(
        CASE
            WHEN a.agentid IS NOT NULL THEN 1
            ELSE 0
        END) AS inbound
   FROM veeda.rt_bot_reporting_data_dlr a
     LEFT JOIN veeda.t_call_h h ON a.custid = "substring"(h.cust_id::text, POSITION(('V'::text) IN (h.cust_id)), 8)
  WHERE a.calltype::text = ANY (ARRAY['direct-inbound'::text, ''::text])
  GROUP BY (to_timestamp(a.customer_enter_in_system::text, 'YY-MM-DD HH24:MI:SS'::text)::date)
  ORDER BY (to_timestamp(a.customer_enter_in_system::text, 'YY-MM-DD HH24:MI:SS'::text)::date) DESC;

ALTER TABLE veeda.vw_inbound_cnt
    OWNER TO ucrmdlr;


	
	-- View: veeda.vw_login_logout_a

-- DROP VIEW veeda.vw_login_logout_a;

CREATE OR REPLACE VIEW veeda.vw_login_logout_a
 AS
 SELECT c.agentid,
    count(1) AS count,
    c.datee,
    sum(c.abc) AS sum
   FROM ( SELECT logout.agentid,
            logout.to_timestamp AS datee,
            logout.logout - login.login AS abc
           FROM ( SELECT to_timestamp(t_agent_events_logs.datentime::text, 'YY-MM-DD HH24:MI:SS'::text)::date AS to_timestamp,
                    t_agent_events_logs.agentid,
                    (('20'::text || t_agent_events_logs.datentime::text)::timestamp without time zone AT TIME ZONE 'UTC'::text)::time without time zone AS logout,
                    row_number() OVER (PARTITION BY t_agent_events_logs.agentid ORDER BY t_agent_events_logs.datentime) AS agsno
                   FROM veeda.t_agent_events_logs
                  WHERE t_agent_events_logs.type::text = 'logout'::text
                  ORDER BY t_agent_events_logs.datentime) logout
             JOIN ( SELECT to_timestamp(t_agent_events_logs.datentime::text, 'YY-MM-DD HH24:MI:SS'::text)::date AS to_timestamp,
                    t_agent_events_logs.agentid,
                    (('20'::text || t_agent_events_logs.datentime::text)::timestamp without time zone AT TIME ZONE 'UTC'::text)::time without time zone AS login,
                    row_number() OVER (PARTITION BY t_agent_events_logs.agentid ORDER BY t_agent_events_logs.datentime) AS agsno
                   FROM veeda.t_agent_events_logs
                  WHERE t_agent_events_logs.type::text = 'login'::text
                  ORDER BY t_agent_events_logs.datentime) login ON logout.agentid::text = login.agentid::text AND logout.to_timestamp = login.to_timestamp AND logout.agsno = login.agsno
          ORDER BY logout.to_timestamp DESC) c
  GROUP BY c.agentid, c.datee
  ORDER BY c.datee DESC;

ALTER TABLE veeda.vw_login_logout_a
    OWNER TO ucrmdlr;


	
	
	-- View: veeda.vw_pause_resume_a

-- DROP VIEW veeda.vw_pause_resume_a;

CREATE OR REPLACE VIEW veeda.vw_pause_resume_a
 AS
 SELECT c.agentid,
    count(1) AS count,
    c.datee,
    sum(c.abc) AS pause
   FROM ( SELECT resume.agentid,
            resume.to_timestamp AS datee,
            resume.resume - pause.pause AS abc
           FROM ( SELECT to_timestamp(t_agent_events_logs.datentime::text, 'YY-MM-DD HH24:MI:SS'::text)::date AS to_timestamp,
                    t_agent_events_logs.agentid,
                    (('20'::text || t_agent_events_logs.datentime::text)::timestamp without time zone AT TIME ZONE 'UTC'::text)::time without time zone AS resume,
                    row_number() OVER (PARTITION BY t_agent_events_logs.agentid ORDER BY t_agent_events_logs.datentime) AS agsno
                   FROM veeda.t_agent_events_logs
                  WHERE t_agent_events_logs.type::text = 'RESUME'::text
                  ORDER BY t_agent_events_logs.datentime) resume
             JOIN ( SELECT to_timestamp(t_agent_events_logs.datentime::text, 'YY-MM-DD HH24:MI:SS'::text)::date AS to_timestamp,
                    t_agent_events_logs.agentid,
                    (('20'::text || t_agent_events_logs.datentime::text)::timestamp without time zone AT TIME ZONE 'UTC'::text)::time without time zone AS pause,
                    row_number() OVER (PARTITION BY t_agent_events_logs.agentid ORDER BY t_agent_events_logs.datentime) AS agsno
                   FROM veeda.t_agent_events_logs
                  WHERE t_agent_events_logs.type::text = 'PAUSE'::text
                  ORDER BY t_agent_events_logs.datentime) pause ON resume.agentid::text = pause.agentid::text AND resume.to_timestamp = pause.to_timestamp AND resume.agsno = pause.agsno
          ORDER BY resume.to_timestamp DESC) c
  GROUP BY c.agentid, c.datee
  ORDER BY c.datee DESC;

ALTER TABLE veeda.vw_pause_resume_a
    OWNER TO ucrmdlr;


	
	
	
	
	-- View: veeda.vw_r_dump_data

-- DROP VIEW veeda.vw_r_dump_data;

CREATE OR REPLACE VIEW veeda.vw_r_dump_data
 AS
 SELECT vw_parse_rv_fd_json.requniqueid,
    vw_parse_rv_fd_json.campaign_id,
    vw_parse_rv_fd_json.sub_campaign_id,
    vw_parse_rv_fd_json.campaign_name,
    vw_parse_rv_fd_json.destination,
    vw_parse_rv_fd_json.starttime,
    vw_parse_rv_fd_json.answertime,
    vw_parse_rv_fd_json.endtime,
    vw_parse_rv_fd_json.duration,
    vw_parse_rv_fd_json.billableseconds,
    vw_parse_rv_fd_json.disposition,
    vw_parse_rv_fd_json.hangup_cause,
    vw_parse_rv_fd_json.error_code,
    vw_parse_rv_fd_json.hangupcausetxt,
    vw_parse_rv_fd_json.hangupcausesiptxt,
    vw_parse_rv_fd_json.agent_transfer_status,
    vw_parse_rv_fd_json.dtmf,
    vw_parse_rv_fd_json.userfield,
    vw_parse_rv_fd_json.user_response
   FROM veeda.vw_parse_rv_fd_json;

ALTER TABLE veeda.vw_r_dump_data
    OWNER TO ucrmdlr;


	-- View: veeda.vw_r_resp_smry

-- DROP VIEW veeda.vw_r_resp_smry;

CREATE OR REPLACE VIEW veeda.vw_r_resp_smry
 AS
 SELECT t_call_h.contact_date::text AS date,
    sum(
        CASE
            WHEN t_call_h.resp_code::text = ANY (ARRAY['MESSAGE-GIVEN'::character varying::text, 'EXPECTED'::character varying::text]) THEN 1
            ELSE 0
        END) AS positive,
    sum(
        CASE
            WHEN t_call_h.resp_code::text = ANY (ARRAY['NOT-ELIGIBLE'::character varying::text, 'PERMANENT-REJECTED'::character varying::text, 'NOT-EXPECTED'::character varying::text, 'PERMANENT-REJECTED'::character varying::text, 'SERVICE-STOPPED'::character varying::text]) THEN 1
            ELSE 0
        END) AS negative,
    sum(
        CASE
            WHEN t_call_h.resp_code::text = ANY (ARRAY['PERMANENT-REJECTED'::character varying::text, 'RINGING'::character varying::text, 'OUT-OF-NETWORK'::character varying::text, 'CALL-AFTER'::character varying::text, 'SWITCH-OFF'::character varying::text]) THEN 1
            ELSE 0
        END) AS nuteral,
    sum(
        CASE
            WHEN t_call_h.resp_code::text = ANY (ARRAY['MESSAGE-GIVEN'::character varying::text, 'EXPECTED'::character varying::text]) THEN 1
            ELSE 0
        END) + sum(
        CASE
            WHEN t_call_h.resp_code::text = ANY (ARRAY['NOT-ELIGIBLE'::character varying::text, 'PERMANENT-REJECTED'::character varying::text, 'NOT-EXPECTED'::character varying::text, 'PERMANENT-REJECTED'::character varying::text, 'SERVICE-STOPPED'::character varying::text]) THEN 1
            ELSE 0
        END) + sum(
        CASE
            WHEN t_call_h.resp_code::text = ANY (ARRAY['PERMANENT-REJECTED'::character varying::text, 'RINGING'::character varying::text, 'OUT-OF-NETWORK'::character varying::text, 'CALL-AFTER'::character varying::text, 'SWITCH-OFF'::character varying::text]) THEN 1
            ELSE 0
        END) AS grand_total
   FROM veeda.t_call_h
  GROUP BY t_call_h.contact_date;

ALTER TABLE veeda.vw_r_resp_smry
    OWNER TO ucrmdlr;


	
	-- View: veeda.vw_r_smry_bt_cnct

-- DROP VIEW veeda.vw_r_smry_bt_cnct;

CREATE OR REPLACE VIEW veeda.vw_r_smry_bt_cnct
 AS
 SELECT rt_bot_reporting_data.entry_date::date::text AS date,
    count(1) AS total,
    sum(
        CASE
            WHEN rt_bot_reporting_data.disposition::text = 'ANSWERED'::text THEN 1
            ELSE 0
        END) AS connect,
    sum(
        CASE
            WHEN rt_bot_reporting_data.agent_transfer_status::text = 'yes'::text THEN 1
            ELSE 0
        END) AS transfer,
    round((sum(
        CASE
            WHEN rt_bot_reporting_data.disposition::text = 'ANSWERED'::text THEN 1
            ELSE 0
        END)::double precision * 100::double precision / count(1)::double precision)::numeric, 2) || '%'::text AS connect_precentage,
    round((sum(
        CASE
            WHEN rt_bot_reporting_data.agent_transfer_status::text = 'yes'::text THEN 1
            ELSE 0
        END)::double precision * 100::double precision / count(1)::double precision)::numeric, 2) || '%'::text AS transfer_precentage
   FROM veeda.rt_bot_reporting_data
  GROUP BY (rt_bot_reporting_data.entry_date::date);

ALTER TABLE veeda.vw_r_smry_bt_cnct
    OWNER TO ucrmdlr;


	
	
	-- View: veeda.vw_r_smry_bt_cnct_modewise

-- DROP VIEW veeda.vw_r_smry_bt_cnct_modewise;

CREATE OR REPLACE VIEW veeda.vw_r_smry_bt_cnct_modewise
 AS
 SELECT a.entry_date::date::text AS date,
        CASE
            WHEN (count(*) + c.inbound) IS NULL THEN count(1)
            ELSE count(*) + c.inbound
        END AS total_call,
    count(1) AS total_bot_call,
    COALESCE(c.inbound, 0::bigint) AS total_inbound_call,
        CASE
            WHEN (sum(
            CASE
                WHEN a.disposition::text = 'ANSWERED'::text THEN 1
                ELSE NULL::integer
            END) + c.inbound) IS NULL THEN count(1)
            ELSE sum(
            CASE
                WHEN a.disposition::text = 'ANSWERED'::text THEN 1
                ELSE NULL::integer
            END) + c.inbound
        END AS connect,
        CASE
            WHEN (sum(
            CASE
                WHEN a.agent_transfer_status::text = 'yes'::text THEN 1
                ELSE 0
            END) + c.inbound) IS NULL THEN count(1)
            ELSE sum(
            CASE
                WHEN a.agent_transfer_status::text = 'yes'::text THEN 1
                ELSE 0
            END) + c.inbound
        END AS transfer,
    round((
        CASE
            WHEN (sum(
            CASE
                WHEN a.disposition::text = 'ANSWERED'::text THEN 1
                ELSE NULL::integer
            END) + c.inbound) IS NULL THEN count(1)
            ELSE sum(
            CASE
                WHEN a.disposition::text = 'ANSWERED'::text THEN 1
                ELSE NULL::integer
            END) + c.inbound
        END::double precision * 100::double precision /
        CASE
            WHEN (count(*) + c.inbound) IS NULL THEN count(1)
            ELSE count(*) + c.inbound
        END::double precision)::numeric, 2) AS connect_precentage,
    round((
        CASE
            WHEN (sum(
            CASE
                WHEN a.agent_transfer_status::text = 'yes'::text THEN 1
                ELSE 0
            END) + c.inbound) IS NULL THEN count(1)
            ELSE sum(
            CASE
                WHEN a.agent_transfer_status::text = 'yes'::text THEN 1
                ELSE 0
            END) + c.inbound
        END::double precision * 100::double precision /
        CASE
            WHEN (count(*) + c.inbound) IS NULL THEN count(1)
            ELSE count(*) + c.inbound
        END::double precision)::numeric, 2) AS transfer_precentage
   FROM veeda.rt_bot_reporting_data a
     LEFT JOIN veeda.rt_bot_reporting_data_dlr b ON b.crmuuid = a.uid
     LEFT JOIN veeda.vw_inbound_cnt c ON c.date = a.entry_date::date
  GROUP BY (a.entry_date::date), c.inbound
  ORDER BY (a.entry_date::date::text) DESC;

ALTER TABLE veeda.vw_r_smry_bt_cnct_modewise
    OWNER TO ucrmdlr;


	
	-- View: veeda.vw_call_counts

-- DROP VIEW veeda.vw_call_counts;

CREATE OR REPLACE VIEW veeda.vw_call_counts
 AS
 SELECT to_timestamp(rt_bot_reporting_data_dlr.customer_enter_in_system::text, 'YY-MM-DD HH24:MI:SS'::text)::date AS contact_date,
    rt_bot_reporting_data_dlr.agentid,
    count(1) AS call_cnt
   FROM veeda.rt_bot_reporting_data_dlr
  GROUP BY (to_timestamp(rt_bot_reporting_data_dlr.customer_enter_in_system::text, 'YY-MM-DD HH24:MI:SS'::text)::date), rt_bot_reporting_data_dlr.agentid
  ORDER BY (to_timestamp(rt_bot_reporting_data_dlr.customer_enter_in_system::text, 'YY-MM-DD HH24:MI:SS'::text)::date) DESC;

ALTER TABLE veeda.vw_call_counts
    OWNER TO ucrmdlr;

