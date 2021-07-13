1.查询数据库字符集<br>
select userenv('language') from dual;

2.设置linxu客户端字符集<br>
export NLS_LANG="SIMPLIFIED CHINESE_CHINA.AL32UTF8"

3.创建逻辑目录，该命令不会在操作系统创建真正的目录，最好以system等管理员创建。
记得创建expdp目录<br>
create directory expdp as '/home/oracle/expdp';

4.授权，用其他用户授权<br>
grant read,write on directory expdp to ecology;

5.导出<br>
expdp ecology/ecology123@10.0.23.226/itscmspro dumpfile=ecology20210713226.dmp directory=expdp;

如果是不同机器，需要在每台机器上重复2,3,4步骤。<br>

6.重建用户<br>
DROP USER ECOLOGY CASCADE;

CREATE USER ECOLOGY
  IDENTIFIED BY ecology20210713
  DEFAULT TABLESPACE ECOLOGY
  TEMPORARY TABLESPACE TEMP
  PROFILE DEFAULT
  ACCOUNT UNLOCK;
  -- 3 Roles for ECOLOGY 
  GRANT CONNECT TO ECOLOGY;
  GRANT DBA TO ECOLOGY;
  GRANT RESOURCE TO ECOLOGY;
  ALTER USER ECOLOGY DEFAULT ROLE ALL;
  -- 1 System Privilege for ECOLOGY 
  GRANT UNLIMITED TABLESPACE TO ECOLOGY;
  -- 1 Object Privilege for ECOLOGY 
    GRANT EXECUTE, READ, WRITE ON DIRECTORY EXPDP TO ECOLOGY WITH GRANT OPTION;
<br>
7.导入
impdp ecology/ecology123@itscmspro directory=expdp dumpfile=ecology202107132046.dmp;