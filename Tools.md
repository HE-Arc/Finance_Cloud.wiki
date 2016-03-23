# Query online
## Query squeleton for Yahoo finance api

```sql
select * from yahoo.finance.historicaldata where
    symbol = "YHOO" and
    startDate = "2009-09-11" and
    endDate = "2010-03-10";
```

## Full query with datatables.org interpreter

http://query.yahooapis.com/v1/public/yql?q=select%20*%20from%20yahoo.finance.quotes%20where%20symbol%20in%20(%22AAPL%22)&env=store://datatables.org/alltableswithkeys

## Charts
https://github.com/ankane/chartkick