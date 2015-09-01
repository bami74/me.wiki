```sql
-- SMTP 셋팅은 알아서...

-- UTL_MAIL 사용 셋팅
$ORACLE_HOME/rdbms/admin/utlmail.sql
$ORACLE_HOME/rdbms/admin/utlsmtp.sql
$ORACLE_HOME/rdbms/admin/prvtmail.plb

GRANT EXECUTE ON utl_smtp TO USER_NAME;

-- PUBLIC 으로 하던 특정 사용자에게 권한을 주던 마음데로 하면 됨

ALTER SYSTEM SET smtp_out_server='localhost' scope=both;

-- 메일 발송 서버 설정
-- 메일 테이블 생성
CREATE TABLE G1_MAIL(
    TRAN_PR      NUMBER(11) NOT NULL,  -- INDEX KEY
    TRAN_ID      VARCHAR2(20 BYTE),     --사용자ID
    TRAN_MAIL    VARCHAR2(255 BYTE) NOT NULL, -- 수신자 MAIL
    TRAN_SENDER  VARCHAR2(255 BYTE),    -- 발신자 MAIL
    TRAN_STATUS  VARCHAR2(5 BYTE),    -- 발신 상태
    TRAN_DATE    DATE NOT NULL,     -- 발신 일자
    TRAN_RSLTDATE     DATE,       -- 결과값 리턴
    TRAN_MSG          CLOB,       -- 메세지 내역
    TRAN_SUBJECT      VARCHAR2(500 BYTE),
    PRIMARY KEY ( HTLNO, TRAN_PR )
);

-- 발송 트리거 생성
CREATE or REPLACE TRIGGER G1_MAIL_I
    BEFORE INSERT ON G1_MAIL REFERENCING NEW AS NEW OLD AS OLD FOR EACH ROW
BEGIN
SEND_MAIL_SMTP(
:NEW.TRAN_MAIL,
:NEW.TRAN_SUBJECT,
:NEW.TRAN_MSG,
:NEW.TRAN_PR,
:NEW.TRAN_SENDER
);

/*
-- 발송 스테이터스
CREATE TABLE G1_MAIL_STATUS(
    TRAN_PR       NUMBER(11) NOT NULL,
    TRAN_STATUS   VARCHAR2(255 BYTE),
    TRAN_MAIL     VARCHAR2(255 BYTE),
    TRAN_MESG     VARCHAR2(255 BYTE) NOT NULL
)
*/

-- 발송 프로시저
create or replace procedure send_mail_smtp(recipient in varchar2,
                                           subject in varchar2,
                                           message in long,
                                           idx in varchar2,
                                           accountmail in varchar2
                                           )
 is
  mailhost varchar2(30) := 'localhost'; -- -- host mail address
  mail_conn utl_smtp.connection;
  crlf varchar2(2) := chr(13) || chr(10);
  mesg long;
  v_subject long;
  v_code varchar2(30);
  v_code_master varchar2(30);
  v_reply utl_smtp.reply;
  accountname varchar2(255);

begin

  v_subject := subject;
  mesg := 'MIME-version: 1.0' || crlf ||
          'Content-Type: text/html;charset=euc-kr' || crlf ||
          'Content-Transfer-Encoding: quoted-printable ' || crlf ||
          'Date: ' || to_char(sysdate, 'dd Mon yy hh24:mi:ss') || crlf ||
          'From:  <' || accountmail || '>' || crlf ||
         --          'Subject: =?utf-8?Q?' || replace(UTL_RAW.CAST_TO_VARCHAR2(UTL_ENCODE.QUOTED_PRINTABLE_ENCODE(UTL_RAW.CAST_TO_RAW(V_SUBJECT))), '=' || chr(13) || chr(10), '') || '?=' ||CRLF||
         -- 한글 깨질경우 UTF-8 OR EUC-KR 적용
          'Subject: =?euc-kr?Q?' || replace(utl_raw.cast_to_varchar2(utl_encode.quoted_printable_encode(utl_raw.cast_to_raw(v_subject))),
                                            '=' || chr(13) || chr(10),
                                            '') || '?=' || crlf ||
          'To: ' || recipient || crlf ||
          '' || crlf ||
          utl_raw.cast_to_varchar2(utl_encode.quoted_printable_encode(utl_raw.cast_to_raw(message)));

  mail_conn := utl_smtp.open_connection(mailhost, 25);
  utl_smtp.helo(mail_conn, mailhost);
  utl_smtp.mail(mail_conn, accountmail);
  v_reply := utl_smtp.rcpt(mail_conn, recipient);

  insert into fo.g1_mail_status
    (htlno, tran_pr, tran_status, tran_mail, tran_mesg)
  values
    (vhtlno, idx, v_reply.code, subject, v_reply.text);

  v_code := v_reply.code;
  v_code_master := v_reply.code;

  if v_code <> '550' then
    --utl_smtp.rcpt(mail_conn, recipient);
    utl_smtp.data(mail_conn, mesg);
    utl_smtp.quit(mail_conn);
    v_code := 0;
  end if;

end;

-- 발송 쿼리
insert into
  (tran_pr,
   tran_id,
   tran_mail,
   tran_sender,
   tran_status,
   tran_date,
   tran_msg,
   tran_subject)
values
  (seq.nextval,
   '사용자별 아이디(발신자 유저 아이디)',
   '수신자 메일',
   '발신자 메일',
   '1', -- 초기상태 1
   sysdate,
   '메일 내용',
   '메일 제목');

-- 발송 이후 처리
select tran_status
  into v_update_status
  from g1_mail_status
 where tran_pr = v_tran_pr;
update g1_mail
   set tran_status = v_update_status, tran_rsltdate = sysdate,
 where tran_pr = v_tran_pr;

commit;

/* ---참고---
UTL_RAW.CAST_TO_VARCHAR2(UTL_ENCODE.QUOTED_PRINTABLE_ENCODE(UTL_RAW.CAST_TO_RAW('한글한글')))
'=?euc-kr?Q?' || replace(UTL_RAW.CAST_TO_VARCHAR2(UTL_ENCODE.QUOTED_PRINTABLE_ENCODE(UTL_RAW.CAST_TO_RAW('한글한글'))), '=' || chr(13) || chr(10), '') || '?='
'=?UTF-8?Q?' || replace(UTL_RAW.CAST_TO_VARCHAR2(UTL_ENCODE.QUOTED_PRINTABLE_ENCODE(UTL_RAW.CAST_TO_RAW('한글한글'))), '=' || chr(13) || chr(10), '') || '?='

-> 메일 발송 프로시저 상에서 한글이 포함될만한 부분들을 위와 같이 수정함
-> 3가지중 한가지는 될꺼임...
-> 뭘써야 하는지는 잘 모르겠츰.ㅠ
*/
```
>[출처] [ORACLE] UTL_SMTP|작성자 키에르
