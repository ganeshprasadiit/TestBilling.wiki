Welcome to the TestBilling wiki!

SELECT REQUESTID,
          USERNAME,
          MESSAGE "BRI_REPORT_PATH"
        FROM log
        WHERE EVENTTYPE = 'RPT_PATH'
        AND SERVERDATETIME BETWEEN to_timestamp(#prompt('p_fromdate')#,'YYYY-MM-DD"T"HH24:MI:SS.FF3') AND to_timestamp(#prompt('p_todate')#,'YYYY-MM-DD"T"HH24:MI:SS.FF3')