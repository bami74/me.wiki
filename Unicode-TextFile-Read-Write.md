* Ascii Text Read
```sql
v_filename       varchar2(100);

file_handle      := sys.utl_file.fopen('DIR', v_filename, 'r');
sys.utl_file.get_line(file_handle, v_line);

if sys.utl_file.is_open(file_handle) then
  sys.utl_file.fclose(file_handle);
end if;
```

* Unicode Text Read
```sql
v_filename       varchar2(100);

file_handle      := sys.utl_file.fopen_nchar('DIR', v_filename, 'r');
sys.utl_file.get_line_nchar(file_handle, v_line);

if sys.utl_file.is_open(file_handle) then
  sys.utl_file.fclose(file_handle);
end if;
```

* 참조 [[UTL_FILE | http://docs.oracle.com/cd/B13789_01/appdev.101/b10802/u_file.htm]]
* 참조 [[UTL_FILE and character set | http://coderclubs.com/questions/1499872/utl-file-and-character-set]]
