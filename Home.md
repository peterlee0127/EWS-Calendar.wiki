# Features

1. Fetch Au calendar 最近90天的事件
2. 產生公開版本的行事曆(au行事曆與預約系統)，並以API形式提供其他服務使用
3. 產生私人版本的行事曆(列出所有事件)，提供內部的LineBot串接使用

# API

1. https://aucal.pdis.nat.gov.tw/auCal
列出au每週三早上與下午開放預約的時段

上午Office Hour開放時段，UTC+0時間，只會顯示au早上會到空總的時間，不顯示的話，就是當日有其他行程

`{
		"Subject": "Office Hour",
		"start": "2020-12-02T01:00:00Z",
		"end": "2020-12-02T06:00:00Z",
		"holiday": false
}`

`# 下午預約時段
{
		"name": "[au] 空總 Office Hour-booking",
		"slots": [{
			"start": "2020-04-29T06:00:00.000Z",
			"end": "2020-04-29T06:40:00.000Z",
			"available": true
		}, {
			"start": "2020-04-29T07:00:00.000Z",
			"end": "2020-04-29T07:40:00.000Z",
			"available": true
		}, {
			"start": "2020-04-29T08:00:00.000Z",
			"end": "2020-04-29T08:40:00.000Z",
			"available": false
		}

`