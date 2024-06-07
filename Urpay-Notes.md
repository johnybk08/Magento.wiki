## Stock Check

Voucher check
```sh
select sku, count(*) from table where is_used = 0 group by sku having count(*) > 0;
```