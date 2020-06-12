# Features

1. Fetch Au calendar 最近90天的事件
2. 產生公開版本的行事曆(au行事曆與預約系統使用)，並以API形式提供其他服務使用
3. 產生私人版本的行事曆(列出所有事件)，提供內部的LineBot串接使用(服務未對外開放，不同port，只有內部能存取到)
4. 如果週三au下午有其他行程(不開放下午預約)，系統將自動預約掉這些時段

# API

## 1. 列出au每週三早上與下午開放預約的時段: GET https://aucal.pdis.nat.gov.tw/auCal

### 1.1 上午Office Hour開放時段，UTC+0時間，只會顯示au早上會到空總的時間，不顯示的話，就是當日有其他行程。

判斷週三行事曆有”[au] 空總 Office Hour-booking”，並使用此事件的時間。

`{
		"Subject": "Office Hour",
		"start": "2020-12-02T01:00:00Z",
		"end": "2020-12-02T06:00:00Z",
		"holiday": false
}`

### 1.2 下午預約時段[au] 空總 Office Hour-booking，只會顯示au下午有開放預約的時間UTC+0。

目前產生2:00PM~4:00PM，每40min為一個時段，2:00PM, 3:00PM, 4:00PM共三個時段，顯示每個時段是否開放。

P.S: 這邊只會顯示當天三個時段是否開放，是否已被預約需要額外參照預約系統。

`{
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
}`

## 2. 列出目前下午預約系統的預約狀態: GET https://aucal.pdis.nat.gov.tw/getReserve

### 2.1 此API會即時的去抓取預約系統的預約資料，即時更新，因此會需要等待時間。

`
"referenceNumber": "5e5f20357cdab700244858",
		"startDate": "2020-06-10T06:00:00+0000",
		"endDate": "2020-06-10T06:40:00+0000",
		"resourceName": "唐鳳都在這",
		"title": "XXXX 預約",
		"description": "des",
		"requiresApproval": false,
		"isRecurring": false,
		"scheduleId": "14",
		"userId": "505",
		"resourceId": "65",
		"duration": "40 minutes",
		"bufferTime": "",
		"bufferedStartDate": "2020-06-10T06:00:00+0000",
		"bufferedEndDate": "2020-06-10T06:40:00+0000",
		"statusId": "1",
		"participants": [],
		"invitees": [],
		"links": [{
			"href": "http://booked.pdis.nat.gov.tw/Web/Services/Resources/65",
			"title": "get_resource"
		}, {
			"href": "http://booked.pdis.nat.gov.tw/Web/Services/Reservations/5e5f20357cdab700244858",
			"title": "get_reservation"
		}, {
			"href": "http://booked.pdis.nat.gov.tw/Web/Services/Users/505",
			"title": "get_user"
		}, {
			"href": "http://booked.pdis.nat.gov.tw/Web/Services/Schedules/14",
			"title": "get_schedule"
		}],
		"message": null,
		"particpants": []
`

## 3. 預約au下午的行程API，只會寫到預約系統中: POST https://aucal.pdis.nat.gov.tw/reserve


# Booking.AU

2020.06.12

1. 加入"*為讓更多朋友都有機會前來，每一人/單位同日預約以<font color='red'>一時段</font>為限。<br>*如有預約相關問題，請來信至 <a href='mailto:hello@pdis.tw'>hello@pdis.tw</a>"


# socialinnovationlab-calendar

2020.06.12

1. 如果事件是早上09:00，改為顯示10:00
2. 移動CDN script到github專案中，直接用GitHub pages hosting.


# pwa_silofficehour

2020.06.12

1. 如果事件是早上09:00，改為顯示10:00
2. 移動CDN script到github專案中，直接用GitHub pages hosting.