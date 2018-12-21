Require import 

YZ.py

	import json
	import time
	from time import sleep

	import requests
	from PIL import Image
	from io import BytesIO
	import cv2
	import numpy as np
	import urllib.request
	from matplotlib import pyplot as plt

test.py

	import time
	from time import sleep
	from faker import Faker
	from api import api
	from YZ import *
	import sys
	if __name__ == "__main__":
		api = api()
		api.global_veriable['iid'] = "6620659482206930694"
		api.global_veriable['device_id'] = "6594726280552547846"

		YZ = YZ(api=api,helper=helper)
		for x in range(3):
			fake = Faker()

			dogrulama = YZ.resim_degistir()

			user = {}
			user['email'] = fake.email()
			user['password'] = '12341234'
			sleep(1)
			reg = api.register(user=user)
			print(reg)