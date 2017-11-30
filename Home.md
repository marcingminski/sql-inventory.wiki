This is a simple (yet another) Powershell based SQL Server inventory that I have been using for the past few years. The tool produces HTML output with validation and RAG status for each validated item. This approach allows to quickly spot configuration items that have deviated from the defined standard. The script does not rely on ICMP packets (ping) which are often disabled in enterprise environments. The largest inventoried estate was over 3000 servers which took a couple of hours.

The html output offers two views: normal and transposed table as well as search (filter) functionality. 

Filtered table view:
[[/images/sql-inventory_table_filtered.jpg]]

Transposed table view:
[[/images/sql-inventory_transposed.jpg]]



