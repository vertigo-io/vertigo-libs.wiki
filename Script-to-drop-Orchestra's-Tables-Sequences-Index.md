-- ============================================================
--   SGBD      		  :  PostgreSql                     
-- ============================================================


-- ============================================================
--   Sequences                                      
-- ============================================================
drop sequence if exists SEQ_O_ACTIVITY;
drop sequence if exists SEQ_O_ACTIVITY_EXECUTION;
drop sequence if exists SEQ_O_ACTIVITY_LOG;
drop sequence if exists SEQ_O_ACTIVITY_WORKSPACE;
drop sequence if exists SEQ_O_EXECUTION_STATE;
drop sequence if exists SEQ_O_NODE;
drop sequence if exists SEQ_O_PROCESS;
drop sequence if exists SEQ_O_PROCESS_EXECUTION;
drop sequence if exists SEQ_O_PROCESS_PLANIFICATION;
drop sequence if exists SEQ_O_PROCESS_TYPE;
drop sequence if exists SEQ_O_SCHEDULER_STATE;
drop sequence if exists SEQ_O_USER;
drop sequence if exists SEQ_TRIGGER_TYPE;


-- ============================================================
--   Tables, views, index                                   
-- ============================================================
drop table if exists O_ACTIVITY cascade;
drop table if exists O_ACTIVITY_EXECUTION cascade;
drop table if exists O_ACTIVITY_LOG cascade;
drop table if exists O_ACTIVITY_WORKSPACE cascade;
drop table if exists O_EXECUTION_STATE cascade;
drop table if exists O_NODE cascade;
drop table if exists O_PROCESS cascade;
drop table if exists O_NODE cascade;
drop table if exists O_PROCESS_EXECUTION cascade;
drop table if exists O_PROCESS_PLANIFICATION cascade;
drop table if exists O_PROCESS_TYPE cascade;
drop table if exists O_SCHEDULER_STATE cascade;
drop table if exists O_USER cascade;
drop table if exists TRIGGER_TYPE cascade;



