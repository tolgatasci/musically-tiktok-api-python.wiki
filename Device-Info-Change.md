## Change Device İnfo 
You can easily change the values and mark them for you or specify the gesture.

	api.global_veriable['as'] = "test"
	api.global_veriable['cp'] = "test"
	api.global_veriable['language'] = "en"
# Default Values	
	    items = {}
        items['app_language']  = "tr"
        items['language']  = "tr"
        items['region']  = "tr"
        items['app_type']  = "normal"
        items['sys_region']  = "TR"
        items['carrier_region']  = "TR"
        items['carrier_region_v2']  = "286"
        items['build_number']  = "8.4.0"
        items['timezone_offset']  = "10800"
        items['timezone_name']  = "Europe/Istanbul"
        items['mcc_mnc']  = "28601"
        items['is_my_cn']  = "0"
        items['fp']  = ""
        items['account_region']  = "TR"
        items['iid']  = "6620659482206930694"
        items['ac']  = "wifi"
        items['channel']  = "googleplay"
        items['aid']  = "1233"
        items['app_name']  = "musical_ly"
        items['version_code']  = "840"
        items['version_name']  = "8.4.0"
        items['device_id']  = "6594726280552547846"
        items['device_platform']  = "android"
        items['ssmix']  = "a"
        items['device_type']  = "TA-1020"
        items['device_brand']  = "Nokia"
        items['os_api']  = "26"
        items['os_version']  = "8.0.0"
        items['openudid']  = "b307b864b574e818"
        items['manifest_version_code']  = "2018090613"
        items['resolution']  = "720*1280"
        items['dpi']  = "320"
        items['update_version_code']  = "2018090613"
        items['_rticket']  = int(round(time.time() * 1000))
        items['ts']  = int(round(time.time() * 1000))
        items['as']  = "a1qwert123"
        items['cp']  = "cbfhckdckkde1"
             for x,y in data.items():`
                 items[x] = y 
        return items