here are the steps 

* get a VPS I would recommend contabo.com
* run the [webhook.py](https://github.com/TZacksEG/3commas-Smart-Trades-helpers/blob/main/webhook.py)

once you run it an **INI** file will be created and **you will be asked for some data**

* **secret-key** = personal secret key
* **long-bot** = Telegram BOT Token for LONG alerts
* **long-channel** = Telegram Channel ID for LONG alerts 
* **short-bot** = Telegram BOT Token for SHORT alerts
* **short-channel** = Telegram Channel ID for SHORT alerts 

save the file after adding the details required and run the script again.

now you have your personal webhook activated .
The webhook URL which will be used in setting up the TradingView Alerts will be your VPS server 

![image](https://user-images.githubusercontent.com/106902748/195993631-05cbb5b4-a867-480c-946e-c195d9301b19.png)

# Webhook Message in TradingView

`{`
 `"key": "personal secret key",`
 `"telegram": "Telegram long-channel",`
 `"msg": "LONG--BTC--18400--4"`
`} `

the **msg** contains ("LONG--BTC--18400--4" )

* LONG = Trade direction 
* BTC = COIN name
* 18400 = Entry Price 
* 4 = STOPLOSS



