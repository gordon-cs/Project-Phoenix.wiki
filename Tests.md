### Why test? 
<div align="center">Good tests -> Less time taken to verify the application works after a change -> Faster development.</div>

### What kind of tests?
We decided to focus on UI tests for this project because our logic ended up being split between the backend server code and the Razor template pages. Classic Unit Tests test controller and service functions. This would leave the logic in the Razor templates untested. UI tests seemed to us like a great way to test everything at once. If something is wrong with the template OR controller code, chances are it will be reflected in the UI.

### How are these tests organized?
Our UI test are written using a framework called Selenium. To simplify things, we are using the Page Object design pattern.  
The tests are organized into different classes depending on the functionality under test. 

### Other details
- Our application is highly dependent on user roles. To truly test all functionality, we have 10 test accounts. Their roles are well documented within the code.
Because we do not own account and room assignment tables, these test users have not actually been added to the table. We merely append them as SQL UNIONs on the different relevant tables. The exact unions are given at the end.

- The UI tests are only run in dev/train environment. This is to safeguard against accidentally deleting real user data when tests set up and clean up.

### The SQL Unions:

The following code snippets are already in the RciTrain database. I have placed there here as "backup". If something does happen and the views no longer have the unions, you should simply be able to copy and paste them back into the SQL Designer after the main select statement.

**IMPORTANT: Keep the RoomAssign Session Codes up to date in the unions. If not, you will get odd errors when running the tests.** 

_Room View_  
Adds two fake apartments where we can place our test apartment residents and RA
```
UNION
SELECT 'FWLR' as LOC_CDE, 'TAV' as BLDG_CDE, 'Tavilla Hall' as BUILDING_DESC, '999' as 'ROOM_CDE', 'FWLR-TAV999 AR-Apartment' as ROOM_DESC, 'AP' as ROOM_TYPE, 'AR-Apartment' as ROOM_TYPE_DESC, '0' as MAX_CAPACITY, NULL as ROOM_GENDER,  '9' as RM_WHICH_FLOOR
UNION
SELECT 'FWLR' as LOC_CDE, 'TAV' as BLDG_CDE, 'Tavilla Hall' as BUILDING_DESC, '1000' as 'ROOM_CDE', 'FWLR-TAV1000 AR-Apartment' as ROOM_DESC, 'AP' as ROOM_TYPE, 'AR-Apartment' as ROOM_TYPE_DESC, '0' as MAX_CAPACITY, NULL as ROOM_GENDER,  '9' as RM_WHICH_FLOOR

```

_CurrentRD View_  
Adds fake RDs
```
UNION
SELECT        '999999098' AS ID_NUM, '360' AS firstname, 'StaffTest' AS lastname, '360.StaffTest@gordon.edu' AS email, 'Resident Director - Wilson and Lewis' AS Job_Title, 'Wilson and Lewis'
UNION
SELECT        '999999095' AS ID_NUM, 'Rci-Test7' AS firstname, '' AS lastname, 'rci-test7@gordon.edu' AS email, 'Resident Director - Tavilla' AS Job_Title, 'Tavilla'
```

_CurrentRA View_  
Adds fake RAs
```
UNION
SELECT        'WIL' AS Dorm, '360.StudentTest' AS AD_Username, '999999097' AS ID_NUM
UNION
SELECT        'TAV' AS Dorm, 'Rci-Test6' AS AD_Username, '999999094' AS ID_NUM
```

_Account View_  
Adds the fake accounts to the Account view
```
UNION
SELECT        '999999097' AS ID_NUM, '360' AS firstname, 'StudentTest' AS lastname, '360.studenttest@gordon.edu' AS email, '360.studenttest' AS AD_Username, 'STUDENT' AS account_type, 0 Private
UNION
SELECT        '999999098' AS ID_NUM, '360' AS firstname, 'StaffTest' AS lastname, '360.stafftest@gordon.edu' AS email, '360.stafftest' AS AD_Username, 'STAFF' AS account_type, 0 Private
UNION
SELECT        '999999099' AS ID_NUM, '360' AS firstname, 'FacultyTest' AS lastname, '360.facultytest@gordon.edu' AS email, '360.facultytest' AS AD_Username, 'FACULTY' AS account_type, 0 Private
UNION
SELECT        '999999089' AS ID_NUM, 'Rci-Test1' AS firstname, '' AS lastname, 'rci-test1@gordon.edu' AS email, 'Rci-test1' AS AD_Username, 'STUDENT' AS account_type, 0 Private
UNION
SELECT        '999999090' AS ID_NUM, 'Rci-Test2' AS firstname, '' AS lastname, 'rci-test2@gordon.edu' AS email, 'Rci-test2' AS AD_Username, 'STUDENT' AS account_type, 0 Private
UNION
SELECT        '999999091' AS ID_NUM, 'Rci-Test3' AS firstname, '' AS lastname, 'rci-test3@gordon.edu' AS email, 'Rci-test3' AS AD_Username, 'STUDENT' AS account_type, 0 Private
UNION
SELECT        '999999092' AS ID_NUM, 'Rci-Test4' AS firstname, '' AS lastname, 'rci-test4@gordon.edu' AS email, 'Rci-test4' AS AD_Username, 'STUDENT' AS account_type, 0 Private
UNION
SELECT        '999999093' AS ID_NUM, 'Rci-Test5' AS firstname, '' AS lastname, 'rci-test5@gordon.edu' AS email, 'Rci-test5' AS AD_Username, 'STUDENT' AS account_type, 0 Private
UNION
SELECT        '999999094' AS ID_NUM, 'Rci-Test6' AS firstname, '' AS lastname, 'rci-test6@gordon.edu' AS email, 'Rci-test6' AS AD_Username, 'STUDENT' AS account_type, 0 Private
UNION
SELECT        '999999095' AS ID_NUM, 'Rci-Test7' AS firstname, '' AS lastname, 'rci-test7@gordon.edu' AS email, 'Rci-test7' AS AD_Username, 'STAFF' AS account_type, 0 Private
```

Room Assign View  
Adds room assignment data for the fake accounts
```
UNION
SELECT        '100000' AS APPID, '201709' AS SESS_CDE, 'FWLR' AS BLDG_LOC_CDE, 'WIL' AS BLDG_CDE, '217' AS ROOM_CDE, '1' AS ROOM_SLOT_NUM, '999999097' AS ID_NUM, 'DO' AS ROOM_TYPE, 
                         'A' AS ROOM_ASSIGN_STS, CONVERT(datetime, 'Oct 23 2016 11:00AM') AS ASSIGN_DTE, 0x1110101010101 AS APPROWVERSION, 'TEST' AS [USER_NAME], 'TEST' AS JOB_NAME, CONVERT(datetime, 
                         'Oct 23 2016 11:00AM') AS JOB_TIME
UNION
SELECT        '100001' AS APPID, '201709' AS SESS_CDE, 'FWLR' AS BLDG_LOC_CDE, 'TAV' AS BLDG_CDE, '109B' AS ROOM_CDE, '1' AS ROOM_SLOT_NUM, '50169203' AS ID_NUM, 'AP' AS ROOM_TYPE, 
                         'A' AS ROOM_ASSIGN_STS, CONVERT(datetime, 'Oct 23 2016 11:00AM') AS ASSIGN_DTE, 0x1110101010101 AS APPROWVERSION, 'TEST' AS [USER_NAME], 'TEST' AS JOB_NAME, CONVERT(datetime, 
                         'Oct 23 2016 11:00AM') AS JOB_TIME
UNION
SELECT        '100002' AS APPID, '201709' AS SESS_CDE, 'FWLR' AS BLDG_LOC_CDE, 'TAV' AS BLDG_CDE, '109C' AS ROOM_CDE, '1' AS ROOM_SLOT_NUM, '50180469' AS ID_NUM, 'AP' AS ROOM_TYPE, 
                         'A' AS ROOM_ASSIGN_STS, CONVERT(datetime, 'Oct 23 2016 11:00AM') AS ASSIGN_DTE, 0x1110101010101 AS APPROWVERSION, 'TEST' AS [USER_NAME], 'TEST' AS JOB_NAME, CONVERT(datetime, 
                         'Oct 23 2016 11:00AM') AS JOB_TIME
UNION
SELECT        '100004' AS APPID, '201709' AS SESS_CDE, 'FWLR' AS BLDG_LOC_CDE, 'WIL' AS BLDG_CDE, '403' AS ROOM_CDE, '1' AS ROOM_SLOT_NUM, '999999089' AS ID_NUM, 'DO' AS ROOM_TYPE, 
                         'A' AS ROOM_ASSIGN_STS, CONVERT(datetime, 'Oct 23 2016 11:00AM') AS ASSIGN_DTE, 0x1110101010101 AS APPROWVERSION, 'TEST' AS [USER_NAME], 'TEST' AS JOB_NAME, CONVERT(datetime, 
                         'Oct 23 2016 11:00AM') AS JOB_TIME
UNION
SELECT        '100005' AS APPID, '201709' AS SESS_CDE, 'FWLR' AS BLDG_LOC_CDE, 'TAV' AS BLDG_CDE, '999A' AS ROOM_CDE, '1' AS ROOM_SLOT_NUM, '999999090' AS ID_NUM, 'AP' AS ROOM_TYPE, 
                         'A' AS ROOM_ASSIGN_STS, CONVERT(datetime, 'Oct 23 2016 11:00AM') AS ASSIGN_DTE, 0x1110101010101 AS APPROWVERSION, 'TEST' AS [USER_NAME], 'TEST' AS JOB_NAME, CONVERT(datetime, 
                         'Oct 23 2016 11:00AM') AS JOB_TIME
UNION
SELECT        '100006' AS APPID, '201709' AS SESS_CDE, 'FWLR' AS BLDG_LOC_CDE, 'TAV' AS BLDG_CDE, '999A' AS ROOM_CDE, '2' AS ROOM_SLOT_NUM, '999999091' AS ID_NUM, 'AP' AS ROOM_TYPE, 
                         'A' AS ROOM_ASSIGN_STS, CONVERT(datetime, 'Oct 23 2016 11:00AM') AS ASSIGN_DTE, 0x1110101010101 AS APPROWVERSION, 'TEST' AS [USER_NAME], 'TEST' AS JOB_NAME, CONVERT(datetime, 
                         'Oct 23 2016 11:00AM') AS JOB_TIME
UNION
SELECT        '100007' AS APPID, '201709' AS SESS_CDE, 'FWLR' AS BLDG_LOC_CDE, 'TAV' AS BLDG_CDE, '999B' AS ROOM_CDE, '1' AS ROOM_SLOT_NUM, '999999092' AS ID_NUM, 'AP' AS ROOM_TYPE, 
                         'A' AS ROOM_ASSIGN_STS, CONVERT(datetime, 'Oct 23 2016 11:00AM') AS ASSIGN_DTE, 0x1110101010101 AS APPROWVERSION, 'TEST' AS [USER_NAME], 'TEST' AS JOB_NAME, CONVERT(datetime, 
                         'Oct 23 2016 11:00AM') AS JOB_TIME
UNION
SELECT        '100008' AS APPID, '201709' AS SESS_CDE, 'FWLR' AS BLDG_LOC_CDE, 'TAV' AS BLDG_CDE, '999B' AS ROOM_CDE, '2' AS ROOM_SLOT_NUM, '999999093' AS ID_NUM, 'AP' AS ROOM_TYPE, 
                         'A' AS ROOM_ASSIGN_STS, CONVERT(datetime, 'Oct 23 2016 11:00AM') AS ASSIGN_DTE, 0x1110101010101 AS APPROWVERSION, 'TEST' AS [USER_NAME], 'TEST' AS JOB_NAME, CONVERT(datetime, 
                         'Oct 23 2016 11:00AM') AS JOB_TIME
UNION
SELECT        '100009' AS APPID, '201709' AS SESS_CDE, 'FWLR' AS BLDG_LOC_CDE, 'TAV' AS BLDG_CDE, '1000A' AS ROOM_CDE, '1' AS ROOM_SLOT_NUM, '999999094' AS ID_NUM, 'AP' AS ROOM_TYPE, 
                         'A' AS ROOM_ASSIGN_STS, CONVERT(datetime, 'Oct 23 2016 11:00AM') AS ASSIGN_DTE, 0x1110101010101 AS APPROWVERSION, 'TEST' AS [USER_NAME], 'TEST' AS JOB_NAME, CONVERT(datetime, 
                         'Oct 23 2016 11:00AM') AS JOB_TIME
```
