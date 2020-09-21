## API 情報

### GET https://omochikaeri.com/api/1.0/restaurants/

レストラン一覧の取得。

#### response
```json
{
    "result": true,
    "payload": {
        "restaurants": [
            {
                "id": "5WmWRzIbF7ilJcigW7Vx",
                "url": "https://omochikaeri.com/r/5WmWRzIbF7ilJcigW7Vx",
                "info": {
                    "name": "shop name",
                    "ownerName": "owner name",
                    "introduction": "",
                    "location": {
                        "lat": 35.0000000,
                        "lng": 135.0000000
                    },
                    "url": "http://test.com/",
                    "phoneNumber": "9999999999"
                },
                "address": {
                    "zip": "0000000",
                    "state": "○○県",
                    "city": "XX市",
                    "streetAddress": "x-x-x"
                },
                "images": {
                    "cover": "https://test.com/cover.jpg",
                    "profile": "https://test.com/profile.jpg"
                },
                "businessDay": [
                    {
                        "day": 1,
                        "name": "月曜",
                        "isOpen": false,
                        "openTime": []
                    },
                    {
                        "day": 2,
                        "name": "火曜",
                        "isOpen": true,
                        "openTime": [
                            {
                                "start": "11:30",
                                "end": "13:30"
                            },
                            {
                                "start": "17:00",
                                "end": "24:00"
                            }
                        ]
                    },
                    {
                        "day": 3,
                        "name": "水曜",
                        "isOpen": false,
                        "openTime": []
                    },
                    {
                        "day": 4,
                        "name": "木曜",
                        "isOpen": false,
                        "openTime": []
                    },
                    {
                        "day": 5,
                        "name": "金曜",
                        "isOpen": false,
                        "openTime": []
                    },
                    {
                        "day": 6,
                        "name": "土曜",
                        "isOpen": false,
                        "openTime": []
                    },
                    {
                        "day": 7,
                        "name": "日曜",
                        "isOpen": false,
                        "openTime": []
                    }
                ]
            }
				]
		}
}
						
```

### GET https://omochikaeri.com/api/1.0/restaurants/{restaurant_id}/menus

メニュー情報の取得。`restaurant_id` は、レストラン一覧情報の `payload.restaurants[].id` に入ってる文字列。

#### response
```json
{
    "result": true,
    "payload": {
        "menus": [
            {
                "id": "xxxxxxxxxxxxxxxxxxxxx",
                "url": "https://omochikaeri.com/r/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx/menus/xxxxxxxxxxxxxxxxxxxxx",
                "itemInfo": {
                    "name": "menu name",
                    "description": "menu description",
                    "image": "https://test.com/item.jpg"
                },
                "price": {
                    "price": 500,
                    "tax": "food"
                },
                "allergens": {},
                "itemOptionCheckbox": [
                    ""
                ]
            }
        ]
    }
}
```

## サンプルコード

コールバックの場合
```js
mounted () {
  this.axios.get('https://omochikaeri.com/api/1.0/restaurants')
    .then(response => (this.restarunts = response.payload.restaurants))
```

```js
mounted () {
  this.axios.get(`https://omochikaeri.com/api/1.0/restaurants/${restaurant_id}/menus`)
    .then(response => (this.menus = response.payload.menus))
```

async/await の場合

```js
async mounted () {
	const restaurants_response = await axios.get("https://omochikaeri.com/api/1.0/restaurants");
	this.restaurants = restaurants_response.payload.restaurants;
}
```

```js
async mounted () {
	const menus_response = await axios.get(`https://omochikaeri.com/api/1.0/restaurants/${}/menus`);
	this.menus = menus_response.payload.menus;
}
```
