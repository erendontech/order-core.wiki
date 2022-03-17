{
	"info": {
		"_postman_id": "b749a7e4-8133-4dd9-a7dc-48bc4ad7d1d5",
		"name": "order-core",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": "order",
			"item": [
				{
					"name": "get All Orders",
					"request": {
						"method": "GET",
						"header": [
							{
								"key": "Accept",
								"value": "application/json"
							}
						],
						"url": {
							"raw": "{{baseUrl}}/order/get-all",
							"host": [
								"{{baseUrl}}"
							],
							"path": [
								"order",
								"get-all"
							]
						}
					},
					"response": [
						{
							"name": "getAllOrders 200 response",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{baseUrl}}/order/get-all",
									"host": [
										"{{baseUrl}}"
									],
									"path": [
										"order",
										"get-all"
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "Content-Type",
									"value": "application/json"
								}
							],
							"cookie": [],
							"body": "[\n  {\n    \"id\": \"deserunt mollit cupidatat aliquip aute\",\n    \"name\": \"sit labore ullamco sed\",\n    \"vendor\": \"adipisicing et dolor magna\",\n    \"orderId\": -36841846,\n    \"price\": 94828243.66392344,\n    \"total\": -81175984.26781623,\n    \"quantity\": -93112289,\n    \"deliveryStart\": \"2004-06-05T12:53:38.303Z\",\n    \"deliveryEnd\": \"1977-06-08T12:32:02.386Z\"\n  },\n  {\n    \"id\": \"est elit\",\n    \"name\": \"laboris in eiusmod\",\n    \"vendor\": \"ipsum magna officia\",\n    \"orderId\": -36877360,\n    \"price\": -84041417.49550153,\n    \"total\": -66026707.756951675,\n    \"quantity\": 82051976,\n    \"deliveryStart\": \"2015-06-18T18:41:05.262Z\",\n    \"deliveryEnd\": \"1950-06-02T14:08:55.956Z\"\n  }\n]"
						}
					]
				},
				{
					"name": "get Orders By Vendor",
					"request": {
						"method": "GET",
						"header": [
							{
								"key": "Accept",
								"value": "application/json"
							}
						],
						"url": {
							"raw": "{{baseUrl}}/order/get-orders-by-vendor",
							"host": [
								"{{baseUrl}}"
							],
							"path": [
								"order",
								"get-orders-by-vendor"
							]
						}
					},
					"response": [
						{
							"name": "getOrdersByVendor 200 response",
							"originalRequest": {
								"method": "GET",
								"header": [],
								"url": {
									"raw": "{{baseUrl}}/order/get-orders-by-vendor",
									"host": [
										"{{baseUrl}}"
									],
									"path": [
										"order",
										"get-orders-by-vendor"
									]
								}
							},
							"status": "OK",
							"code": 200,
							"_postman_previewlanguage": "json",
							"header": [
								{
									"key": "Content-Type",
									"value": "application/json"
								}
							],
							"cookie": [],
							"body": "{\n  \"aliquipb5\": [\n    {\n      \"id\": \"commodo\",\n      \"name\": \"consequat velit est non\",\n      \"vendor\": \"Duis dolore eu\",\n      \"orderId\": -79483965,\n      \"price\": -45437894.02910385,\n      \"total\": 82588546.73252887,\n      \"quantity\": -8564145,\n      \"deliveryStart\": \"1996-12-21T15:21:34.602Z\",\n      \"deliveryEnd\": \"1958-01-22T18:50:12.158Z\"\n    },\n    {\n      \"id\": \"qui nostrud aute reprehenderit\",\n      \"name\": \"minim est cupidatat ad id\",\n      \"vendor\": \"irure adipisicing labore\",\n      \"orderId\": -29314217,\n      \"price\": -43921506.047562264,\n      \"total\": 13629271.19307229,\n      \"quantity\": -86949802,\n      \"deliveryStart\": \"2018-08-12T12:06:33.967Z\",\n      \"deliveryEnd\": \"1991-03-22T21:56:21.515Z\"\n    }\n  ]\n}"
						}
					]
				}
			]
		}
	],
	"variable": [
		{
			"key": "baseUrl",
			"value": "/",
			"type": "string"
		}
	]
}