## Stock Check

Voucher check
```sh
select sku, count(*) from arb_vouchers where is_used = 0 group by sku having count(*) > 0;
```

Check stock status
```sh
select cpe.entity_id, cpe.sku, css.qty, css.stock_status from cataloginventory_stock_status css JOIN catalog_product_entity cpe ON cpe.`entity_id` = css.product_id where css.qty > 0 order by SKU;
```
