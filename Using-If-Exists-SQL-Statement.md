WE can check in a sql statement if a data record exists.  If it does not exist we execute am insert, if it does exist we execute an update statement

     IF NOT EXISTS (SELECT * FROM tablename)
          BEGIN
               INSERT INTO tablename (field1,field2) VALUES (value1,value2)
          END
     ELSE
          BEGIN
               UPDATE tablename SET field1 = value1, field2 = value2
          END
