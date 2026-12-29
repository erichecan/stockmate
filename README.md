# StockMate

![StockMate product, purchasing, warehouse, and sales flow](assets/readme/stockmate-hero.svg)

> Run wholesale operations from product setup through receiving, stock, and sales.

StockMate is a wholesale inventory and business operations system. Its product overview covers product and SKU data, purchasing, shipments, receiving, multi-warehouse inventory, sales orders, barcode work, and tiered wholesale pricing.

## Product areas

- Product, category, brand, and SKU management
- Supplier, purchase order, shipment, and receiving workflows
- Warehouse, location, inventory, and stock movement
- Customer, sales order, picking, and dispatch
- Barcode operations, permissions, and multi-tenant support

The repository contains separate backend, frontend, and wholesale applications. See `docs/` for the product overview and deployment notes.

## 工程方法

我做复杂系统坚持架构先行：先定边界与契约，再用类型检查、单元测试和 CI 持续验证规则；每一步都可检查，最后由人审阅实际结果。
