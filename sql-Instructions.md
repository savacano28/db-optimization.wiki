select count(*) from posts
select count(*) from comments
select count(*) from vots
select count(*) from users
SELECT * FROM USER_SYS_PRIVS; 
SELECT * FROM DBA_TAB_PRIVS
SELECT * FROM DBA_ROLE_PRIVSV
----------------------------------
--Explain plan set statement_id='q1' for 
--set autotrace on 
--CREATE MATERIALIZED VIEW VQ1
--BUILD IMMEDIATE
--REFRESH COMPLETE ON DEMAND ENABLE QUERY REWRITE
--AS
select 
  u.id,
  badgecount,
  questioncount,
  round(cast(badgecount as float)/questioncount, 2) as ratio
from users u
inner join (
 select userid, count(id) as badgecount
  from badges
  where UPPER(name) LIKE '%POPULAR QUESTION%'
  group by userid
) pop on u.id = pop.userid
inner join (
  select owneruserid, count(id) as questioncount
  from posts
  where posttypeid = 1
  group by owneruserid
) q on u.id = q.owneruserid
where badgecount >= 10
order by ratio desc

--select * from PLAN_TABLE where statement_id='q1'
--SET AUTOT ON EXP
--SET AUTOTRACE ON STAT
--SELECT PLAN_TABLE_OUTPUT FROM TABLE(DBMS_XPLAN.DISPLAY());

--CREATE BITMAP INDEX idx_posts_type_id ON POSTS(POSTTYPEID)
--ALTER SESSION SET QUERY_REWRITE_INTEGRITY = TRUSTED; 
--ALTER SESSION SET QUERY_REWRITE_ENABLED = TRUE;
------------------------------------ok
--Explain plan set statement_id='q2' for 
--set autotrace on 
select id,  
   (select count(*) from posts
        where
            posttypeid = 1 and
            lasteditoruserid = u.id and
            owneruserid != u.id ) questionedits,
    ( select count(*) from posts
        where
            posttypeid = 2 and
            lasteditoruserid = u.id and
            owneruserid != u.id) answeredits,
    (select count(*) from posts
        where
            lasteditoruserid = u.id and
            owneruserid != u.id) totaledits
 from users u
 order by totaledits desc

--Select * from PLAN_TABLE where statement_id='q2'
--SET AUTOT ON EXP
--SET AUTOTRACE ON STAT

--CREATE INDEX idx_posts_last_editor ON POSTS(LASTEDITORUSERID)
--CREATE INDEX idx_posts_owner_user ON POSTS(OWNERUSERID)
--CREATE INDEX idx_posts_owner_last_user_type ON POSTS(LASTEDITORUSERID,OWNERUSERID,POSTTYPEID)
--------------------------------------ok
--Explain plan set statement_id='q3' for 
--set autotrace on 
--CREATE MATERIALIZED VIEW VQ3
--BUILD IMMEDIATE
--REFRESH COMPLETE ON DEMAND ENABLE QUERY REWRITE
--AS
select u.id,
    round((cast(count(a.id) as float) / cast((select count(*) from posts p where p.owneruserid = u.id and posttypeid = 1) as float) * 100),2) as selfanswerpercentage
from posts q
  inner join posts a on q.acceptedanswerid = a.id
  inner join users u on u.id = q.owneruserid
where q.owneruserid = a.owneruserid
group by u.id, displayname
having count(a.id) > 1
order by selfanswerpercentage desc

--Select * from PLAN_TABLE where statement_id='q3'
--SET AUTOT ON EXP
--SET AUTOTRACE ON STAT

--CREATE INDEX idx_posts_accept_answer ON POSTS(ACCEPTEDANSWERID)
-------------------------------------- ok
--Explain plan set statement_id='q4' for
--set autotrace on 
--CREATE MATERIALIZED VIEW VQ4
--BUILD IMMEDIATE
--REFRESH COMPLETE ON DEMAND ENABLE QUERY REWRITE
--AS
select t.postid, t.upvotes, t.downvotes, p.body, p.score, p.owneruserid from (
select
    postid, 
    sum(case when votetypeid = 2 then 1 else 0 end) as upvotes, 
    sum(case when votetypeid = 3 then 1 else 0 end) as downvotes
from votes where votetypeid in (2,3)
group by postid
) t  inner join posts p on t.postid = p.id
where downvotes>(upvotes * 0.5)
order by upvotes desc

--Select * from PLAN_TABLE where statement_id='q4'
--SET AUTOT ON EXP
--SET AUTOTRACE ON STAT

--CREATE BITMAP INDEX idx_votes_type_id ON VOTES(VOTETYPEID)
--------------------------------------ok
--Explain plan set statement_id='q5' for 
--set autotrace on 
--CREATE MATERIALIZED VIEW VQ5_D
--BUILD IMMEDIATE
--REFRESH COMPLETE ON DEMAND ENABLE QUERY REWRITE
--AS
select
 p.owneruserid,
 p.id,
 p.score
from posts p
inner join posts q on q.id = p.parentid
where p.posttypeid = 2 and p.score > 5
and q.score > 3 and q.answercount = 1
and q.acceptedanswerid = p.id

--Select * from PLAN_TABLE where statement_id='q5'
--SET AUTOT ON EXP
--SET AUTOTRACE ON STAT

--CREATE INDEX idx_posts_score ON POSTS(SCORE)
--CREATE INDEX idx_posts_parent_id ON POSTS(PARENTID)
--CREATE INDEX idx_posts_answer_count ON POSTS(ANSWERCOUNT)
--CREATE INDEX idx_posts_score_answer_count ON POSTS(SCORE,ANSWERCOUNT) -- conditions where
--DROP INDEX idx_posts_score
--DROP INDEX idx_posts_answer_count

--------------------------------------ok
--Explain plan set statement_id='q6' for
--set autotrace on 
--CREATE MATERIALIZED VIEW VQ6
--BUILD IMMEDIATE
--REFRESH COMPLETE ON DEMAND ENABLE QUERY REWRITE
--AS
select
   parentid,
   count(id)
from posts
where posttypeid = 2 and length(body) <= 1500
  and UPPER(body) like '%JA%'
group by parentid
having count(id) > 1
order by count(id) desc

--Select * from PLAN_TABLE where statement_id='q6'
--SET AUTOT ON EXP
--SET AUTOTRACE ON STAT

--CREATE INDEX idx_posts_len_body ON POSTS(LENGTH(BODY))
--CREATE INDEX idx_posts_body ON POSTS(UPPER(BODY)) --not on datatype varray, nested table, lob, ref...
--------------------------------------
--Explain plan set statement_id='q7' for
--set autotrace on 
--CREATE MATERIALIZED VIEW VQ7
--BUILD IMMEDIATE
--REFRESH COMPLETE ON DEMAND ENABLE QUERY REWRITE
--AS
SELECT Users.Id,
    Count(Posts.Id) AS Answers,
    CAST(AVG(CAST(Score AS float)) as numeric(6,2)) AS Average_Answer_Scor
FROM
    Posts
  INNER JOIN
    Users ON Users.Id = OwnerUserId
WHERE 
    PostTypeId = 2
GROUP BY
    Users.Id, DisplayName
HAVING
    Count(Posts.Id) > 10
ORDER BY
    Average_Answer_Scor DESC
    
--SET AUTOT ON EXP
------------------------------------- View exemples
CREATE MATERIALIZED VIEW --VQ0 AS select count(*) from Users
CREATE MATERIALIZED VIEW --VQ1 BUILD IMMEDIATE REFRESH COMPLETE ON COMMIT AS select count(*) from COMMENTS
DROP MATERIALIZED VIEW --view?
------------ Create view logs : stage table
CREATE MATERIALIZED VIEW LOG ON --POSTS WITH rowid(ANSWERCOUNT,SCORE) INCLUDING NEW VALUES;
DROP MATERIALIZED VIEW LOG ON --POSTS
------------ show views and log views
SELECT mview_name, refresh_mode, refresh_method, last_refresh_type, to_char(LAST_REFRESH_DATE, 'yyyy-mm-dd hh24:mi:ss') last_refresh_date FROM all_mviews
SELECT * FROM USER_MVIEW_LOGS
------------ update view
exec DBMS_MVIEW.REFRESH('VQ1')
exec DBMS_MVIEW.REFRESH('VQ3')
exec DBMS_MVIEW.REFRESH('VQ4')
exec DBMS_MVIEW.REFRESH('VQ5_D')
exec DBMS_MVIEW.REFRESH('VQ6')
exec DBMS_MVIEW.REFRESH('VQ7')
------------ update posts score
update POSTS set score = score*1.5 where rownum = 200
update POSTS set answercount = answercount*10 where rownum = 200