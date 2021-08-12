SET global general_log = 1;

SET global log_output = 'table';

SELECT
    *
FROM
    mysql.general_log;

//OFF
SET global general_log = 0;
