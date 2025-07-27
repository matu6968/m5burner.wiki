# M5Stack firmware configuration

Certain firmware made by M5Stack require **additional configuration** before the firmware can be used for the intended purpose (such as a camera sending a image periodically to a S3 bucket or UIFlow where it needs the device to be binded to a account)

Here is what you need to know when additional configuration is required if you are making a 3rd party client:

# 1. UIFlow2 (all devices)
<img src="http://m5burner.m5stack.com/cover/8eed02eeeb45f7739b530d59748533f0.png" alt="UIFlow2 cover" width="200" height="150"> 

- To use this firmware, you need a binding token based on the device's MAC address which a token can be obtained using [either the old binding method](https://github.com/matu6968/m5burner/wiki/M5Burner-client-API-documentation#register-an-old-device) or [the new binding method](https://github.com/matu6968/m5burner/wiki/M5Burner-client-API-documentation#bind-a-device).

If your device is the following on the list then the old binding method applies, otherwaise use the new binding method:
- core
- core2 & tough
- stickc
- atom
- coreink
- paper
- stamp
- station
- stickv & unitv
- timercam
- t-lite

The official client also requires the set device be configured to the internet over WiFi, to configure it make a .csv file with the contents:
```csv
key,type,encoding,value
uiflow,namespace,,
server,data,string,<server_url>
ssid0,data,string,<wifi_ssid>
pswd0,data,string,<wifi_password>
ssid1,data,string,
pswd1,data,string,
ssid2,data,string,
pswd2,data,string,
sntp0,data,string,ntp.aliyun.com
sntp1,data,string,jp.pool.ntp.org
sntp2,data,string,pool.ntp.org
tz,data,string,<timezone>
boot_option,data,u8,1
```
The configuration fields with brackets are typically going to be changed with the following information based off the client (though other fields which are not in the brackets can be also set differently):

- `server`: uiflow2.m5stack.com (however if the server is blocked due to your countries internet restrictions or it gets unavailable, then you would insert a proxy URL or a re implemented backend URL)
- `ssid(from 0 to 2)`: WiFi SSID (main one is ssid0 with 2 fallback networks under ssid1 and ssid2 if one is down) 
- `pswd(from 0 to 2)`: WiFi password (main network password is pswd0 with 2 fallback password to the networks under pswd1 and pswd2 if one is down)
- `sntp(from 0 to 2)`: NTP server (main NTP server is sntp0 set as ntp.aliyun.com with 2 fallback NTP servers under sntp1 set as jp.pool.ntp.org and sntp2 set as pool.ntp.org if one is down) 
- `tz` - Local timezone, to check your timezone in your country, google current timezone and you will find the answer under the field GMT  
- `boot_option` - UIFlow2 boot options (`u8,0` - Run main.py directly, `u8,1` - Show startup menu and network setup, `u8,2` - Only show network setup)

To make a flashable binary from the CSV file, make your client execute this:
```bash
./<nvs_binary> generate <csv_file> <nvs_generated_output_file> 24576
```
and then flash it with the following:
```bash
<esptool_location> --chip auto --port /dev/ttyUSB0 --baud 1500000 --before default_reset write_flash -z --flash_mode dio --flash_freq 80m --flash_size detect 0x9000 <uiflow2_cfg_file>
```

# 2. UIFlow (for core, core2 & tough, stickc, atom, paper, coreink and stamp)
<img src="http://m5burner.m5stack.com/cover/uiflow_core.png" alt="UIFlow cover for M5Stack Core" width="200" height="150"> 

- No binding process or a account is required unlike on UIFlow2 but you need to generate a specially encoded .cfg file with the network credentials which it's specs are:
   - 1 byte for SSID length
   - SSID bytes
   - 1 byte SSID CRC
   - 49 bytes padding
   - 1 byte for password length
   - password bytes
   - 1 byte password CRC
   - remaining bytes filled with 0xFF

To make one, refer to the [Python implementation of those algorithms](https://github.com/matu6968/m5burner/tree/main/m5burner-plugins-python).

# 3. All TimerCam upload to x firmware images (timercam only)
<img src="http://m5burner.m5stack.com/cover/timer_cam_uiflow_cover_.png" alt="TimerCam cover - upload image perodically to M5Stack server" width="200" height="150"> 

- Requirements depend on the upload to x firmware type:
  - upload to M5Stack server/stream via RTSP only requires WiFi credentials
  - upload to SMB requires a SMB server setup
  - upload to S3 bucket/Aliyun OSS (Object Storage Service) requires bucket configuration

For all variants, it's specs are:
- serialized JSON,
- a 2‑byte header (which is created to store the length of the JSON string by splitting the length into two bytes).
- CRC checksum (CRC checksum is used over the header and the data buffer to verify integrity of the config)
- fixed-size buffer (0x1000 bytes) by constructing a concatenating the 2‑byte header, the data (JSON string) itself, and additional padding filled with 0xFF bytes with the first byte of that section overwritten by the CRC.

To make one, refer to the [Python implementation of those algorithms](https://github.com/matu6968/m5burner/tree/main/m5burner-plugins-python).
