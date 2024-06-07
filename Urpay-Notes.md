## Stock Check - Inventory MSI

Voucher check
```sh
select sku, count(*) from arb_vouchers where is_used = 0 group by sku having count(*) > 0;
```

Check stock status
```sh
select cpe.entity_id, cpe.sku, css.qty, css.stock_status from cataloginventory_stock_status css JOIN catalog_product_entity cpe ON cpe.`entity_id` = css.product_id where css.qty > 0 order by SKU;
```
Need to run this SQL query in DB to remove the record belong to non exist order: 
```sh
DELETE FROM inventory_reservation WHERE JSON_VALUE(metadata, '$.object_id') NOT IN (SELECT entity_id FROM sales_order) OR JSON_VALUE(metadata, '$.object_increment_id') NOT IN (SELECT increment_id FROM sales_order);
```
Run this command (OOTB from Magento) to consistent the data for inventory_reservation table: 
```sh
bin/magento inventory:reservation:list-inconsistencies -r | bin/magento inventory:reservation:create-compensations
```