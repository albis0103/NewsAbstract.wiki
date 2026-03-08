`requests.post(url, json = data, headers = headers)#發送post request
response.raise_for_status()#if 失敗(非200)拋出http error 
response = requests.post(url, json = data, headers = headers)
try:response.raise_for_status()
except requests.exceptions.HTTPError as httperr:
print(f"httperror:{httperr}")`