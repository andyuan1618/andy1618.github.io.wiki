/* Create table sql */

create table dw.f_rgstr_loans
(
     rgstr_date 		date			comment '注册日期',
     rgstr_mkt_chanl 	varchar2(50)	comment '市场推荐名称',
     srce_pltfm 		varchar2(50)	comment '来源平台',
     utm_source 		varchar(50)		comment 'source',
     utm_medium 		varchar(50)		comment 'medium',
     rgstr_cnt 			number(20,0)	comment '注册人数',
     sbmit_cnt 			number(20,0)	comment '提审人数',
     sbmit_rate 		number(20,5)	comment '提审率',
     make_loans_cnt 	number(20,0)	comment '注册人数',
     make_loans_rate 	number(20,5)	comment '注册率',
     first_borw_cnt 	number(20,0)	comment '首借人数',
     first_borw_avg_amt number(20,5)	comment '首借金额（人均）',
     again_borw_cnt 	number(20,0)	comment '复借人数',
     again_borw_avg_amt number(20,5)	comment '复借金额（人均）'
)

/* Truncate target table */

truncate table dw.f_rgstr_loans;

/* Load data into target table */

insert into dw.f_rgstr_loans
select 
	to_char(h.b_rgstr_date, 'yyyy-mm-dd')	as rgstr_date,
	h.rgstr_mkt_chanl						as rgstr_mkt_chanl,
	case when h.srce_pltfm = 'H5' then 'H5'
		 when h.srce_pltfm = 'IOS' or h.srce_pltfm = 'Android' then 'App'
		 else 'Others' end					as srce_pltfm,
	h.utm_source							as utm_source,
	h.utm_medium							as utm_medium,
	count(h.dr_user_id)						as rgstr_cnt,
	sum(h.is_submitted)						as sbmit_cnt,
	case when count(h.dr_user_id) <> 0 then sum(h.is_submitted)*1./count(h.dr_user_id) else 0 end
											as sbmit_rate,
	sum(case when h.mk_loans_cnt > 0 then 1 else 0 end)
											as mk_loans_cnt,
	case when sum(h.is_submitted) <> 0 then (sum(case when h.mk_loans_cnt > 0 then 1 else 0 end))*1./sum(h.is_submitted) else 0 end
											as mk_loans_rate,
	sum(case when h.mk_loans_cnt = 1 then 1 else 0 end)
											as first_borw_cnt,
	case when sum(case when h.mk_loans_cnt = 1 then 1 else 0 end) <> 0 then sum(case when h.mk_loans_cnt = 1 then h.mk_loans_amt else 0 end)*1./sum(case when h.mk_loans_cnt = 1 then 1 else 0 end) end
											as first_borw_avg_amt,
	sum(case when h.mk_loans_cnt > 1 then 1 else 0 end)
											as again_borw_cnt,
	case when sum(case when h.mk_loans_cnt > 1 then 1 else 0 end) <> 0 then sum(case when h.mk_loans_cnt > 1 then h.mk_loans_amt else 0 end)*1./sum(case when h.mk_loans_cnt > 1 then 1 else 0 end) end
											as again_borw_avg_amt

from
(
	select
		a.dr_user_id,
		a.b_rgstr_date,
		a.rgstr_mkt_chanl,
		a.srce_pltfm,
		fn_url_value_get(b.from_url, 'utm_source') as utm_source,
		fn_url_value_get(b.from_url, 'utm_medium') as utm_medium, 
		nvl(c.is_submitted, 0) as is_submitted,
		sum(case when d.dr_user_skid is not null then 1 else 0 end) as mk_loans_cnt,
		sum(d.apprv_amt) as mk_loans_amt
		
	from dw.d_dr_user_activ a

	left join main.p_web_analytics b
	on a.actor_id = b.aid

	left join
	(
		select m.user_id,
		case when sum(case when n.cur_status = 8 then 1 else 0 end) > 0 then 1 else 0 end as is_submitted
		from acrc.p_loan_app m
		left join acrc.p_loan_app_status_log n
		on m.id = n.loan_app_id
		group by m.user_id
	) c
	on a.app_user_id = c.user_id


	left join dw.f_appl_make_loans d
	on a.dr_user_id = d.dr_user_skid

	where a.b_rgstr_sttus = 3 and a.rgstr_mkt_chanl like 'm_bosplapp%'
	group by 
		a.dr_user_id,
		a.b_rgstr_date,
		a.rgstr_mkt_chanl,
		a.srce_pltfm,
		fn_url_value_get(b.from_url, 'utm_source'),
		fn_url_value_get(b.from_url, 'utm_medium'), 
		nvl(c.is_submitted, 0)
) h

group by
	to_char(h.b_rgstr_date, 'yyyy-mm-dd'),
	h.rgstr_mkt_chanl,
	case when h.srce_pltfm = 'H5' then 'H5'
		 when h.srce_pltfm = 'IOS' or h.srce_pltfm = 'Android' then 'App'
		 else 'Others' end,
	h.utm_source,
	h.utm_medium;