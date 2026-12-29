# order-sync

Copies new orders from the web shop to the warehouse every minute.

## Layout

- `logs/app.log`: the sync worker
- `logs/access.log`: requests to the shop's order API
- `config/settings.ini`: worker settings

## How it works

1. The shop API saves an order in the database.
2. The worker picks up unsent orders in batches.
3. Each order in a batch uses one database connection.
4. Sent orders are marked `synced`.

## Contact

Warehouse tools team, warehouse-tools@example.com
