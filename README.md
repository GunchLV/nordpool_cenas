# nordpool_cenas<br>
<br>
skripts cenu savākšanai no [https://nordpool.didnt.work/](https://nordpool.didnt.work/)<br>
<br>

```
import requests
import pandas as pd
from datetime import timedelta

session = requests.Session()
response =  session.get(f'https://nordpool.didnt.work/')
lapa = response.content.decode('utf-8-sig')

tabula = pd.DataFrame({'Cena':lapa.split('chart.setOption(getChartOption([')[1].split(']));\n\n')[0].split(',')})

timestampi = []
for rindas_nr in tabula.index:
    timestampi.append((pd.to_datetime(lapa.split('data-end="')[1].split('"')[0])+timedelta(minutes = 15 * rindas_nr)).strftime('%Y-%m-%d %H:%M:%S'))

tabula['timestamp'] = timestampi
tabula[tabula.index<=95] # šodienas cenas
```
tur iespējams iegūt arī rītdienas cenas...
