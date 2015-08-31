```sql
create or replace procedure prc_to_system_list_pr(p_app_code out number,
                                                      p_app_msg  out varchar2) as
  file_handle sys.utl_file.file_type; -- file handle of OS flat
  v_filename  varchar2(100);
  v_cnt       number := 0; -- Line Count
  v_line      varchar2(5000); -- Line Text
  v_row_count number := 0; -- Insert Row Count
  v_exist     number;
  v_value     varchar2(20);
  v_todate    date;
  e_not_completed exception;
  er_point  varchar2(50);
  er_row    number;
  er_msg    varchar2(1000);
  er_msg1   varchar2(1000);
  v_nowdate varchar2(8);
  v_stdate  date;

begin

  -- format : to_system_id|name|구분|운용현황|사업구분|list_id|본부||광역시도|세부주소||acc_msc|acc_bsc|acc_list|장비명|형상|위도(도)|위도(분)|위도(초)|경도(도)|경도(분)|경도(초)|개통월|관리번호|seq|CITY|TOWN|VILLAGE|년도차수
  -- to_system에 시설현황 데이터를 넘겨주기 위한 file을 만들어준다.
  -- 위의 포멧중 관리번호 다음컬럼으로 Seq 가 추가됨.
  -------------------------------------------------------------------------------------------------------

  v_stdate := sysdate;

  er_point := 'ftp file make as to_system data : list info';
  er_msg   := '현황을 만드는데 에러가 발생하였습니다.';
  ----------------------------------------------------------------------------------------------
  -- 기지국 시설현황 데이터를 만든다.
  v_filename := 'from_sytstem_to_to_system_list_info.txt';
  -- 2006.6.1 to_system 윤영식 대리의 요청에 따라
  -- 맨 뒤에 장비명과 형상을 추가하였음
  ----------------------------------------------------------------------------------------------

  file_handle := sys.utl_file.fopen('DIR1', v_filename, 'w');
  v_cnt       := 0;
  for bb in (select t.to_system_id || '|' || vw.name || '|' || decode(vw.kind, '일반', '기지국', vw.kind) || '|' ||
                     vw.to_system_use || '|' || vw.business || '|' ||
                     t.list_id || '|' || vw.area_id || '|' || '' || '|' || substr(vw.city, 1, 2) || '|' ||
                     vw.address || '|' || '' || '|' || vw.acc_msc || '|' || vw.acc_bsc || '|' ||
                     vw.acc_list || '|' || vw.equip_id || '|' || vw.cfg_type
                     || '|' || vw.latitude1 || '|' || vw.latitude2 || '|' || vw.latitude3 || '|' ||
                     vw.longitude1 || '|' || vw.longitude2 || '|' || vw.longitude3 || '|' ||
                     to_char(t.open_Date, 'YYYYMMDD') || '|' || substr(t.coms_id, 1, 13)
                     || '|' ||
                     decode(length(t.coms_id), 0, '', 13, '01', 16, substr(t.coms_id, 15, 2), '') || '|' ||
                     substr(vw.city, 1, 2) || '|' || vw.town || '|' || vw.village
                     || '|' ||
                     decode(t.year, '', '', substr(t.year, 3, 2) || '년' || to_number(t.seq) || '차')
                     || '|' || vw.hz_kind
                     || '|' || t.site_id
                     || '|' || t.project_id
                     || '|' || t.ROAD_NAME
                     || '|' || t.UNDERGROUND
                     || '|' || t.BUILDING_NUM_MAIN
                     || '|' || t.BUILDING_NUM_SUB
                     || '|' || t.BUILDING_NAME
                     || '|' || t.ADDRESS_DONG
                     || '|' || t.ADDRESS_FLOOR
                     || '|' || t.ADDRESS_HO
                     vline
               from from_sytstem_01_list_info_tb t, from_sytstem_01_to_system_info_vw vw
              where vw.info_kind = '기지국'
                and t.to_system_id = vw.to_system_id
             
             ) loop
  
    -- Line Text Read
    sys.utl_file.put_line(file_handle, bb.vline);
  
    -- Line Count
    v_cnt := v_cnt + 1;
    -- Line 변수 Clear
    v_line := '';
  
  end loop;

  select to_char(sysdate, 'YYYYMMDD') || trim(to_char(v_cnt, '000000')) into v_line from dual;

  sys.utl_file.put_line(file_handle, v_line); -- 맨 마지막에는 생성일자와 총라인수로 YYYYMMDDNNNNNN

  -- File CLose
  sys.utl_file.fclose(file_handle);
  update from_sytstem_z99_interface_tb
     set (process_date, process_time) =
          (select to_char(sysdate, 'YYYYMMDD'), to_char(sysdate, 'hh:mi:ss') from dual)
   where interface_name = 'from_sytstem_to_to_system_list_info.txt';

  commit;

  p_app_code := 0;
  p_app_msg  := 'ftp file output complete to to_system !';
exception
  when e_not_completed then
    if sys.utl_file.is_open(file_handle) then
      sys.utl_file.fclose(file_handle);
    end if;
    rollback;
  
  when others then
    rollback;
    if sys.utl_file.is_open(file_handle) then
      sys.utl_file.fclose(file_handle);
    end if;
    p_app_code := sqlcode;
    p_app_msg  := substr(sqlerrm, 1, 200);
  
end prc_to_system_list_pr;
```